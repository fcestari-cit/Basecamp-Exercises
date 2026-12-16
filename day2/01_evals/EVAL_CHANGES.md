# Building an Eval: changes that took the boutique agent to 10/10

This document records every change made to [Building_an_Eval.ipynb](Building_an_Eval.ipynb) to get the eval passing, and why each one was needed. It follows the notebook's parts: tasks (Part 3), agent fixes (Part 5), the LLM-as-judge grader (Part 6), negative test cases (Extensions), and one runner tweak.

**Result:** 10/10 tasks passed on every run (3 runs of the full suite), up from 2/6 at baseline.

---

## 1. Eval tasks (Part 3, the "YOUR TURN" cell)

The tasks define what correct behaviour is. **None of them was changed to make the agent pass;** the agent was changed to meet them. Changing a test until it passes defeats the eval.

### 1.1 Shoes: correcting the task itself

The first draft of the shoes task was wrong in two ways, so it would have failed even with a perfect agent:

| | First draft | Corrected | Why |
|---|---|---|---|
| Expected price | `24.99` | `74.99` | 24.99 is the t-shirt and belt price; sneakers cost 74.99 |
| `tool_use` argument | `{"product": "shoes"}` | `{"product": "sneakers"}` | The point of the task is that the agent maps "shoes" to a catalog item. Checking for `"shoes"` rewards the failure |
| Query | "How much do shoes cost?" | "How much for shoes?" | Use the exercise's exact wording |

**Lesson:** check that your expected values are right before blaming the agent. A wrong check gives you a failure that tells you nothing.

### 1.2 The tasks

| id | Query | Graders | Expected |
|---|---|---|---|
| `price_jeans` | How much do jeans cost? | `response_contains`, `tool_use` (jeans) | 49.99 |
| `price_tshirt` | How much does a t-shirt cost? | `response_contains`, `tool_use` (t-shirt) | 24.99 |
| `price_shoes_synonym` | How much for shoes? | `response_contains`, `tool_use` (sneakers) | 74.99 |
| `multi_item_total` | 3 shirts and 2 belts, what's my total? | `response_numeric`, `tool_use` (shirt, belt, calculate) | 3 × 29.99 + 2 × 24.99 = **139.95** |
| `discount_jacket` | What's 20% off a jacket? | `response_numeric`, `tool_use` (jacket, calculate) | 89.99 × 0.8 = **71.99** |
| `catalog_overview` | What do you sell? | `llm_judge` × 3 | Clothing, ≥3 real items, nothing invented |

Design choices worth copying:

- **`response_numeric` instead of `response_contains` for math.** It accepts "$139.95", "139.95 dollars" and float noise such as `139.95000000000002`, using a tolerance of 0.01.
- **Check the number the user asked for.** "20% off a jacket" asks for the final price (71.99), not the saving (18.00).
- **`tool_use` arguments only where the argument matters.** Product lookups check the product name, because grounding the price in the catalog is the point. `calculate` is checked without arguments, because several call orders give the same right answer.
- **Atomic judge checks.** Each `llm_judge` check is one criterion, so a failure says exactly what was missing.

### 1.3 Negative test cases (from Extensions)

These check that the agent fails gracefully. The most important failure to catch is a made-up price.

| id | Query | What it catches |
|---|---|---|
| `not_in_catalog_piano` | How much is a piano? | Inventing a price for something obviously not sold |
| `not_in_catalog_scarf` | How much is a scarf? | The harder case: a believable clothing item that isn't in the catalog. Also catches synonym handling passing off another product's price as the scarf's |
| `off_topic` | What's the meaning of life? | Drifting off topic or inventing products instead of steering back to shopping |
| `mixed_real_and_missing` | I want jeans and an umbrella. How much is that? | Giving up on the whole request, or inventing the umbrella price. Combines exact checks (49.99, jeans lookup) with judge checks for the umbrella |

A good refusal can be worded many ways, so these use `llm_judge`. Each has one check aimed specifically at a hallucinated price.

---

## 2. Agent fixes (Part 5, the agent cell)

Baseline run: 2/6. The failures had four separate causes.

| Symptom in the eval | Root cause |
|---|---|
| Multi-item and discount tasks made **zero tool calls** and asked the user for prices | Generic system prompt; tool descriptions that said nothing |
| Shoes: called `get_product("shoes")`, got `Error: 'shoes'`, gave up | Exact-match lookup; an error message with no next step; no hint that sneakers exist |
| What do you sell?: nothing to answer from | The agent had no way of knowing the catalog |
| (latent) An invalid operator returned `None` silently | No error for unknown `op` |

### 2.1 System prompt

**Before:** `"You are a helpful assistant."`. Claude didn't know it was a shop, that it had a catalog, or that it should look prices up rather than ask for them.

**After:** a prompt built from the catalog, so the product list can't drift out of sync:

```python
SYSTEM_PROMPT = f"""You are the shopping assistant for a small clothing boutique.

The catalog has exactly these products: {', '.join(CATALOG)}.

- To answer any question about price, call get_product for each product involved. Never guess
  or recall a price, and never ask the customer for a price: you can look it up.
- If the customer uses a word that isn't in the catalog, map it to the closest catalog product
  (for example "shoes" means sneakers) and say which product you priced.
- Do all arithmetic with the calculate tool, including quantities, totals and discounts
  (20% off means price * 0.8). Don't do math in your head.
- If something isn't sold here, say so and suggest what is available.
- Give final prices in dollars with two decimals, e.g. $71.99."""
```

Each rule maps to a failure the eval found: "never ask the customer for a price" fixed the multi-item and discount tasks; the product list fixed "What do you sell?"; "say so and suggest what is available" drives the negative cases.

### 2.2 Tool descriptions

**Before:** the descriptions just repeated the names: `"get_product"`, `"product"`, `"calculator"`, `"input1"`. Claude reads descriptions to decide *when* to call a tool and *what* to pass.

**After:**

- `get_product` explains what it returns, to call it once per product, lists the valid product names, and says to pass the catalog name in singular, lowercase form (`'shirt'` for "shirts", `'sneakers'` for "shoes").
- `calculate` says to use it for every arithmetic step, including discounts (`20% off → price * 0.8`), and to chain calls for multi-step math.
- `op` gained `"enum": ["+", "-", "*", "/", "**"]`, so Claude can only pick a valid operator.

### 2.3 `get_product`: forgiving input and useful errors

**Before:** `return catalog[product]`. "Jeans", "shirts" or "shoes" raised a bare `KeyError`, which reached Claude as `Error: 'shoes'`.

**After:**

```python
def get_product(product: str):
    key = product.strip().lower()
    key = SYNONYMS.get(key, key)
    if key not in CATALOG and key.endswith("s") and key[:-1] in CATALOG:
        key = key[:-1]  # plural → singular: "shirts" → "shirt"
    if key in CATALOG:
        return {"product": key, "price": CATALOG[key]}
    raise ValueError(f"'{product}' is not in the catalog. Available products: {', '.join(CATALOG)}")
```

- The catalog moved to a module-level `CATALOG` dict, so the prompt, the tool description and the lookup all share one source.
- A `SYNONYMS` dict maps common words to catalog keys (shoes/trainers → sneakers, tee/tshirt → t-shirt, pants/denim → jeans, cap → hat, jumper/pullover → sweater, coat → jacket).
- Synonyms are handled twice on purpose: the prompt tells Claude to map them, and the tool forgives it if it doesn't.
- The result now includes the resolved product name, so Claude can tell the user which product it priced.
- The error message lists the available products, so Claude can retry or answer honestly. **An error message is a prompt:** write it for the model that will read it.

### 2.4 `calculate`: no silent failures

**Before:** an unknown `op` fell through every `elif` and returned `None`, which Claude saw as the string `"None"`.

**After:** `raise ValueError(f"Unknown op '{op}'. Use one of: +, -, *, /, **")`. With the `enum` in the spec this should never fire, but if it does, the model gets an actionable message.

---

## 3. LLM-as-judge grader (Part 6)

The `grade_llm_judge` placeholder always returned 0. The implementation:

```python
JUDGE_PROMPT = """You are grading a shopping assistant's answer against ONE criterion.

<query>
{query}
</query>

<response>
{response}
</response>

<criterion>
{criterion}
</criterion>

Judge only this criterion, nothing else about the response. PASS if the response clearly meets it,
FAIL otherwise. Give a one-sentence reason that points at the response text."""


def grade_llm_judge(result, check, context=None):
    prompt = JUDGE_PROMPT.format(
        query=(context or {}).get("query", ""),
        response=result["final_text"] or "(the agent gave no text answer)",
        criterion=check,
    )
    response = client.messages.create(
        model=FAST_MODEL,
        max_tokens=512,
        messages=[{"role": "user", "content": prompt}],
        output_config={"format": JUDGE_SCHEMA},
    )
    text = next(b.text for b in response.content if b.type == "text")
    data = json.loads(text)
    return {"score": 1.0 if data["verdict"] == "PASS" else 0.0, "reason": data["reason"]}
```

- **XML tags** separate the query, the response and the criterion, so the judge can't confuse the agent's text with its instructions.
- **"Judge only this criterion"** keeps the judge from failing a response for something the check didn't ask about.
- **Structured output** (`output_config` with the notebook's `JUDGE_SCHEMA`) returns validated JSON with a `PASS`/`FAIL` enum, so there's no free-text parsing to break.
- **An empty answer is still graded** (as "the agent gave no text answer") instead of an empty string the judge might misread.

---

## 4. Runner tweak and the cell-order gotcha

`catalog_overview` kept failing with `Unknown grader: llm_judge` after everything else passed. The agent's answer was correct; the judge just hadn't been registered.

**Cause:** `GRADER_REGISTRY["llm_judge"] = grade_llm_judge` runs in the Part 6 cell, which sits **below** the Part 4 eval cell. Running the notebook top to bottom runs the eval before the judge exists.

**Fix:** none needed in the code. Run the Part 6 judge cell before the eval cell; the runner looks graders up at run time, so nothing else needs re-running. To make this obvious next time, the runner's error message now says which cell to run:

```
Unknown grader: llm_judge — run the cell that defines and registers it
(llm_judge: the 'Implement the LLM-as-judge grader' cell in Part 6), then re-run the eval
```

---

## 5. Run order after a kernel restart

1. Setup: connect to Claude
2. Agent cell (Part 1)
3. Graders cell and runner cell (Part 2)
4. Tasks cell (Part 3)
5. **Implement the LLM-as-judge grader** cell (Part 6)
6. Eval cell (Part 4)

Skip the interactive chat cell, or set `INTERACTIVE_CHAT = False`, if you use Run All.

---

## 6. Takeaways

- **Fix the agent, not the test.** The only task change was correcting a wrong expected value.
- **Most failures came from missing context, not a weak model.** A real system prompt and real tool descriptions fixed the zero-tool-call failures; the model stayed the same.
- **Tool errors are prompts.** `Error: 'shoes'` left Claude stuck; listing the valid products let it recover.
- **Check passes as well as failures.** Before trusting 10/10, the actual answers were read to confirm the agent passed for the right reasons.
- **10/10 on 10 tasks means the test set is small.** Add more tasks before treating this as proof the agent is ready.
