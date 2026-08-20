# The Dynamic Daily Quote Generator

IT102 · Introduction to Programming · Seattle Colleges · Week 7

The first app in this course that talks to the internet. `fetch`, `async`/`await`,
JSON from a live public API, and — the part that actually takes the work —
handling the fact that networks fail.

## What it does

Press **Get New Quote** and the app requests a random quote from ZenQuotes via a
CORS proxy, then renders the quote and its author. While the request is in
flight the button disables itself and reads "Fetching...". If anything goes
wrong it shows an error message instead of crashing, and re-enables the button
either way.

No dependencies, no build step, one file.

## ⚠️ Read this before you judge the app

**The API this assignment specifies is currently unreliable, and that is not a
defect in this code.**

`API_URL` chains two third parties: the `api.allorigins.win` CORS proxy,
wrapping `zenquotes.io`. Measured from the command line while building this:

| Check | Result |
|---|---|
| `zenquotes.io/api/random` direct | **200**, correct shape, every attempt |
| `zenquotes.io` CORS headers | **none** — a browser cannot call it directly |
| The assignment's proxied URL | **mixed** — `500`, `522` and `200` within minutes |
| The proxy fetching `example.com` instead | **522** — the proxy itself is failing |
| Percent-encoding the inner URL | **522** — so encoding is not the cause |

Two conclusions. The professor's design is **correct** — ZenQuotes sends no
`Access-Control-Allow-Origin`, so a proxy is genuinely required. But the proxy
is flaky right now, and it fails *slowly*: some attempts return a 500 after
about 19 seconds, and others never answer at all. A failed click looks like a
frozen app rather than a fast error.

If the button shows *"Failed to load quote. Check your internet connection."*
while your connection is fine, that is the most likely reason. See
`AUDIT-NOTES.md` — the misleading wording of that message is itself a finding,
and the string is mandated by the assignment.

`API_URL` has been left **exactly as supplied**. No retry logic, no substitute
proxy.

**Two defects that this unreliability exposed have been fixed**, both reported
from live use after first publication:

1. **The proxy hangs rather than failing**, and `fetch()` has no default
   timeout — so the promise never settled, the `finally` block never ran, and
   the button stayed disabled on "Fetching..." forever. Now bounded by an
   `AbortController` at 10 seconds.
2. **ZenQuotes rate-limits at ~5 requests per 30 seconds** and signals it with
   **HTTP 200 and a perfectly well-formed payload** whose quote text is the
   error message. It was being displayed as a genuine quotation by an author
   called "zenquotes.io". Now detected and reported honestly.

If you click through more than about five quotes in half a minute, expect the
rate-limit message. That is the API, working as designed.

Full write-up, including how both escaped the original test suite, in
`AUDIT-NOTES.md`.

## Files

| File | Purpose |
|---|---|
| `quote-generator.html` | The graded deliverable. |
| `index.html` | Declarative redirect so the Pages URL lands on the graded file. |
| `EXPLANATION.md` | How async/await and the loading state work, written to teach. |
| `AUDIT-NOTES.md` | Self-audit against the assignment's checklist, including what is **not** verified. |
| `TEST-CASES.md` | The test checklist and the video shot list. |
| `AUDIT.md` | Left deliberately empty — the auditor's file. |

## How to run it

```bash
git clone https://github.com/jinfusion-edu/it102-dynamic-daily-quote-generator.git
cd it102-dynamic-daily-quote-generator
```

Then open `quote-generator.html` in a browser. It needs a working internet
connection — and a working proxy, which is out of everyone's hands.

## Expected output

A white card with the placeholder line *"Click the button below to fetch a spark
of inspiration."* Press the button: it greys out and reads "Fetching...", then
an italic quote and an uppercase author name replace the placeholder, and the
button returns to normal. On failure, a red message appears beneath the button
and the button still returns to normal.

## Live URL

<https://edu.jinfusion.dev/it102-dynamic-daily-quote-generator/>

## AI collaboration — tools and prompts

**Tool used:** Claude (Anthropic), via Claude Code.

The assignment's method is to prompt an AI for the async fetch function, then
write the UI state handling yourself. This is the assignment's own prompt, used
verbatim:

> Act as an introductory JavaScript instructor. Write an isolated asynchronous
> JavaScript function called `fetchRandomQuote` that accepts a `url` string
> parameter.
>
> The function must use the standard `fetch()` API combined with the `async` and
> `await` keywords to request data. It should:
>
> 1. Await the fetch response from the URL.
> 2. Convert that raw stream response into a live JavaScript array/object using
>    `await response.json()`.
> 3. The target API structure returns an array containing a single object inside
>    index 0, formatted like this: `[{ q: "Quote text string", a: "Author name
>    string" }]`. Your function must extract and return just that specific inner
>    data object.
>
> Wrap the complete operation inside a standard `try...catch` structural block.
> If a network error occurs during the catch frame, return `null`. Return only
> the JavaScript code blocks without any event handler attachments.

### What was changed after reviewing the output

Auditing rather than pasting is the graded skill. Full reasoning in
`AUDIT-NOTES.md`; in summary:

- **A `response.ok` check was added.** The prompt never mentions it, and `fetch`
  does **not** reject on a 500 — it resolves happily with an error response.
  Given that this exact proxy returns 500s regularly, that branch is not
  hypothetical.
- **The payload shape is guarded.** An empty array makes `data[0]` `undefined`,
  not `null`, so the caller's `data.q` would throw a `TypeError` no `catch` in
  the fetch function could see.
- **The button is restored in a `finally` block**, not on the success path. The
  assignment's own Step 3 warns about code that forgets to restore button state
  when an operation crashes — success-path-only restore leaves the button
  permanently dead after Test 3.
- **The error class is cleared as well as the error text**, so a later ordinary
  message is not painted red.
- **An attribution line was added** for ZenQuotes.
- **A 10-second request timeout** via `AbortController`, added after the hang
  described above was reported from live use. Without it there is no upper bound
  on how long the button stays disabled.
- **Rate-limit detection**, added at the same time. Matched on the author field
  *and* the message prefix rather than a substring search, so a genuine quote
  that happens to contain the phrase is still displayed.

## Verification

```bash
node ../../tools/run_tests.js      # section A13
```

**44 assertions for this assignment, all passing** as of the last commit; 198
across the whole course suite.

**Every one of those assertions uses a fake `fetch`.** They execute the real
listener and the real `fetchRandomQuote` against injected responses — success,
rejection, HTTP 500, empty array, wrong-shaped payload, a request that never
answers at all, a rate-limit notice, and a deliberately stalled request to prove
three rapid clicks issue only one network call. They
prove **nothing** about whether the live endpoint works. That check is a human
task, and given the measurements above it may need more than one attempt.

**Nothing in this repository has been confirmed visually in a browser.** See
`AUDIT-NOTES.md`.
