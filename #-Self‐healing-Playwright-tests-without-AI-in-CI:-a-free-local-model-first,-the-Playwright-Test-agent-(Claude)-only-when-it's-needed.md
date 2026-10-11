
*How I built a locator healer that fixes simple breaks for zero tokens, proves each fix by re-running the test, and only calls the Playwright Test agent (Claude) for the hard cases. Two measured scenarios and the lessons I didn't expect.*

---

## The problem every automation engineer knows

A developer renames a button. Its `data-test` changes from `proceed-1` to something else, the text changes from "Proceed to checkout" to "Continue to checkout", and the next morning your checkout test fails with:

```
waiting for getByTestId('proceed-1')
```

Nothing is broken for the user. The test just lost track of a button. Fixing it takes five minutes, but it happens again and again.

There are three ways to use AI here:

| Approach | Where the AI works | Cost profile |
|---|---|---|
| **Runtime agent** (an LLM drives the browser, e.g. via Playwright MCP) | Every step of every run | Tokens on every CI run |
| **Playwright Test agent (Claude)**, the healer | Once, when a test breaks; it edits the test | Tokens per fix, CI stays plain |
| **A small "System One" decision model** | Once, when a test breaks, for simple decisions | Almost free per fix |

I wanted to see how far the third option goes, and what it takes to combine it with the second one safely.

## The ingredients

**Playwright** runs the tests and does the clicking. I tested everything on a Playwright suite for the public [Practice Software Testing (Toolshop)](https://practicesoftwaretesting.com) demo shop, with page objects, fixtures and a full checkout flow.

**A System One decision model: Jev or Laya.** These are a new kind of model. They don't generate text. You give them a state and a typed question ("which of these options?"), and they return a choice, the probability of every option and a **calibrated confidence**, in one fast pass.

- **[Jev](https://docs.typesafe.ai/api)** (TypeSafe AI) is hosted and paid, at about $0.084 per million input tokens. Output is free.
- **[Laya](https://github.com/NandhaKishorM/laya)** is open source (Apache-2.0) and runs on your own machine.
- Both speak the **same API** (`POST /v1/systemone`), so switching between them is a URL change. I used **Laya** for everything below, on a laptop's integrated Intel Arc GPU, at about **150 ms per decision** once warm. The design doesn't depend on which of the two you pick.

**The Playwright Test agent (Claude)**, Playwright's official **[healer agent](https://playwright.dev/docs/test-agents)**, is the fallback for breaks the small model can't handle.

## Design decision: no AI in CI

My first plan was a runtime agent: an LLM plans the steps, the small model picks each click, Playwright executes. I dropped it, for a reason any QA engineer will recognise.

**A test that adapts at runtime can pass when it should fail.** If "Proceed to checkout" is genuinely broken and the agent finds another route, the test goes green and the bug ships. A spec that runs the same way every time is still the best CI gate.

So the AI works **once, when something breaks**, and its output is a **code change a human reviews**. That's the same philosophy as the Playwright Test agent (Claude): AI at authoring time, plain code at run time.

## The architecture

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

The parts:

- **Memory (`@intent` notes).** A test id tells you *where* an element was, not *what it was for*. So each important locator gets a short note:
  ```ts
  /** @intent button "Proceed to checkout" — cart (step 1) to sign-in (step 2) */
  readonly proceed1Button: Locator = this.page.getByTestId('proceed-1');
  ```
  The purpose matters: the shop has **three different buttons all called "Proceed to checkout"**, one per checkout step.
- **Eyes (perception).** When a test fails, a Playwright fixture lists every visible clickable element on the live page, with its real attributes, in page order, and attaches the list to the test report. The healer runs later and needs no browser to see the page.
- **Decision.** Laya gets the intent and at most 10 candidate elements, and answers with **just a number**: which candidate it is. The healer then builds the new locator from that element's **real** attributes (its `data-test`, or its role and name). **The model can't invent a selector, because it only picks from elements Playwright found on the live page. It can still pick the wrong one**, which is why every fix is verified.
- **Safety rail.** The healer edits the page object, then **re-runs the failing test**. If the test still fails, it puts the file back exactly as it was.
- **Hand-off.** If Laya isn't confident, or its fix fails, the healer writes a ready-made request for the Playwright Test agent (Claude). I chose to paste it in by hand: a person decides when it's worth spending tokens.

### The guardrails, in one list

1. **No AI in CI.** CI runs plain Playwright specs; the healer runs only on demand, after a failure.
2. **Choose, never invent.** The model picks from real elements and never writes selectors.
3. **Written intent** (`@intent`) for every locator the healer may touch.
4. **Controlled questions:** at most 10 options, always in page order, always the same tested wording.
5. **Confidence threshold.** Below it, Laya doesn't touch the code.
6. **Verification by re-running** the failing test.
7. **Automatic undo** when verification fails.
8. **Rules for the fallback:** change only the listed locators and, *if the app itself looks broken, explain instead of changing the test*.
9. **Human review** of every diff.
10. **Paid AI is opt-in.** The Playwright Test agent (Claude) is never called automatically.

---

## Scenario 1: the button is renamed. Laya fixes it alone.

**Simulated change:** the developers renamed the cart's checkout button.

| | Before | After |
|---|---|---|
| `data-test` | `proceed-1` | `checkout-continue` |
| Text | "Proceed to checkout" | "Continue to checkout" |

The test breaks, and a plain text search for "Proceed to checkout" would break too.

**What Laya saw and answered** (10 candidates, top three shown):

```
0.878  button "Continue to checkout"   <- picked
0.092  button "Continue Shopping"
0.006  link   "Practice Software Testing - Toolshop"
confidence 0.78, 243 ms
```

It matched **meaning, not text**. "Proceed" and "Continue to checkout" do the same job. It also avoided the trap: "**Continue** Shopping" shares a word with the new button but does the opposite.

**What the healer did:**
- Built the new locator from the picked element's real id: `getByTestId('checkout-continue')`.
- Updated it in **both** page objects that used `proceed-1`. The duplicate was found through the `@intent` notes.
- Re-ran the test: **passed in 6.8 s**.
- Printed "✅ Fixed and verified", and I reviewed the diff.

**Cost: 0 tokens.** About 0.25 s of Laya time plus one test re-run, all on my laptop.

## Scenario 2: the button becomes an icon. Laya fails safely, and the Playwright Test agent (Claude) fixes it.

**Simulated change:** the button's text is replaced by an arrow.

| | Before | After |
|---|---|---|
| `data-test` | `proceed-1` | `btn-next` |
| Text | "Proceed to checkout" | "→" |

Nothing on the page says "checkout" any more.

**What Laya answered:**

```
0.653  button "Continue Shopping"   <- picked   ❌ wrong
0.218  button "→"
confidence 0.51, 241 ms
```

Laya was **wrong, and 0.51 was just above my 0.5 threshold**, so the healer applied the fix. Then the safety rail did its job:

1. It re-ran the test. The test went back to shopping and **failed at the next step**.
2. The healer **undid its change**. The page objects were back exactly as they were.
3. It wrote the hand-off note:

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

**The Playwright Test agent (Claude)** then:
- ran the test,
- read the snapshot of the failing page and worked out that the "→" next to "Continue Shopping" was the checkout button,
- changed both locators to `getByRole('button', { name: '→' })` and re-ran the test.

**Cost: about 26,000 tokens, 12 tool calls, about 2 minutes.**

On its run the test then hit an unrelated, intermittent failure in the billing-address form. The agent **reported it and did not touch it**, exactly as the rules said. (Re-running the test twice afterwards, it passed both times. It's a flaky step in the suite, now on my list.)

---

## How it saves tokens

| | Scenario 1 (renamed) | Scenario 2 (icon only) |
|---|---|---|
| Fixed by | **Laya** | Playwright Test agent (Claude) |
| Laya | ✅ right, confidence 0.78 | ❌ wrong, confidence 0.51, undone by the safety rail |
| Tokens | **0** | ~26k |
| Time | ~0.25 s decision + ~7 s verification run | ~2 min |

Three places where tokens are saved:

1. **In CI: always zero.** No AI runs while tests pass. A runtime agent, by contrast, has an LLM read the page on every step of every run.
2. **On simple breaks: zero.** Renames and rewordings, in my experience the most common kind of locator break, are fixed and verified by Laya locally. The one Playwright Test agent (Claude) run I measured cost about 26k tokens and 2 minutes, and every break Laya handles avoids a session like that. I didn't send scenario 1 to the agent, so I can't give its exact cost, but it would have been the same kind of session.
3. **On hard breaks: only when you decide.** The paid fallback starts only when a person pastes the hand-off note, and the note already contains the diagnosis (broken locator, files, intent, what Laya tried), so the agent doesn't start from zero.

The pattern is **an escalation ladder**:

```
Laya (free, ~0.2 s) → verify → Playwright Test agent (Claude) (tokens, ~minutes) → human
```

Each step costs more and can handle more.

---

## What I learned along the way

**1. Read the real API reference, not the landing page.** Jev's marketing site shows `POST /v1/decide`. The real API is `POST /v1/systemone` with a `questions` map. A reseller exposed it at yet another path. I confirmed endpoints from their error codes before spending money: 404 means no route, 401 means the route exists, and "insufficient credit" means the request passed validation.

**2. "Open source and free" needs checking.** I'd heard Jev was open source. It isn't: it's a hosted, paid model. **Laya** is the open-source one, and it uses the same API.

**3. Small models are sensitive to wording.** Same page, same three buttons, same correct answer, and the confidence swung from **0.08 to 0.76** just from how the question was phrased. The fix is to let **code** build every question in one tested format, never by hand.

**4. Option order changes confidence.** PowerShell sent my options in reverse order (its `@{}` tables are unordered), and confidence dropped from **0.76 to 0.41** for the same correct answer. In code, the options always go in page order.

**5. Read the model's own warnings.** Laya warned at startup that confidence for questions with **11+ options** is uncalibrated, and its English model reads only about **512 tokens**. Those two lines shaped the whole perception layer: at most 10 candidates, footer dropped, main content first.

**6. "Playwright lists, the model chooses" removes a whole class of errors.** The model answers with a number and the locator is built from the real element, so it can't hallucinate a selector. It can still choose the wrong element, which is what verification is for.

**7. A healer needs to know what you meant.** Test ids say *where*, not *why*. A one-line `@intent` note per locator made healing possible, and it documents the page objects for people too.

**8. Capture the page when the test fails.** A tiny auto-fixture that attaches the element list on failure means the healer never has to replay the test to see the page.

**9. Verification beats confidence.** The wrong answer in scenario 2 came with confidence 0.51. The re-run caught it. The re-run also caught *my* bug: on Windows, a `\` in the test path made Playwright find no tests, and the healer correctly treated that as "not fixed" and undid its change.

**10. Calibrate the threshold from data.** In my runs the right answers scored 0.78 and 0.87, and the wrong one 0.51. A threshold of 0.6 would have caught it, but three data points aren't a rule.

**11. Hardware matters, and installs can hide it.** A plain `pip install` gives you CPU-only PyTorch. With the Intel GPU build, Laya's first call took 9.5 s (warm-up) and every call after that about 150 ms. A CPU fallback doesn't fail; it's just slower, so check the device at startup.

**12. Know what you're competing with.** The deterministic spec runs checkout in about 7 seconds for free, every time. The healer doesn't replace it. It keeps it alive when the UI changes.

## Limits, and how to solve them

| Limit | Solution |
|---|---|
| **Only `getByTestId` breakages are detected for now.** | Other locator types (`getByRole`, `getByText`, `getByLabel`, CSS) need only small framework changes: extend the failure pattern in `heal.ts` to recognise them, and match them to their `@intent` note in `intents.ts`. The decision part stays the same, because the model only ever chooses between elements on the page. |
| **Only clickable elements are collected.** | Inputs, dropdowns and checkboxes can be added to perception the same way. |
| **Elements without text or a label are invisible to perception**, which is partly why scenario 2 failed. | Add `aria-label`s to icon-only buttons. That fixes perception **and** improves accessibility. |
| **Small context:** Laya's English model reads about 512 tokens, so busy pages are trimmed to 10 candidates and the right one can be cut. | When you need more context or more candidates, **switch to Jev**: about 32k–64k tokens and up to 255 options per question. It uses the same API, so only the config changes (plus raising the 10-option cap). Laya's multilingual model, with up to about 8k tokens, is a free middle ground. |
| **The 0.5 confidence threshold isn't calibrated.** A wrong answer scored 0.51. | Run the healer over many simulated breakages, record confidence against correctness, and choose the threshold from the data. Verification stays as the safety net either way. |
| **The hand-off is manual.** | For teams happy to spend the tokens, the healer can start the Playwright Test agent (Claude) automatically through the Claude Code command line, ideally opening a pull request for review rather than changing tests silently. |

## Try it

The code is on GitHub: **[playwright-laya-healer](https://github.com/sahil9256/playwright-laya-healer)**. It includes both scenarios as a switch, so you can watch Laya fix the first and hand the second to the Playwright Test agent (Claude).

You'll need Node.js 24+, Python for Laya (CPU works, a GPU is faster), and Claude Code to run the Playwright Test agent (Claude) fallback.
