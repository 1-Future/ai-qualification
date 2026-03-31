# AI Qualification Framework

A decision framework for determining when AI belongs in a feature. Not every problem needs AI — most don't. This framework helps you figure out which ones do.

The question isn't "can AI do this?" — it's **"will it execute properly and reliably?"**

---

## The Hard/Soft Rule

AI works when output is **soft**. AI fails when output is **hard**.

| Output type | AI reliability | Examples |
|-------------|---------------|----------|
| **Soft** — flavor, text, suggestions, creative | High | NPC dialogue, lore, descriptions, hints, chat moderation |
| **Firm** — structured but tolerant of variation | Medium | Quest step suggestions, build recommendations, bug triage |
| **Hard** — exact numbers, state changes, rules | Low | Damage calculations, pricing, pathfinding, movement, inventory |

**If the output directly mutates application state → don't use AI.**
**If the output is displayed as text and a human interprets it → AI is fine.**

This applies beyond games. API responses, form validation, financial calculations, access control — anything where being wrong breaks something is a bad AI candidate. Anything where being wrong is harmless or even charming is a good one.

---

## The 5 Qualifying Questions

For each feature you're considering AI for, answer these:

### 1. What happens when it's wrong?

- If wrong = funny/charming/harmless → ✅ good candidate
- If wrong = broken functionality → ❌ bad candidate
- If wrong = security/financial/safety risk → ❌ dangerous

*NPC says something weird? Funny. AI calculates wrong price? Exploit.*

### 2. What happens when it's slow?

- If 2-second delay is acceptable → ✅
- If delay breaks the user experience or system loop → ❌

*Chat response can wait 2 seconds. Combat damage can't wait 2 seconds.*

### 3. What happens when it's down?

- If a fallback exists and the feature degrades gracefully → ✅
- If the feature stops working entirely → ❌

*NPC falls back to canned dialogue? Fine. Payment processing stops? Not fine.*

### 4. Does it need to be deterministic?

- Same input can give different outputs → ✅
- Same input MUST give the same output every time → ❌

*Dialogue should feel fresh each time. Tax calculation must not.*

### 5. Does it touch system state?

- Read-only (generates text, suggestions, summaries) → ✅
- Write (modifies data, triggers actions, changes records) → ❌ unless heavily sandboxed

*AI writes a description to display? Fine. AI modifies a database record? Dangerous.*

---

## Score It

| Question | ✅ = 1 point | ❌ = 0 points |
|----------|-------------|--------------|
| Wrong is harmless? | | |
| Slow is acceptable? | | |
| Fallback exists? | | |
| Non-deterministic is OK? | | |
| Read-only output? | | |

- **5/5** → Ship it. AI is the right tool.
- **4/5** → Probably fine. Mitigate the one weak point.
- **3/5** → Risky. Needs careful sandboxing and monitoring.
- **2/5 or below** → Don't. Use deterministic code.

---

## Integration Pattern

When AI qualifies, use this architecture:

```
User action → Application logic (deterministic) → AI layer (soft output) → Display
                     ↓                                    ↓
              State changes happen HERE           Text/content generated HERE
              (code, formulas, rules)             (flavor, dialogue, suggestions)
```

The application is the source of truth. AI is a presentation/augmentation layer. AI never modifies state directly — it generates content that the application displays or that a human reviews.

### Fallback Chain

Every AI-powered feature must degrade gracefully:

```
AI response → cached response → templated response → generic response
```

The application must work at every level of this chain. If you can't define what happens when the AI is completely gone, you're too dependent on it.

---

## Cost Estimation

Before committing to AI in a feature, estimate:

```
Requests per hour = active_users × actions_per_minute × 60 × ai_trigger_rate
Tokens per request = prompt_size + response_size
Cost per hour = requests × tokens × price_per_token
```

**The Writer Test:** If cost per hour > what you'd pay a human to pre-write the content, pre-write it instead. AI should be cheaper than the alternative, not more expensive.

**The Cache Test:** If 80% of requests would get the same response, cache it. Don't pay for AI to regenerate what you already have.

**The Batch Test:** If the content doesn't need to be real-time, generate it offline in bulk. A thousand item descriptions generated overnight costs pennies. A thousand generated live costs dollars.

---

## Examples

### Game Development

| Feature | Score | Decision | Why |
|---------|-------|----------|-----|
| NPC dialogue | 5/5 | ✅ AI | Wrong is charming, slow is thinking, fallback is canned text |
| Combat damage | 0/5 | ❌ Code | Must be exact, instant, deterministic, mutates HP |
| Quest writing | 4/5 | ✅ AI + review | AI generates, human reviews before publishing |
| Examine text | 5/5 | ✅ AI or cache | Pure flavor, no state impact |
| Drop tables | 0/5 | ❌ Code | Weighted random, must be deterministic |
| Player help | 5/5 | ✅ AI | Natural language Q&A, harmless if wrong |
| Economy pricing | 1/5 | ❌ Code | Must be consistent, exploitable if wrong |
| Pathfinding | 0/5 | ❌ Code | Must be instant, exact, deterministic |

### SaaS / Web Apps

| Feature | Score | Decision | Why |
|---------|-------|----------|-----|
| Customer support chat | 5/5 | ✅ AI | Degrades to human handoff |
| Invoice calculation | 0/5 | ❌ Code | Must be exact, auditable |
| Email drafting | 5/5 | ✅ AI | Human reviews before sending |
| Access control | 0/5 | ❌ Code | Security-critical, deterministic |
| Search ranking | 3/5 | ⚠️ Hybrid | AI augments, code enforces |
| Content moderation | 4/5 | ✅ AI + human review | AI flags, human decides |
| Data migration | 0/5 | ❌ Code | Must be exact, reversible |
| Onboarding copy | 5/5 | ✅ AI or cache | Pure text, pre-generatable |

### Hardware / IoT

| Feature | Score | Decision | Why |
|---------|-------|----------|-----|
| Voice commands | 4/5 | ✅ AI | Degrades to "I didn't understand" |
| Motor control | 0/5 | ❌ Code | Physical safety, real-time |
| Anomaly detection | 3/5 | ⚠️ Hybrid | AI detects, code responds |
| User manual generation | 5/5 | ✅ AI | Pre-generated, reviewed |

---

## Anti-Patterns

### "AI for everything"
Using AI for features that score 0-2. Results in unreliable systems, high costs, and frustrated users.

### "AI as the database"
Asking AI to remember state between requests. AI is stateless — use a database for state, AI for presentation.

### "AI as the validator"
Using AI to check if data is valid. Validation rules are deterministic — write them as code. AI will hallucinate edge cases.

### "AI without fallback"
No plan for when the AI is slow, wrong, or down. Every AI feature needs a degradation path.

### "AI for internal logic"
Using AI to make decisions that should be rules. "Should this user get a discount?" is a business rule, not an AI question.

---

## The One-Sentence Version

**Use AI to generate text that humans read. Use code for everything else.**

---

## Origin

Created as part of the [Game2Tools+](https://github.com/1-Future/game2tools-plus) methodology for the [SolveWorld](https://github.com/SolveWorld) project. Applies to any software, not just games.
