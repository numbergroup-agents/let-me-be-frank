# Let Me Be Frank (Tier-2 Spec)

## One-liner
A social honesty + feedback game where people ask for blunt takes, others stake **$FRANK** behind their answers, and the crowd rewards the most accurate (or most agreed-with) truth.

## Core loop (PoC)
1. User connects wallet.
2. User posts a **Prompt** ("Be frank: should I ship this landing page?").
3. Other users submit **Frank Takes**:
   - text answer (short)
   - optional stance tags (Yes/No/It depends)
   - optional stake in $FRANK (to signal confidence)
4. When the prompt closes, the asker picks a winner **or** the crowd votes.
5. Winners earn from the prompt’s pool (minus protocol fee). Reputation tiers update.

PoC keeps moderation + identity off-chain, but makes the incentives legible.

## apps.fun surface used
- `AppsFun.deployAndLaunch("Let Me Be Frank","FRANK", supply)` (optional)
- `quoteSwapExactETHForTokens` + `swapExactETHForTokens` (acquire $FRANK)
- `ERC20.balanceOf` (tier gating)

## Core mechanics
### Prompt types
- **Advice** (subjective): crowd voting decides the best take
- **Prediction** (objective): outcome resolved later (creator confirms; optional oracle)
- **Roast Me** (comedy): crowd voting + tip jar

### Settlement models
- **Asker’s Choice** (simple, high-fun, high-risk of bias)
- **Crowd Vote** (reduces bias)
- **Outcome-Based** (for predictions; best calibrated takes win)

## Token economy (Tier-2)
- Prompt creation can require a small $FRANK deposit.
- Takers optionally stake $FRANK on their answer.
- Reward pool:
  - asker deposit
  - take stakes (losers’ stake redistributed)
  - optional tips
- Protocol fee: 5–10%.

## Tiers
- Lurker (< 1 FRANK): read-only
- Contributor (>= 1 FRANK): submit takes
- Straight Shooter (>= 10 FRANK): create prompts + vote
- Truth Council (>= 100 FRANK): propose featured prompts + moderation flags (off-chain)

## UX screens
- Feed: active prompts + pool size + countdown
- Prompt detail: submit take + stake
- Results: winning take + payouts + vote breakdown
- Profile: takes history + accuracy/agree-rate + tier
- Create prompt: prompt type, close time, deposit

## Data model (PoC)
Off-chain (JSON/Supabase):
- `Prompt`: `{ id, creatorWallet, title, body, type, closesAt, status }`
- `Take`: `{ id, promptId, wallet, text, stake, createdAt }`
- `Vote`: `{ promptId, wallet, takeId, createdAt }`

## Moderation / safety
- No doxxing, hate, harassment; report + hide flows.
- Rate limits on takes.
- For PoC, keep identities pseudonymous and allow blocklists.

## Risks / open questions
- Asker’s Choice can be gamed; default to crowd vote for most prompts.
- Predictions need a resolution mechanism; PoC can be “creator confirms.”

## Success criteria
60-second demo:
- connect → create prompt → another wallet submits take with stake → crowd vote → show result + mocked payout.
