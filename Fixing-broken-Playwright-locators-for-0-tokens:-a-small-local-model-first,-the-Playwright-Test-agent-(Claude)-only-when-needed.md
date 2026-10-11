<html>
<body>
<p><em>Most broken locators don't need a big model thinking for two minutes. I built a healer that fixes the simple ones locally, in seconds, for zero tokens. It checks every fix by re-running the test, and it saves the Playwright Test agent (Claude) for the cases that really need it. Here are two scenarios I measured, and a few things I didn't see coming.</em></p>
<h2>TL;DR</h2>

Broken locator | Who fixed it | Tokens | Time
-- | -- | -- | --
Button renamed (new id and text) | Local decision model (Laya) | 0 | ~0.25 s decision + ~7 s verification
Button turned into an icon "→" | Playwright Test agent (Claude), after Laya failed safely | ~26,000 | ~2 minutes


<p>The savings come from four places.</p>
<p><strong>Simple breaks are free and take seconds.</strong> Renames and rewordings are, in my experience, the most common kind of locator break, and Laya fixes and verifies them locally. The one agent run I measured cost about 26k tokens and 2 minutes, so every break Laya handles avoids a session like that. I didn't send scenario 1 to the agent, so I can't give you its exact cost. It would have been the same kind of session.</p>
<p><strong>Passing tests cost nothing.</strong> No AI runs in CI. A runtime agent, by comparison, has an LLM read the page at every step of every run.</p>
<p><strong>Hard breaks get a head start.</strong> The hand-off note already holds the diagnosis (broken locator, files, intent, what Laya tried), so the agent doesn't start from zero.</p>
<p><strong>You decide when to spend.</strong> The paid fallback only starts when a person pastes the hand-off note.</p>
<p>Time matters as much as tokens here. A Laya decision takes about 0.2 s, so the total is dominated by re-running the test to verify the fix, and you'd want to do that anyway.</p>
<p>If I had to draw it, it's an escalation ladder, and each step costs more and can handle more:</p>
<pre><code>Laya (free, ~0.2 s) → verify → Playwright Test agent (Claude) (tokens, ~minutes) → human
</code></pre>
<hr>
<h2>What I learned along the way</h2>
<p><strong>Read the real API reference, not the landing page.</strong> Jev's marketing site shows <code>POST /v1/decide</code>. The real API is <code>POST /v1/systemone</code> with a <code>questions</code> map, and a reseller exposed it at yet another path. Before spending any money, I confirmed the endpoints from their error codes. A 404 means no route, a 401 means the route exists, and "insufficient credit" means the request got through validation.</p>
<p><strong>"Open source and free" needs checking.</strong> I'd heard Jev was open source. It isn't. It's a hosted, paid model. Laya is the open-source one, and it speaks the same API.</p>
<p><strong>Small models are touchy about wording.</strong> Same page, same three buttons, same correct answer, and the confidence swung from 0.08 to 0.76 just from how I phrased the question. The fix was to let code build every question in one tested format and never write them by hand.</p>
<p><strong>Option order matters too.</strong> PowerShell sent my options in reverse order (its <code>@{}</code> tables are unordered), and confidence dropped from 0.76 to 0.41 for the same correct answer. In code, options now always go in page order.</p>
<p><strong>Read the model's own warnings.</strong> At startup, Laya said that confidence for questions with 11 or more options is uncalibrated, and that its English model reads only about 512 tokens. Those two lines shaped my whole perception layer: at most 10 candidates, footer dropped, main content first.</p>
<p><strong>Letting Playwright list and the model choose kills a whole class of errors.</strong> The model answers with a number and the locator is built from the real element, so it can't hallucinate a selector. It can still choose the wrong element, which is what verification is for.</p>
<p><strong>Verification beats confidence.</strong> The wrong answer in scenario 2 came with a confidence of 0.51, and the re-run caught it. The re-run also caught my own bug. On Windows, a <code>\</code> in the test path made Playwright find no tests, and the healer correctly counted that as "not fixed" and undid its change.</p>
<p><strong>The confidence threshold needs real data.</strong> My right answers scored 0.78 and 0.87, and the wrong one scored 0.51. A threshold of 0.6 would have caught it, but three data points aren't a rule.</p>
<p><strong>Check your hardware.</strong> A plain <code>pip install</code> gives you CPU-only PyTorch. With the Intel GPU build, Laya's first call took 9.5 s (warm-up) and every call after that took about 150 ms. A CPU fallback doesn't fail loudly, it's just slower, so check the device at startup.</p>
<p><strong>Know what you're competing with.</strong> The plain spec runs the checkout in about 7 seconds, for free, every time. The healer doesn't replace it. It keeps it alive when the UI changes.</p>
<h2>Limits, and what I'd do about them</h2>
<ul>
<li><strong>Only <code>getByTestId</code> breaks are detected for now.</strong> Other locator types (<code>getByRole</code>, <code>getByText</code>, <code>getByLabel</code>, CSS) need small framework changes: extend the failure pattern in <code>heal.ts</code> to recognise them, and match them to their <code>@intent</code> note in <code>intents.ts</code>. The decision part stays the same, because the model only ever chooses between elements on the page.</li>
<li><strong>Only clickable elements are collected.</strong> Inputs, dropdowns and checkboxes can be added to perception in the same way.</li>
<li><strong>Elements without text or a label are invisible to perception.</strong> That's partly why scenario 2 failed. Adding <code>aria-label</code>s to icon-only buttons fixes perception and helps accessibility too.</li>
<li><strong>Small context.</strong> Laya's English model reads about 512 tokens, so busy pages get trimmed to 10 candidates, and the right one can get cut. If you need more room, switch to Jev, which handles about 32k to 64k tokens and up to 255 options per question. It's the same API, so only the config changes (plus raising the 10-option cap). Laya's multilingual model, with up to about 8k tokens, is a free middle ground.</li>
<li><strong>The 0.5 threshold isn't calibrated.</strong> A wrong answer scored 0.51. The proper fix is to run the healer over many simulated breaks, record confidence against correctness, and pick the threshold from that data. Verification stays as the safety net either way.</li>
<li><strong>The hand-off is manual.</strong> If your team is happy to spend the tokens, the healer could start the Playwright Test agent (Claude) automatically through the Claude Code command line, ideally opening a pull request for review instead of changing tests silently.</li>
</ul>
<h2>Try it</h2>
<p>The code is on GitHub: <a href="https://github.com/sahil9256/playwright-laya-healer">playwright-laya-healer</a>. Both scenarios are included as a switch, so you can watch Laya fix the first one and hand the second to the Playwright Test agent (Claude).</p>
<p>You'll need Node.js 24+, Python for Laya (CPU works, a GPU is faster), and Claude Code to run the Playwright Test agent (Claude) fallback.</p></body></html><!--EndFragment-->
</body>
</html># Fixing broken Playwright locators for 0 tokens: a small local model first, the Playwright Test agent (Claude) only when needed

*Most broken locators don't need a big model thinking for two minutes. I built a healer that fixes the simple ones locally, in seconds, for zero tokens. It checks every fix by re-running the test, and it saves the Playwright Test agent (Claude) for the cases that really need it. Here are two scenarios I measured, and a few things I didn't see coming.*

## TL;DR

| Broken locator | Who fixed it | Tokens | Time |
|---|---|---|---|
| Button renamed (new id and text) | Local decision model (Laya) | **0** | ~0.25 s decision + ~7 s verification |
| Button turned into an icon "→" | Playwright Test agent (Claude), after Laya failed safely | ~26,000 | ~2 minutes |

Every simple break the small model handles is one agent session you don't have to pay for, in tokens or in waiting.

---

## The problem

You know this one. A developer renames a button. Its `data-test` goes from `proceed-1` to something else, the text changes from "Proceed to checkout" to "Continue to checkout", and the next morning your checkout test is red:

```
waiting for getByTestId('proceed-1')
```

Nothing is broken for the user. The test just lost track of a button. Fixing it by hand takes about five minutes, but it keeps happening. Handing it to an AI agent saves your time, but you pay in tokens and a couple of minutes of agent work for what is often a one-word change.

I looked at three ways of using AI here, and they cost very different amounts:

| Approach | Where the AI works | Cost |
|---|---|---|
| Runtime agent (an LLM drives the browser, e.g. via Playwright MCP) | Every step of every run | Tokens on every CI run |
| Playwright Test agent (Claude), the healer | Once, when a test breaks. It edits the test. | Tokens per fix, CI stays plain |
| A small "System One" decision model | Once, when a test breaks, for simple decisions | Almost free per fix |

What I wanted to know was how many breaks the cheap, fast third option can handle on its own, and how to pass the rest to the second option without it going wrong.

## What I used

**Playwright** runs the tests and does the clicking. I tried everything on a Playwright suite for the public [[Practice Software Testing (Toolshop)](https://practicesoftwaretesting.com/)](https://practicesoftwaretesting.com) demo shop. It has page objects, fixtures and a full checkout flow, so it's a reasonable stand-in for a real project.

**A System One decision model, Jev or Laya.** These are a different kind of model. They don't write text. You give them a state and a typed question ("which of these options?"), and in one quick pass they return a choice, a probability for every option, and a calibrated confidence.

- [[Jev](https://docs.typesafe.ai/api)](https://docs.typesafe.ai/api) (TypeSafe AI) is hosted and paid, about $0.084 per million input tokens. Output is free.
- [[Laya](https://github.com/NandhaKishorM/laya)](https://github.com/NandhaKishorM/laya) is open source (Apache-2.0) and runs on your own machine.

Both use the same API (`POST /v1/systemone`), so moving between them is a URL change. I used Laya for everything below, on a laptop's integrated Intel Arc GPU. Once warm, it took about 150 ms per decision. Nothing in the design depends on which one you pick.

**The Playwright Test agent (Claude)** is Playwright's official [[healer agent](https://playwright.dev/docs/test-agents)](https://playwright.dev/docs/test-agents). It's my fallback for breaks the small model can't handle.

## Why the AI only runs when something breaks

My first idea was a runtime agent. An LLM plans the steps, the small model picks each click, Playwright executes. I dropped it for two reasons.

The first is cost. It burns tokens and time on every step of every run, even on days when nothing is broken.

The second is trust, and it bothered me more. A test that adapts at runtime can pass when it should fail. Say "Proceed to checkout" is genuinely broken, and the agent finds another way through. The test goes green and the bug ships.

So the AI works once, when something breaks, and what it produces is a code change that a human reviews. While your tests pass, the AI costs nothing. It's the same idea as the Playwright Test agent (Claude): AI at authoring time, plain code at run time.

## How it works

```
npx playwright test ── ✅ pass ──► done (no AI involved)
        │
        ❌ waiting for getByTestId('proceed-1')
        ▼
npm run heal
   1. REPORT   which locator broke?           test-results/results.json
   2. MEMORY   what was it meant to be?       @intent note in the page object
   3. EYES     what was on the page?          snapshot saved when the test failed
   4. LAYA     which element is it now?       choice + confidence, ~0.2 s, free
   5. FIX + VERIFY: edit page object → re-run the failing test
        ├── ✅ passes → keep it; a human reviews the diff
        └── ❌ fails, or confidence < threshold → UNDO → hand-off note → Playwright Test agent (Claude)
```

A few of these steps need a bit more explanation.

**Memory.** A test id tells you where an element was, not what it was for. So I added a short note above each important locator:

```ts
/** @intent button "Proceed to checkout" — cart (step 1) to sign-in (step 2) */
readonly proceed1Button: Locator = this.page.getByTestId('proceed-1');
```

The purpose matters here, because the shop has three different buttons that are all called "Proceed to checkout", one for each checkout step.

**Eyes.** When a test fails, a Playwright fixture lists every visible clickable element on the live page, with its real attributes and in page order, and attaches that list to the test report. The healer runs later and doesn't need a browser to know what the page looked like.

**Decision.** Laya gets the intent plus at most 10 candidate elements, and it answers with just a number: which candidate it is. The healer then builds the new locator from that element's real attributes (its `data-test`, or its role and name). The model can't invent a selector, because it only picks from things Playwright actually found on the page. It can still pick the wrong one, though, and that's why every fix gets verified.

**Safety rail.** The healer edits the page object and re-runs the failing test. If the test still fails, it puts the file back exactly as it was.

**Hand-off.** If Laya isn't confident, or its fix fails, the healer writes a ready-made request for the Playwright Test agent (Claude). I paste it in by hand on purpose. I want a person to decide when it's worth spending tokens.

### The rules I ended up with

Some of these came from design, some from getting burned:

1. AI runs only after a failure. CI runs plain Playwright specs, and the healer runs on demand.
2. The model chooses, it never invents. It picks from real elements and never writes selectors.
3. Every locator the healer may touch has an `@intent` note.
4. Questions are controlled: at most 10 options, always in page order, always in the same tested wording.
5. Below the confidence threshold, Laya doesn't touch the code.
6. Every fix is verified by re-running the failing test, and undone automatically if it fails.
7. The fallback agent gets strict rules: change only the listed locators, and if the app itself looks broken, explain instead of editing the test.
8. A human reviews every diff, and the paid agent is never called automatically.

---

## Scenario 1: the button is renamed, and Laya fixes it alone

I simulated the developers renaming the cart's checkout button.

| | Before | After |
|---|---|---|
| `data-test` | `proceed-1` | `checkout-continue` |
| Text | "Proceed to checkout" | "Continue to checkout" |

The test breaks, and a plain text search for "Proceed to checkout" would have broken too.

This is what Laya saw and answered (10 candidates, top three shown):

```
0.878  button "Continue to checkout"   <- picked
0.092  button "Continue Shopping"
0.006  link   "Practice Software Testing - Toolshop"
confidence 0.78, 243 ms
```

It matched meaning, not text. "Proceed" and "Continue to checkout" do the same job. It also stepped around a nasty trap: "Continue Shopping" shares a word with the new button but does the opposite thing.

From there the healer did its job. It built the new locator from the picked element's real id, `getByTestId('checkout-continue')`, and updated it in both page objects that used `proceed-1`. It found the duplicate through the `@intent` notes. Then it re-ran the test, which passed in 6.8 s, and printed "Fixed and verified". I reviewed the diff and that was it.

The cost was 0 tokens. It was about 0.25 s of Laya time plus one test re-run, all on my laptop.

## Scenario 2: the button becomes an icon, Laya fails safely, and the agent steps in

This time I replaced the button's text with an arrow.

| | Before | After |
|---|---|---|
| `data-test` | `proceed-1` | `btn-next` |
| Text | "Proceed to checkout" | "→" |

Nothing on the page says "checkout" anymore. Here's what Laya answered:

```
0.653  button "Continue Shopping"   <- picked   ❌ wrong
0.218  button "→"
confidence 0.51, 241 ms
```

Laya was wrong, and 0.51 was just above my 0.5 threshold, so the healer applied the fix. Then the safety rail earned its place. The re-run took the test back to shopping, where it failed at the next step. The healer undid its change, so the page objects were back exactly as they had been, and it wrote the hand-off note:

```
Use the playwright-test-healer agent to fix the failing test
tests/spec/e2e/checkout/checkout.spec.ts:7 (project toolshop-e2e).
The locator getByTestId('proceed-1') no longer finds anything. It is defined in:
- tests/pages/pom/cart.page.ts:6 (proceed1Button)
- tests/pages/pom/checkout.page.ts:15 (proceed1Button)
It was meant to be: button "Proceed to checkout" — cart (step 1) to sign-in (step 2).
The fast local healer (Laya) could not fix it: it tried getByTestId('continue-shopping'),
but the test still failed, so the change was undone.
Rules: change only the locator(s) listed above, keep the @intent comments, …
If the app itself looks broken, do not change the test; explain why instead.
```

The Playwright Test agent (Claude) took it from there. It ran the test and read the snapshot of the failing page. It worked out that the "→" sitting next to "Continue Shopping" was the checkout button. Then it changed both locators to `getByRole('button', { name: '→' })` and re-ran the test.

That cost about 26,000 tokens, 12 tool calls and roughly 2 minutes.

On its run, the test also hit an unrelated, intermittent failure in the billing-address form. The agent reported it and left it alone, exactly as the rules said. I re-ran the test twice afterwards and it passed both times, so it's a flaky step in the suite that's now on my list.

---

## Where the tokens and time actually go

| | Scenario 1 (renamed) | Scenario 2 (icon only) |
|---|---|---|
| Fixed by | Laya | Playwright Test agent (Claude) |
| Laya | ✅ right, confidence 0.78 | ❌ wrong, confidence 0.51, undone by the safety rail |
| Tokens | 0 | ~26k |
| Time | ~0.25 s decision + ~7 s verification | ~2 min |

The savings come from four places.

**Simple breaks are free and take seconds.** Renames and rewordings are, in my experience, the most common kind of locator break, and Laya fixes and verifies them locally. The one agent run I measured cost about 26k tokens and 2 minutes, so every break Laya handles avoids a session like that. I didn't send scenario 1 to the agent, so I can't give you its exact cost. It would have been the same kind of session.

**Passing tests cost nothing.** No AI runs in CI. A runtime agent, by comparison, has an LLM read the page at every step of every run.

**Hard breaks get a head start.** The hand-off note already holds the diagnosis (broken locator, files, intent, what Laya tried), so the agent doesn't start from zero.

**You decide when to spend.** The paid fallback only starts when a person pastes the hand-off note.

Time matters as much as tokens here. A Laya decision takes about 0.2 s, so the total is dominated by re-running the test to verify the fix, and you'd want to do that anyway.

If I had to draw it, it's an escalation ladder, and each step costs more and can handle more:

```
Laya (free, ~0.2 s) → verify → Playwright Test agent (Claude) (tokens, ~minutes) → human
```

---

## What I learned along the way

**Read the real API reference, not the landing page.** Jev's marketing site shows `POST /v1/decide`. The real API is `POST /v1/systemone` with a `questions` map, and a reseller exposed it at yet another path. Before spending any money, I confirmed the endpoints from their error codes. A 404 means no route, a 401 means the route exists, and "insufficient credit" means the request got through validation.

**"Open source and free" needs checking.** I'd heard Jev was open source. It isn't. It's a hosted, paid model. Laya is the open-source one, and it speaks the same API.

**Small models are touchy about wording.** Same page, same three buttons, same correct answer, and the confidence swung from 0.08 to 0.76 just from how I phrased the question. The fix was to let code build every question in one tested format and never write them by hand.

**Option order matters too.** PowerShell sent my options in reverse order (its `@{}` tables are unordered), and confidence dropped from 0.76 to 0.41 for the same correct answer. In code, options now always go in page order.

**Read the model's own warnings.** At startup, Laya said that confidence for questions with 11 or more options is uncalibrated, and that its English model reads only about 512 tokens. Those two lines shaped my whole perception layer: at most 10 candidates, footer dropped, main content first.

**Letting Playwright list and the model choose kills a whole class of errors.** The model answers with a number and the locator is built from the real element, so it can't hallucinate a selector. It can still choose the wrong element, which is what verification is for.

**Verification beats confidence.** The wrong answer in scenario 2 came with a confidence of 0.51, and the re-run caught it. The re-run also caught my own bug. On Windows, a `\` in the test path made Playwright find no tests, and the healer correctly counted that as "not fixed" and undid its change.

**The confidence threshold needs real data.** My right answers scored 0.78 and 0.87, and the wrong one scored 0.51. A threshold of 0.6 would have caught it, but three data points aren't a rule.

**Check your hardware.** A plain `pip install` gives you CPU-only PyTorch. With the Intel GPU build, Laya's first call took 9.5 s (warm-up) and every call after that took about 150 ms. A CPU fallback doesn't fail loudly, it's just slower, so check the device at startup.

**Know what you're competing with.** The plain spec runs the checkout in about 7 seconds, for free, every time. The healer doesn't replace it. It keeps it alive when the UI changes.

## Limits, and what I'd do about them

- **Only `getByTestId` breaks are detected for now.** Other locator types (`getByRole`, `getByText`, `getByLabel`, CSS) need small framework changes: extend the failure pattern in `heal.ts` to recognise them, and match them to their `@intent` note in `intents.ts`. The decision part stays the same, because the model only ever chooses between elements on the page.
- **Only clickable elements are collected.** Inputs, dropdowns and checkboxes can be added to perception in the same way.
- **Elements without text or a label are invisible to perception.** That's partly why scenario 2 failed. Adding `aria-label`s to icon-only buttons fixes perception and helps accessibility too.
- **Small context.** Laya's English model reads about 512 tokens, so busy pages get trimmed to 10 candidates, and the right one can get cut. If you need more room, switch to Jev, which handles about 32k to 64k tokens and up to 255 options per question. It's the same API, so only the config changes (plus raising the 10-option cap). Laya's multilingual model, with up to about 8k tokens, is a free middle ground.
- **The 0.5 threshold isn't calibrated.** A wrong answer scored 0.51. The proper fix is to run the healer over many simulated breaks, record confidence against correctness, and pick the threshold from that data. Verification stays as the safety net either way.
- **The hand-off is manual.** If your team is happy to spend the tokens, the healer could start the Playwright Test agent (Claude) automatically through the Claude Code command line, ideally opening a pull request for review instead of changing tests silently.

## Try it

The code is on GitHub: [[playwright-laya-healer](https://github.com/sahil9256/playwright-laya-healer)](https://github.com/sahil9256/playwright-laya-healer). Both scenarios are included as a switch, so you can watch Laya fix the first one and hand the second to the Playwright Test agent (Claude).

You'll need Node.js 24+, Python for Laya (CPU works, a GPU is faster), and Claude Code to run the Playwright Test agent (Claude) fallback.