# Test cases

The assignment requires the video to "present and walk through a checklist of
how your application handles different scenarios." This is that checklist.

**Two kinds of evidence appear below and they are labelled differently:**

- **Executed** — run by `node tools/run_tests.js` (section A13) against the real
  `quote-generator.html`. **Every one of these uses a fake `fetch`.** They drive
  the real listener and the real `fetchRandomQuote` against injected responses.
- **To demonstrate on camera** — performed by hand in a browser, against the
  real network. **Nothing in this repo has been confirmed visually, and nothing
  has touched the live endpoint.**

Last executed run: **44 assertions, 0 failures.**

> ⚠️ **Before filming, read the API warning in `README.md`.** The proxy this
> assignment specifies returns 500 and 522 intermittently, and its failures hang
> for about 20 seconds. If Test 1 shows the error message while your connection
> is fine, that is the proxy, not your code. You may need more than one take.
> Consider checking the endpoint in a browser tab before you start recording.

---

## The assignment's operational matrix

| Test | Expected pipeline behaviour | Status |
|---|---|---|
| **1** — click while connected | Button dims into a loading state, then a real quote and author fill the screen | ⚠️ **simulated only — camera required** |
| **2** — click 3 times rapidly | *Critical audit:* `disabled` locks out clicks during flight so the network is not flooded | ✅ executed |
| **3** — go offline and click | Failure caught gracefully; custom error string shown; no uncaught promise rejection | ✅ executed |

## Additional cases (three normal, three edge)

### Normal

| # | Scenario | Expected | Executed |
|---|---|---|---|
| N1 | Successful response | `data.q` → `#quoteText`, `data.a` → `#quoteAuthor`, no error message | ✅ pass |
| N2 | Button lifecycle on success | Disabled + "Fetching..." during flight, restored after | ✅ pass |
| N3 | The URL actually requested | Exactly the assignment's `API_URL`, unmodified | ✅ pass |

### Edge

| # | Scenario | Expected | Executed |
|---|---|---|---|
| **E1** | Server returns **HTTP 500 with valid JSON** | Treated as failure. `fetch` does *not* reject on 500 — only the `response.ok` check catches this | ✅ pass |
| **E2** | Response is an **empty array** | Fails safely. `data[0]` is `undefined`, not `null` — unguarded, `data.q` would throw outside the fetch function's `catch` | ✅ pass |
| E3 | Response is an object, not an array | Fails safely | ✅ pass |
| E4 | Response is `[null]` | Fails safely | ✅ pass |
| **E5** | Network rejects, **then** a later click succeeds | Error text *and* the red `error-text` class are both cleared | ✅ pass |
| E6 | Button state after *any* failure | Re-enabled and relabelled — restored in `finally`, not on the success path | ✅ pass |
| **E7** | Request that never answers | Aborted at 10s; error shown; **button comes back** | ✅ pass |
| **E8** | Rate-limit notice (HTTP 200, valid shape) | Reported honestly; **not** shown as a quote | ✅ pass |
| E9 | A real quote containing "Too many requests" | Still displayed — the match is exact, not a substring sweep | ✅ pass |

**E7 and E8 were real bugs found in live use, not hypotheticals.** Both regression
tests were confirmed to fail against the pre-fix code before being accepted.

**E1 and E6 are the pair worth showing.** E1 because it is genuinely
counter-intuitive — most people assume a 500 lands in the `catch` block, and it
does not. E6 because it is the specific failure the assignment's Step 3 warns
about: forget it, and one failed request leaves the button dead until reload.

---

## Video shot list

Do these in order; it runs about four minutes.

1. **Show the page loading.** The placeholder line, an empty author, an enabled
   button. Nothing has been requested yet.

2. **Test 1 — click "Get New Quote".** Narrate the loading state as it happens:
   the button greys out and reads "Fetching...". Then a quote and author appear.

   *If it fails:* do not cut. Say what happened and why it is interesting —
   *"that error message says to check my internet connection, but my connection
   is fine. This app depends on a third-party CORS proxy that returns 500s, and
   the message the assignment specifies blames the wrong thing. That's written
   up in my audit notes."* An honest explanation of a real failure is worth more
   than a lucky take.

3. **Click it a few more times.** A different quote each time.

4. **Test 2 — three rapid clicks.** Click as fast as you can. Only one request
   goes out. Open DevTools → Network first so this is visible: **one** entry,
   not three. Explain that the button is disabled *synchronously*, before the
   first `await` — so by the time the browser could process a second click, the
   button is already inert.

5. **Test 3 — kill the network.** DevTools → Network tab → throttling dropdown →
   **Offline**. Click the button.

   Three things to point at:
   - the red error message appears;
   - the Console has **no uncaught promise rejection**;
   - the button **comes back to life**. Say why: *"the restore is in a `finally`
     block. If I'd put it on the success path, this one failure would have left
     the button dead until I reloaded the page — and that's exactly what the
     assignment's Step 3 warns about."*

6. **Go back online and click again — E5.** The quote loads *and* the red error
   message disappears completely. Mention that clearing the text without also
   removing the `error-text` class would leave the next message red.

7. **E1, the counter-intuitive one.** Worth showing in the Console:

   ```js
   const r = await fetch("https://httpstat.us/500");
   r.ok        // false
   ```

   Explain: *"`fetch` doesn't throw on a 500. The server answered, so as far as
   `fetch` is concerned everything went fine. Without the `response.ok` check,
   an error response with a JSON body would sail straight through as success."*

8. **The rate limit — E8.** Click the button rapidly six or seven times, pausing
   for each quote to load. Around the sixth you will get:

   > Quote service is rate limited (about 5 per 30 seconds). Wait a moment, then
   > try again.

   Explain why this one is interesting: *"the API doesn't return an error here.
   It returns HTTP 200 with a perfectly valid payload — the error text is just
   sitting in the quote field, attributed to 'zenquotes.io'. Every structural
   check my code does passes. Without a specific test for it, the app would
   display that as a real quotation."*

   Note that the previous quote stays on screen rather than being wiped.

9. **Optional closer — show the audit.** Open `AUDIT-NOTES.md` and read the API
   measurement table. It demonstrates that the endpoint was tested rather than
   assumed, and that the design flaw found was in the *error message*, not in
   the code.

**Not yet recorded — this is a human task.** No video exists for this repo.
