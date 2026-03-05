# alex-base-portfolio

**Protocol-native building on Base.** On-chain payments, agent-token tooling, and heuristic risk scanners—built for **Agentic GDP** and the Base ecosystem. No vaporware; just shipped code.

---

## 1. Virtu — Day 1 Tool for Virtuals Communities

A **Day 1** Telegram buy-bot for [Virtuals Protocol](https://virtuals.io/) agent tokens on Base. Communities could track new agent launches and get instant buy/sell notifications with configurable min-buy filters. The bot listened to the Virtuals bonding contract and Kyber/Uniswap pools, matched swaps to agent metadata from the Virtuals API, and pushed formatted alerts to group threads. The bot was added to hundreds of Telegram communities of Agents launched on Virtuals.

**Community:** [t.me/+PWPIZzWPVsc5OTM0](https://t.me/+PWPIZzWPVsc5OTM0) (1,400+ members).

**Core logic: tracking agent token launches.** The bot maintained a live list of agents (pre-token + graduated) from the Virtuals API and matched on-chain events to that list. New launches were detected by decoding the contract’s `Launch` calldata and the `Graduated` event; buys were matched by pool address (post-LP) or by `dstToken` on Kyber swaps.

```python
# Match Uniswap swap to a known agent by post-LP address
matching_creator = next(
    (token for token in creator_list
     if token.get('post_lp_address') and isinstance(token['post_lp_address'], str)
     and pool_address and token['post_lp_address'].lower() == pool_address.lower()),
    None
)

# Graduate event = new agent token live on main bonding curve
async def process_graduate_event(log):
    event = virtuals_bonding_contract.events.Graduated().process_log(log)
    pre_token = event['args']['token'].lower()
    agent_token = event['args']['agentToken'].lower()
    # ... fetch metadata, notify Telegram
```

- **Data source:** Virtuals API (`/api/virtuals`), paginated and deduped by `tokenAddress`.
- **Chain:** Base mainnet; Primary RPC + fallback; Web3 event logs (Graduated, Swap, Swapped).
- **Output:** Telegram messages with explorer/trade links, USD value, market cap, and per-chat `min_buy` filters.

---

## 2. Rug Patrol — Heuristic Memecoin Rug Scanner (Ape.store)

A **protocol-native**, heuristic-based rug scanner for memecoins on [Ape.store](https://ape.store) (Base). New tokens were checked against a blacklist, on-chain history, and socials before results were pushed to Telegram. The goal: flag known rugpullers, “funds from blacklisted address,” and high-risk social patterns so groups could ape (or skip) with better signal.

**Community:** [t.me/+zmbNFVcM60w0NDRk](https://t.me/+zmbNFVcM60w0NDRk) (Scaled to 600+ users).

**How the heuristic worked.** Each token was scored using: (1) creator blacklist (times rugged, tokens created), (2) funding trail (CEX vs EOA, blacklisted senders), (3) referrer blacklist from Ape.store user data, (4) pre-mint % and ELO-style rating where available. Results were normalized to a small set of verdicts: ❌ blacklisted, ❌ funds from blacklisted, ⚠️ link to blacklist / referrer risk, ❔ DYOR.

```python
# Heuristic: funding trail + blacklist lookup
for transaction in transactions:
    if transaction.get('from').lower() in cexes_dict.keys():
        received_from_cexes.add(cexes_dict[transaction.get("from").lower()])

    if transaction.get('from').lower() != creator and transaction.get('from').lower() in [
        b for b, _, _, _ in blacklist_rug
    ]:
        title = "❌ Funds from blacklisted address."
        message = format_notification(title, token, timesRugged, tokensCreated,
                                      received_from_cexes_str=", ".join(received_from_cexes))
        send_notification_sync(message, CONFIG['message_thread_id'])
        add_to_blacklist_new(creator, timesRugged, tokensCreated, tokensCreatedCAs)
        add_to_track(token)
        add_to_crawl(creator)
        return True
```

- **Scale:** Scaled to **600+ users** across Telegram groups; multi-process setup (bot, db_tracking, db_crawling, db_users, tg_bot).
- **Stack:** Python, Web3, BaseScan API, Ape.store API, PostgreSQL, Telegram Bot API.

---

## 3. CorridoGPT — Base Mini-App: AI Corridos (Suno + USDC on Base)

A **protocol-native** Base mini-app that generates AI Corridos: users pick a topic and style, get a preview (lyrics + short audio), then pay with **USDC on Base** (Base Pay) or other methods to unlock the full song + video. The pipeline embodies **Agentic GDP**—conversation → lyrics (LLM) → **Suno API** (audio + cover) → video generation; payment verification gates the full asset and enqueues the job.

**Suno integration.** A dedicated client talks to the Suno API (auth, retries, logging). The worker runs the pipeline: lyrics → `submitSunoGeneration` → poll for audio + timestamped lyrics → cover image → video. Preview generations only do lyrics + Suno; paid flow adds Base Pay verification then enqueues the same pipeline.

```typescript
// Suno API client — auth, retries, structured responses
export async function sunoApiRequest<T = any>(options: SunoApiRequestOptions): Promise<SunoApiResponse<T>> {
  const apiBase = process.env.SUNO_API_BASE || 'https://api.sunoapi.org'
  const fullUrl = `${apiBase}${options.endpoint}`
  return retryWithBackoff(async () => {
    const response = await fetch(fullUrl, {
      method: options.method ?? 'GET',
      headers: {
        'Authorization': `Bearer ${getSunoApiKey()}`,
        ...(options.body && { 'Content-Type': 'application/json' }),
      },
      body: options.body ? JSON.stringify(options.body) : undefined,
    })
    // ... status handling, logging, return data
  }, options.maxRetries ?? 5, options.initialDelay ?? 2000)
}
```

**USDC on Base (Base Pay).** Payments are initiated with `@base-org/account` (`pay` / `getPaymentStatus`). The verify endpoint checks status, creates the order, links the generation, and enqueues the corrido job so the worker runs only after payment is confirmed.

```typescript
// Verify Base Pay and enqueue generation
const paymentStatus = await checkBasePayStatus(paymentId)
if (paymentStatus.status !== 'completed') {
  return NextResponse.json({ verified: false, status: paymentStatus.status })
}
// Create order, set generation.orderId, then:
await enqueueCorridoJob(
  { generationId, request: state.request, payerEmail, paymentId: `basepay-${paymentId}`, orderId, ... },
  jobId
)
```

- **Stack:** Next.js, Suno API, Base Pay (USDC on Base), Prisma, BullMQ, Telegram notifications.
- **Themes:** **Protocol-native building** (Base as the settlement layer for paid AI media) and **on-chain payments** (USDC, not just card rails).

---

## 4. Shitcode — Autonomous App Factory

**Shitcode** was an early experiment in **Agentic GDP** and **one-shot software**: a protocol-native “Whitepaper-to-App” engine that turned a single text prompt (or idea) into a deployed Base app *and* a token on a bonding curve—one flow, no handoffs. Each generated app got its own ERC-20 on Base, a GitHub repo seeded with a whitepaper and a **genesis prompt** (a spec intended to be consumed by an AI codegen CLI), and an automated pipeline that used the OpenAI Codex CLI to generate the frontend from that spec. The project remained unfinished but provided the technical groundwork for building **Halcones** as a modular perception layer—agentic, spec-in/code-out, with on-chain identity (the token) and off-chain artifact (the repo) created in one shot.

### Architecture: Prompt → Token → Repo → Generated App

The pipeline automated the full transition from text to live app:

1. **Idea → token metadata** — An LLM generated a short “idea” paragraph; a second call produced structured fields: `name`, `symbol`, `appName`, `whitepaper` (300–800 chars), and **genesisPrompt** (300–600 chars), described in the prompt as *“a clear, concise prompt that can be fed directly to an AI code generation CLI to generate the web application.”*
2. **Logo** — DALL·E generated a logo from the idea; it was uploaded to IPFS and stored on the token record.
3. **On-chain** — A backend wallet called the launchpad’s `createAndBuy(name, symbol, github, signature)` with an initial buy amount; the contract deployed a new `LaunchToken`, minted supply into the launchpad, and executed the first buy against the bonding curve.
4. **Deploy API** — After the tx confirmed, the app called its own `/api/deploy` with token + tx hash. `DeploymentService` validated the tx and Create event, created a GitHub repo (from a Next.js template), and wrote `Whitepaper.md`, `GenesisPrompt.md`, and a token-aware `README.md` into the repo.
5. **Codegen** — Deploy then triggered `/api/deploy/trigger-codegen` with `repo`, `whitepaper`, `genesisPrompt`, and `projectType`. A worker enqueued a job, cloned the repo, built a single prompt (or multi-phase prompts) from the whitepaper + genesis prompt, ran the **OpenAI Codex CLI** in a temp dir, validated (lint/build), applied fix-only retries on failure, and committed the generated files back to GitHub. Optional phases: core → features → polish, plus a beautification step and optional 21st.dev component wiring.

So: **one shot** from natural-language idea to token on Base + repo with AI-generated app code, with no human in the loop after the trigger.

### Bonding curve: constant-product and fees

The launchpad used a **constant-product** bonding curve with virtual initial liquidity. Each token had its own reserve state; buys and sells updated reserves and applied a 1% fee to the treasury.

```solidity
// Constants
uint256 public constant TOTAL_SUPPLY = 1_000_000_000 ether;
uint256 public constant INITIAL_ETH_LIQUIDITY = 0.9 ether;
uint256 public constant FEE_PERCENT = 100;  // 1%
uint256 public constant PRECISION = 10000;

// getTokenAmount: (x + dx)(y - dy) = k  =>  dy = (y * dx) / (x + dx)
function getTokenAmount(uint256 ethAmount, address token) public view returns (uint256) {
    uint256 netEthAmount = (ethAmount * (PRECISION - FEE_PERCENT)) / PRECISION;
    uint256 x = ethReserves[token] + INITIAL_ETH_LIQUIDITY;
    uint256 y = tokenReserves[token];
    return (y * netEthAmount) / (x + netEthAmount);
}

// getEthAmount: (x - dx)(y + dy) = k  =>  dx = (x * dy) / (y - dy), then add fee
function getEthAmount(uint256 tokenAmount, address token) public view returns (uint256) {
    uint256 x = ethReserves[token] + INITIAL_ETH_LIQUIDITY;
    uint256 y = tokenReserves[token];
    uint256 ethBeforeFee = (x * tokenAmount) / (y - tokenAmount);
    uint256 fee = (ethBeforeFee * FEE_PERCENT) / PRECISION;
    return ethBeforeFee + fee;
}
```

`createAndBuy` deployed the token, minted supply into the contract, ran the first buy through this math, and sent the creator their tokens and the fee to the treasury.

### Vibe: one-shot spec → app and agentic deployment

The most innovative parts were:

- **Whitepaper + genesis prompt as the single source of truth** — The LLM produced both a narrative (whitepaper) and an actionable “genesis prompt” aimed at an AI codegen CLI. The Codex worker concatenated them into one prompt (plus project structure and stack constraints: Next.js, RainbowKit, Base token address from README, etc.) and generated the app in one or multiple phases. So “whitepaper-to-app” was literal: spec in, code out, with no manual scaffolding.
- **Fully agentic deployment** — From a single admin POST to `generate-token`: idea → token fields → logo → IPFS → `createAndBuy` → extract token address from Create event → call deploy API → repo creation + initial files → trigger codegen → worker clone → Codex run (and optional core/features/polish/beautification) → validate → fix-only retries → commit to GitHub. No human steps between “run the script” and “token live + repo with generated app.”
- **Modular, pipeline-oriented design** — Deploy, codegen trigger, and worker were separate; the worker was built to be testable and retry-friendly (fix-only mode, multi-phase, accumulated files). That separation and the “spec in, artifact out” pattern are the same mindset needed for a **modular perception layer** (e.g. Halcones): ingest a high-level spec or observation, produce structured outputs (token, repo, or later: perception modules), and chain steps without handholding.

Shitcode stayed unfinished (e.g. codegen worker env/Codex CLI availability, template coverage), but the architecture—**one-shot software** from prompt to token + app, and **agentic GDP** via a single automated pipeline—is the technical groundwork for building Halcones as a modular perception layer on Base.

### Technical Post-Mortem

**The One-Shot Philosophy: Genesis Prompt as State Seed**

The entire generated application was driven by a single artifact: the **Genesis Prompt**. In the codegen pipeline, every prompt—whether single-phase or multi-phase—was assembled from the same inputs. The worker’s `buildCodexPrompt` and `buildFullPrompt` (in `lib/codegen/ai/promptBuilder.ts`) treat the genesis prompt as the canonical spec: if the job doesn’t carry it, they fall back to reading `GenesisPrompt.md` from the cloned repo. There is no other source of “what to build.” The full prompt is literally:

- Project structure (fixed template)
- `## Whitepaper:\n${job.whitepaper}` (narrative context)
- `## Genesis Prompt (Detailed Requirements):\n${job.genesisPrompt}` (actionable spec)
- Stack and constraints (Next.js, RainbowKit, “do not ask for user input,” etc.)

In multi-phase mode, each phase (core → features → polish) re-injects the same `job.genesisPrompt` as `## Project Requirements:` and `job.whitepaper` as `## Whitepaper Context:`. So the Genesis Prompt acted as the **state seed**: one immutable text blob that fully determined the application. All generated code—routes, components, token integration—was a deterministic (modulo model behavior) expansion of that seed plus the template. No additional product state lived elsewhere; the “application” was the closure of the seed under the Codex CLI.

The Codex CLI was invoked with that single assembled string. The worker spawns `codex` with `-q`, the full prompt, `--json`, and `--approval-mode full-auto`, so the entire spec is passed in one shot; Codex then edits the repo in place. That’s the one-shot philosophy in implementation: one prompt in, one codebase out.

```typescript
// Codex CLI: one prompt, full-auto, no human in the loop
const codexArgs = ['-q', prompt, '--json', '--approval-mode', 'full-auto'];
const child = spawn('codex', codexArgs, { cwd: tmpDir, env: codexEnv });
```

**Token-to-App Binding: Bonding Curve as Economic Lifeblood**

The generated app was not a generic frontend; it was **bound** to a specific token created in the same flow. The binding was both economic and technical.

- **Economic:** The bonding curve (launchpad) was the only source of initial liquidity. `createAndBuy` deposited ETH, received tokens, and paid a 1% fee to the treasury. That ETH stayed in the contract as reserve for the curve; the token had no other liquidity at birth. So the curve provided the **economic lifeblood**: every buy/sell through the curve moved price and reserves; the token’s “existence” as a tradeable asset was the curve. The generated software was the UI and logic for an app *about* that token—staking, rewards, governance, etc.—so the app’s purpose was to consume and display the same asset the curve had brought to life.

- **Technical:** The deploy step wrote the token address into the repo’s `README.md` (in the “Token Info” section). The prompt builder then instructed Codex: *“The deployed ERC20 token contract address for this project can always be found in README.md … Always use `Token.json` as the ABI for the ERC20 token contract.”* So the generated code was forced to read the token address from the repo and use a fixed ABI path. No second deployment, no config drift: **one token per repo**, created by the same `createAndBuy` that preceded the deploy. The bonding curve didn’t just fund the token; it produced the only token address the app was allowed to use. Token and app shared one lifecycle.

**The Pivot to Halcones: From Software Deployment to Physical Perception**

Shitcode was about **automating software deployment**: one seed (the genesis prompt) → one pipeline (idea → token → repo → Codex) → one artifact (a running app bound to that token). The lesson was that a single, well-defined input could drive an entire chain of automated steps and produce a coherent, deployable output without human intervention.

**Halcones** inverts the output while keeping the same pipeline mentality. In Shitcode, the “generator” was Codex: it took a textual spec and produced **code**. In Halcones, the generator is a **Physical Codex**: it takes **perceptual input**—signals from human and hardware sensors (cameras, lidar, proprioception, operator intent, etc.)—and produces **perceptual proofs**. Not “an app that displays a token,” but “a proof that the world was in such-and-such state at such-and-such time,” or “a proof that this action was safe given this observation.” The pipeline is the same shape: one kind of input (sensors + context), one orchestrated process (perception → fusion → verification), one kind of output (proofs instead of code). Automating software deployment taught me to think in **seeds and closures**—one state seed, one deterministic expansion—and to keep the pipeline modular and retry-friendly. Halcones applies that to the physical world: the “state seed” is the stream of sensor data and human input; the “artifact” is not a codebase but a **perceptual proof** that can be stored, attested, or used downstream (e.g. for safety, compliance, or coordination). So Shitcode’s one-shot, agentic pipeline is the same blueprint—only the domain changed from generating code to generating proofs from physical perception.

---

## Summary

Together, these projects reflect a progression from protocol-native tooling (Virtu, Rug Patrol) to on-chain payments and Agentic GDP (CorridoGPT, Shitcode)—all built on Base.

| Project | Focus | Chain / Stack | Status |
|---------|-------|---------------|--------|
| [Virtu](#1-virtu-day-1-tool-for-virtuals-communities) | Agent token launch & buy alerts | Base, Web3, Virtuals API, Telegram | Historical (1,400+ members) |
| [Rug Patrol](#2-rug-patrol-heuristic-memecoin-rug-scanner-apestore) | Heuristic rug scanner | Base, Ape.store, PostgreSQL, Telegram | Historical (600+ members) |
| [CorridoGPT](#3-corridogpt-base-mini-app-ai-corridos-suno-usdc-on-base) | AI corridos, Suno + USDC | Base, Base Pay, Next.js, Suno API | Live (Base Mini-App) |
| [Shitcode](#4-shitcode-autonomous-app-factory) | Whitepaper-to-app / Bonding curve | Base, Solidity, Codex, GitHub | Perception Foundation (WIP) |

*Built for [Base Batches 2026 — Robotics Track](https://base.org). All work is protocol-native to the Base Ecosystem.*
