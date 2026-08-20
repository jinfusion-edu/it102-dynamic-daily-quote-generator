# Audit notes

Mirrors the assignment's own structure, item by item. A clean audit would be a
failed audit, so what follows leads with the problems.

Two kinds of claim appear below and they are labelled differently:

- **Executed** — actually run. `node tools/run_tests.js`, section A13, 28 assertions.
- **Reasoned** — read and thought about, not run. Anything visual is in this category.

---

## The headline finding: the assignment's error message is usually a lie

This is the most important thing in this file.

`API_URL` chains two third parties — the `api.allorigins.win` CORS proxy,
wrapping `zenquotes.io`. I measured both from the command line rather than
assuming either worked:

| Check | Result |
|---|---|
| `zenquotes.io/api/random` direct | **200**, `application/json`, correct `[{q,a,h}]` shape, every attempt |
| `zenquotes.io` CORS headers | **none** — no `Access-Control-Allow-Origin` at all |
| The assignment's proxied URL | **mixed** — `500`, `522` and `200` observed within minutes |
| The proxy fetching `example.com` instead | **522** — so the proxy itself is failing, not ZenQuotes |
| Percent-encoding the inner URL | **522** — so the un-encoded nested URL is *not* the cause |

Two conclusions, and the first one matters because it is easy to get backwards:

1. **The professor's design is correct.** ZenQuotes sends no CORS headers, so a
   browser genuinely cannot call it directly from `edu.jinfusion.dev`. The proxy
   is not a workaround for laziness — it is required.
2. **The proxy is unreliable.** And its failures *hang for roughly 20 seconds*
   before returning, so a failed click presents as a frozen app rather than a
   fast error.

Now the finding proper. R12 mandates this exact string:

> "Failed to load quote. Check your internet connection."

When the proxy 500s, correct code catches it and displays that message — and the
message is **false**. The user's connection is fine. The proxy is broken. The
app confidently blames the one component that is working.

The consequence for grading is real: **Test 1 can fail through no fault of the
code**, and the failure message actively misdirects whoever is debugging it.

**Not fixed, deliberately.** The string is mandated verbatim by the assignment,
and `LESSONS.md` carries a standing rule that professor-supplied specifications
are followed rather than improved. Rewording it would make the app better and
the submission less faithful. Recorded here instead — which is, arguably, what
the "Verification Sandbox" section is asking for.

**`API_URL` is reproduced unchanged**, and no retry logic was added. Both were
considered and both were declined for the same reason.

---

## Prerequisite — the starter code

**Reproduced faithfully, but "byte-exact" would be an overclaim.** Source is a
Canvas-exported PDF, which wraps long CSS declarations mid-token and indents
erratically. Every selector, id, class, attribute and string is
character-for-character what the PDF contains, with export wraps rejoined and
indentation normalised.

**Addition beyond the starter:** a `.credit` rule and an attribution line for
ZenQuotes. See "Scope added" below.

---

## Step 1 — the AI-generated fetch function

| Requirement | Status | Evidence |
|---|---|---|
| `async function fetchRandomQuote(url)` | met | Executed |
| Uses `fetch()` with `await` | met | Executed (call count and URL asserted) |
| `await response.json()` | met | Executed |
| Returns the inner object at index 0, not the array | met | Executed |
| `try...catch`, returns `null` on error | met | Executed |
| No event handlers inside | met | Reasoned |

### Finding: the prompt omits `response.ok`, and that is not a small gap

`fetch` does **not** reject on HTTP error statuses. A 500 resolves normally, and
the `try/catch` the prompt asks for sees nothing at all.

What saves the naive version here is an accident: the proxy's 500 body is an
HTML error page, so `response.json()` throws while parsing it. That means the
code *appears* to handle 500s correctly while actually relying on the error page
not being valid JSON. A server returning a 500 with a JSON body would pass
straight through as success.

**Added `if (!response.ok) throw new Error(...)` inside the existing `try`.**
R7 is untouched — the throw is caught by the same block and still returns `null`.

**Executed:** a fake fetch returning `{ ok: false, status: 500 }` with a
perfectly valid JSON body is correctly treated as a failure.

### Finding: an empty array yields `undefined`, not `null`

R12 keys the error path off the result being `null`. But if the API returns `[]`,
`data[0]` is `undefined`. That value would escape the fetch function, and
`data.q` in the click handler would throw a `TypeError` **outside** the fetch
function's `try/catch` entirely.

The assignment's own Step 3 preamble names this: AI code can "try to read keys
from undefined payloads".

**Guarded with `if (!Array.isArray(data) || !data[0]) throw`**, so every
malformed response collapses into the same `null` the caller already handles.

**Executed:** empty array, an object where an array was expected, and `[null]`
are all driven, and all fail safely rather than throwing.

---

## Step 2 — UI wiring and loading state

| Requirement | Status | Evidence |
|---|---|---|
| `async` click handler on `#fetchBtn` | met | Executed |
| Disables the button, sets "Fetching..." | met | Executed (asserted *before* any await resolves) |
| Resets the status message | met | Executed |
| `await fetchRandomQuote(API_URL)` | met | Executed (URL asserted unchanged) |
| `null` → mandated error string + `error-text` class | met | Executed |
| Valid → `data.q` and `data.a` to `textContent` | met | Executed |
| Restores `disabled = false` and the button label | met | Executed on **both** paths |

### Finding: where the restore lives changes whether Test 3 passes

R14 says to restore the button. It does not say where. Put it after the
`if/else` on the success path and the failure case leaves the button greyed out
and dead **permanently** — the user must reload to try again.

**Placed in a `finally` block.** Runs whether the body completed, threw, or
returned early. This is precisely the failure the assignment's Step 3 warns
about.

**Executed:** the button is asserted re-enabled after a rejected request, after
an HTTP 500, and after every malformed payload — not only after success.

### Finding: clearing the error text without clearing the class

R10 says to reset the status message "to clear out old errors". Read narrowly,
that is `textContent = ""`. But `error-text` would survive, and the next
message of any kind would render red.

**Both are cleared.** **Executed:** a run that fails, then succeeds, is driven
end to end — the message empties *and* the class is gone.

### Reasoned, not executed: the synchronous-disable argument

The rapid-click test asserts that only one request is issued and that
`disabled` is `true` before any `await` resolves. That much is executed.

The claim that **a real browser will not fire a listener on a disabled button**
is *reasoned*, not verified — the shim has no notion of a disabled control, so
the test explicitly checks `btn.disabled` before choosing to fire again. That
models the browser's behaviour rather than proving it. The video is what proves
it.

---

## Scope added beyond the numbered steps

### ZenQuotes attribution

A `.credit` line reading "Quotes provided by ZenQuotes.io" was added below the
button.

**Stated honestly: I have not verified ZenQuotes' terms of service.** I did not
read their licence and I am not asserting that attribution is required. What is
observable is that their API response includes an `h` field containing
pre-formatted HTML with a `<blockquote>` and `<footer>` — which suggests they
expect display attribution, and that field is unused here.

Attribution costs nothing, breaks no requirement, and is correct if it *is*
required. That is the whole justification. If the terms turn out to demand a
specific wording or link format, this line would need revising.

---

## Step 3 — the assignment's verification matrix

| Test | Expected | Status |
|---|---|---|
| **1** — click while online | Button dims, then a real quote and author appear | ⚠️ **simulated only** — see below |
| **2** — click 3 times rapidly | `disabled` locks out clicks; the network is not flooded | ✅ executed (one call issued) |
| **3** — go offline and click | Failure caught gracefully; custom error shown; no uncaught promise rejection | ✅ executed (rejection path) |

### The caveat that applies to all three: every test uses a fake `fetch`

**No assertion in this repository has touched the real network.** The suite
injects a fake `fetch` into the sandbox and drives the real listener and the real
`fetchRandomQuote` against controlled responses — success, rejection, HTTP 500,
empty array, wrong-shaped payload, and a deliberately stalled promise for the
rapid-click case.

That is a genuine test of *this code's logic*. It is not a test of the endpoint,
and given the measurements at the top of this file the distinction is not
academic — the code can be entirely correct and Test 1 can still fail on camera.

**Test 3's "no uncaught promise rejection" claim is partially reasoned.** The
suite drives the rejection path and asserts the error message and button
restoration. Node would surface an unhandled rejection as a warning, and none
appeared — but "no uncaught rejection appears in the browser's console" is a
claim about a browser console and needs the video.

---

## Not verified: anything visual

**No part of this repository has been opened in a browser.** Claims about the
card's shadow, the italic quote styling, the uppercase letter-spaced author, the
grey disabled-button colour, or whether the `.quote-box` `min-height: 120px`
prevents layout jump when a long quote replaces a short one are all **reasoned
from the CSS and never observed**.

The layout-jump one is worth singling out: `min-height` sets a floor, not a
ceiling. A long quote will still grow the box and shift the button downward. I
have not seen this happen and cannot say how noticeable it is.

---

## Test-harness notes

Extending the suite for this assignment required teaching it to `await`. The
click listener here is `async`, so the previous `fire()` — which discarded
handler return values — would have let assertions run *before* the handler
finished and reported passes that meant nothing. `fire()` now returns the
handlers' results so they can be awaited.

That is the kind of shim bug that produces false confidence rather than a
failure, which makes it worse than the four that produced visible failures
earlier in this course.
