# How this works

Written to teach, not to impress.

## The new idea: some things take time

Every line of JavaScript you have written so far finished immediately. A network
request does not. It leaves your computer, crosses the internet, waits on a
server, and comes back — anywhere from 50 milliseconds to never.

JavaScript cannot simply stop and wait, because it runs on a single thread that
also handles clicks, scrolling and rendering. If it blocked, the entire page
would freeze.

So `fetch` returns a **promise**: an object that means "an answer will exist
here later." `async`/`await` is the syntax for working with promises as if they
were ordinary values.

```js
const response = await fetch(url);
```

Read that as: *start the request, let the rest of the page carry on, and resume
this function when the answer arrives.* The `await` keyword only works inside a
function marked `async` — which is why both `fetchRandomQuote` and the click
listener carry that keyword.

## Why there are two awaits

```js
const response = await fetch(url);       // 1
const data = await response.json();      // 2
```

This surprises people. The first `await` resolves when the **headers** arrive —
status code, content type — but the body may still be streaming in. The second
reads that body to completion and parses it as JSON. Two separate waits for two
separate things.

Forget the second `await` and `data` becomes a promise rather than an array.
`data[0]` is then `undefined`, and the error is confusing because nothing threw.

## The trap: `fetch` does not reject on HTTP errors

This is the single most important thing in this file, and the assignment's
prompt does not mention it.

```js
const response = await fetch(url);   // server returned 500
// ...execution continues normally. No error. No rejection.
```

`fetch` only rejects when the request could not be *made* — DNS failure, no
connection, connection dropped. A server that answers "500 Internal Server
Error" **answered**, so from `fetch`'s point of view everything went fine. Your
`try/catch` sees nothing.

What happens next is worse. The 500 response body is an HTML error page:

```html
<html><head><title>500 Internal Server Error</title></head>…
```

`response.json()` tries to parse that as JSON and *does* throw — so the code
appears to handle it. But you were rescued by accident, by the error page
happening not to be valid JSON. A server returning a 500 with a JSON body would
sail straight through as success.

Hence:

```js
if (!response.ok) {
    throw new Error("Server responded " + response.status);
}
```

`response.ok` is `true` only for status codes 200–299. This is not a
hypothetical concern here — the proxy this assignment specifies returns 500 and
522 regularly. See `AUDIT-NOTES.md` for the measurements.

## Guarding the payload shape

```js
if (!Array.isArray(data) || !data[0]) {
    throw new Error("Unexpected payload shape");
}
return data[0];
```

The API is documented to return `[{ q: "...", a: "..." }]` — an array holding
one object. The prompt says to return the object at index 0.

But if the array comes back empty, `data[0]` is `undefined`. That is not `null`,
so the caller's `if (!data)` check would have to be written carefully, and
`data.q` on `undefined` throws a `TypeError` **in the click handler**, outside
this function's `try/catch` entirely. An uncaught error there means the
`finally` block still runs but the user sees a dead button and a console
exception with no explanation.

Checking the shape *inside* the function, where the `catch` can convert it into
the same tidy `null` as every other failure, means the caller only ever has one
failure case to handle.

## The loading state, and why order matters

```js
fetchBtn.disabled = true;
fetchBtn.textContent = "Fetching...";
statusMessage.textContent = "";
statusMessage.classList.remove("error-text");

try {
    const data = await fetchRandomQuote(API_URL);
    …
} finally {
    fetchBtn.disabled = false;
    fetchBtn.textContent = "Get New Quote";
}
```

**The disable happens first, and synchronously.** That is what makes the
rapid-click test pass. Everything before the first `await` runs in one
uninterrupted block — the browser cannot process a second click until that block
finishes. By the time it can, the button is already disabled, and clicks on a
disabled button do not fire listeners at all.

Move that line below the `await` and the app breaks: three fast clicks would
issue three requests, and whichever finished last would win.

**The restore is in `finally`, not after the `if/else`.** `finally` runs whether
the block completed, threw, or returned. If restoration lived only on the
success path:

- request succeeds → button restored ✅
- request fails → button stays disabled and grey **forever**

The user would have to reload the page to try again. The assignment's Step 3
calls this out specifically: AI code "can forget to restore button states when
operations crash". This is that failure, and `finally` is the fix.

## Clearing the error class, not just the text

```js
statusMessage.textContent = "";
statusMessage.classList.remove("error-text");
```

The second line is easy to skip. Without it: fail once (message turns red), then
succeed — the text is cleared, but the element keeps `error-text`. The next
message of any kind, error or not, renders red. A stale style outliving the
condition that caused it is a small bug that makes an app feel unreliable.

## Why `textContent` and not `innerHTML`

```js
quoteText.textContent = data.q;
quoteAuthor.textContent = data.a;
```

The assignment specifies `.textContent`, and it is also the right call. This
data comes from a **third-party server you do not control**, routed through a
**proxy you also do not control**. If either were compromised or simply
misbehaved, `innerHTML` would execute whatever came back.

`textContent` never invokes the HTML parser, so a hostile response can only ever
be *displayed*, never *run*. Data from outside your application is untrusted by
definition — not because you distrust ZenQuotes in particular, but because you
have no way to verify what arrives.

## What "null means failure" buys you

`fetchRandomQuote` funnels every possible problem — no connection, DNS failure,
HTTP 500, malformed JSON, empty array, wrong shape — into one value: `null`.

The caller therefore has exactly two cases to handle:

```js
if (!data) {
    // show the error
} else {
    // show the quote
}
```

Note `!data` rather than `data === null`. They are almost the same; `!data` also
catches `undefined`, which costs nothing and closes a gap if the function is
ever edited to return early.

This is a genuinely useful pattern: **collapse many failure modes into one at
the boundary**, so the code above the boundary stays simple. The cost is that
the caller cannot tell *why* it failed — which is exactly the problem discussed
in `AUDIT-NOTES.md`, where the assignment's mandated error message blames the
user's internet connection for what is usually a broken proxy.
