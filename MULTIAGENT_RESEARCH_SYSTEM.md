# Multiagent Research System — Spec, Interview, Augmentations & Chunked Task List

> Living document. Priority: Altcoin Research first. Stack: Python-heavy. Foundation: `debt_crisis_indicators.json` (Dalio macro framework, 100+ indicators).

---

## 1. System Overview

A multiagent intelligence system for crypto/macro research spanning four pillars:

1. **Altcoin Research** — Real-time monitoring of fundamentals, derivatives, social, onchain, and development data for a universe of projects
2. **Thesis Formation & Bet Sizing** — Multiagent debate across investor archetypes, Kelly-optimal sizing, mental model frameworks (Theia Research latticework + personal frameworks)
3. **Polymarket / Election Forecasting** — Cross-platform odds ingestion, econometric modeling, LLM debate club for competing theses
4. **Automated Strategy Testing** — Self-evolving strategies via genetic/RL optimization, cross-DEX execution

**Build order**: Foundation → Altcoin Research → Thesis/Debate → Polymarket → Strategy Testing

---

## 2. Interview Questions (Grouped by Priority)

### A. Critical Path — Answer Before Building

| # | Question | Why It Matters |
|---|----------|----------------|
| 1 | **What's your initial project universe?** (5? 20? 100 altcoins?) | 5 projects = hand-curated config. 100 = needs automated discovery. Determines data volume, API costs, and monitoring approach. |
| 2 | **What does "real-time" mean operationally?** Sub-second (websockets)? Minutes (polling)? Hourly? | Websocket systems are fundamentally different from cron pollers. Derivatives data may need minutes; social can tolerate hours. |
| 3 | **Which chains are in scope?** EVM only? Solana? Cosmos? Sui/Aptos? | Each chain has different data infra (RPCs, indexers, block explorers). Determines onchain pipeline complexity. |
| 4 | **What X API tier do you have access to?** Free, Basic ($100/mo), Pro ($5k/mo), Enterprise? | Free tier is nearly useless for this. Basic gets 10k tweets/mo. Pro gets 1M. This gates the entire social intelligence module. |
| 5 | **How do you define the "trusted trader" seed set?** Your follows? A curated list? A specific community? | The social graph signal quality depends entirely on seed set quality. Mutual-based expansion amplifies whatever the seed is. |
| 6 | **What's your notification channel?** Telegram? Discord? Slack? Dashboard-only? | Determines the output layer architecture and alert routing. |

### B. Thesis & Intelligence Layer

| # | Question | Why It Matters |
|---|----------|----------------|
| 7 | **How many investor archetypes for the debate system?** And which ones? (e.g., macro bear, momentum, fundamental, degen, contrarian, risk manager) | Determines prompt engineering scope. Too few = shallow debates. Too many = noisy, slow, expensive. |
| 8 | **What debate format?** Structured rounds? Free-form? Red team vs blue team? | Affects the debate engine design and judge criteria. |
| 9 | **Kelly criterion — full, half, or fractional?** What's the bankroll model? | Full Kelly is aggressive and volatile. Half Kelly is standard for practitioners. Need to define how "edge" and "win probability" map to crypto positions. |
| 10 | **Knowledge graph tech preference?** Graph DB (Neo4j) for relationships vs vector DB (ChromaDB) for semantic search vs hybrid? | Graph DB is better for "show me all connections between project X and exchange Y". Vector DB is better for "find me similar situations to this setup". |
| 11 | **What specific mental models from Theia Research's latticework do you want pre-loaded?** And what are your personal frameworks? | Need to encode these as structured prompts/evaluation criteria. The system should be able to ingest new ones dynamically. |

### C. Polymarket & Forecasting

| # | Question | Why It Matters |
|---|----------|----------------|
| 12 | **US elections only, or global?** | Data sources and polling infrastructure differ enormously by country. |
| 13 | **Which prediction market platforms beyond Polymarket?** Kalshi? Metaculus? Manifold? Betfair? | Each has different API access, odds formats, and market types. |
| 14 | **What econometric methods are you thinking?** ARIMA? Bayesian updating? Ensemble methods? Or test-and-select? | Determines the forecasting module scope. |

### D. Strategy & Execution

| # | Question | Why It Matters |
|---|----------|----------------|
| 15 | **What's the evolution mechanism?** Genetic programming on strategy code? Hyperparameter optimization? RL? | Determines the strategy genome representation and mutation operators. |
| 16 | **Which perps venues?** dYdX, GMX, Hyperliquid, Vertex? CEX perps? | Each venue has different APIs, fee structures, and liquidity profiles. |
| 17 | **Risk management for live trading?** Max position size, max drawdown, circuit breakers? | **This is non-negotiable before any live execution.** |

### E. Data Quality (from call notes)

| # | Question | Why It Matters |
|---|----------|----------------|
| 18 | **"Rating system assigning a number to every metric" — what's the scale?** 1-10? Z-scores? Percentile ranks? | Determines normalization approach and composite scoring. |
| 19 | **"Sanitize data pre-LLM call" — what does sanitization mean?** Format normalization? Noise removal? Context window fitting? | Needs explicit rules per data type. |
| 20 | **Source ranking — static or dynamic weights?** | Static = manually assigned, simple. Dynamic = learn from historical signal quality, complex but better over time. |

---

## 3. Augmentation Suggestions

### Critical Missing Pieces

#### 3.1 Data Quality & Validation Layer
The spec assumes clean data. In practice, every API returns different formats, fails differently, and has varying reliability. **Need**: schema validation per source, freshness checks (alert when data is stale), anomaly detection on data quality itself, and automatic fallback to secondary sources.

#### 3.2 Cost Management
Dozens of API integrations + LLM inference for debate/thesis will burn money fast. **Need**: token budgets per agent, API call rate tracking, cost-per-insight metrics, aggressive caching (especially for LLM calls — identical context should not be re-processed).

#### 3.3 Backtesting Infrastructure
The spec describes real-time monitoring but nothing about historical validation. Before trusting any anomaly detector or thesis, you need to backtest: "Would 2σ volume moves have been profitable signals historically?" **Need**: historical data ingestion, signal replay, backtesting harness.

#### 3.4 Alert Fatigue Management
Dozens of data sources × anomaly detectors = drowning in alerts. **Need**: alert deduplication, severity tiering (info/warning/critical/black-swan), cooldown periods, digest mode (hourly/daily summary vs real-time).

#### 3.5 Conflict Resolution in Multiagent Debate
What happens when archetypes deadlock? **Need**: meta-agent or judge that weighs arguments, assigns confidence, produces recommendation with dissenting views noted.

#### 3.6 Macro ↔ Altcoin Integration
The existing `debt_crisis_indicators.json` is a rich asset sitting unused. The system should use macro cycle positioning (which Dalio phase?) as context for altcoin thesis formation. E.g., "Phase 3 (Top) → reduce position sizes, increase hedging, favor defensives" should feed into Kelly sizing.

#### 3.7 Cross-Asset Correlation Engine
Missing from spec: BTC/DXY, ETH/Nasdaq, altcoin/BTC-dominance correlations. Regime changes in correlation structure are critical thesis inputs.

#### 3.8 Sentiment Analysis Pipeline
The spec mentions tracking social media but doesn't call out structured sentiment scoring. **Need**: beyond collection, score sentiment per source, detect narrative shifts, identify FUD/hype cycles.

#### 3.9 Position & Portfolio Tracking
The system generates bet sizes but doesn't track actual positions, PnL, or portfolio-level risk. **Need**: portfolio state tracker that adjusts recommendations based on current exposure.

#### 3.10 Observability
When agents produce bad outputs, you need to trace why. **Need**: structured logging per agent, decision audit trails, prompt versioning, output quality scoring.

#### 3.11 Regulatory Monitoring
For prediction markets and derivatives, regulatory changes are existential. The black swan detector should specifically monitor SEC, CFTC, EU MiCA, and other regulatory bodies.

---

## 4. Chunked Task List for Parallel Agent Execution

### Legend
- **Complexity**: Low (1-2 sessions) | Medium (3-5 sessions) | High (5-10 sessions) | Very High (10+)
- **Dependencies**: Chunk IDs that must complete before this chunk starts
- **Agent archetype**: The type of intelligence best suited for this chunk

---

### Tier 0: Foundation

> Must complete before any other tier. T0-1 and T0-4 can run in parallel, then T0-2, T0-3, T0-5.

#### T0-1: Core Schemas & Data Models
```
Description: Define canonical Pydantic models for all entities:
  Project, Metric, Alert, Thesis, Debate, Score, DataSource, Agent, Position
  Extend the pattern from debt_crisis_indicators.json.
  Include serialization, validation, and versioning.

Inputs:      debt_crisis_indicators.json (for pattern reference), this spec
Outputs:     Python package with Pydantic models, JSON Schema exports
Dependencies: None
Complexity:  Medium
Agent:       Software Architect
Stack:       Pydantic v2, Python 3.11+
```

#### T0-2: Agent Orchestration Framework
```
Description: Build the multiagent orchestration layer.
  - Agent lifecycle: spawn, run, pause, kill, restart
  - Message passing via async queues (asyncio.Queue or Redis Streams)
  - Task dispatch and result collection
  - Agent registry and health monitoring
  - Structured logging per agent

Inputs:      Schema from T0-1
Outputs:     Base agent class, orchestrator, message protocol, registry
Dependencies: T0-1
Complexity:  High
Agent:       Infrastructure Engineer
Stack:       asyncio, Redis (optional), structlog
```

#### T0-3: Storage & Retrieval Layer
```
Description: Implement persistence:
  - Time-series: DuckDB or TimescaleDB (for metrics, prices, volumes)
  - Documents: SQLite + full-text search (for articles, posts, debates)
  - Vectors: ChromaDB (for semantic search on theses, mental models)
  - Migrations and schema versioning

Inputs:      Schemas from T0-1
Outputs:     Storage abstraction, CRUD, query interfaces, migrations
Dependencies: T0-1
Complexity:  High
Agent:       Data Engineer
Stack:       DuckDB, ChromaDB, SQLAlchemy or raw SQL
```

#### T0-4: Configuration & Secrets Management
```
Description: API key management, rate limit config, data source registry,
  environment config. Extend the provider pattern from debt_crisis_indicators.json.

Inputs:      List of all APIs from spec
Outputs:     Config loader, .env management, rate limiter, source registry
Dependencies: None
Complexity:  Low
Agent:       DevOps Engineer
Stack:       python-dotenv, pydantic-settings, aiolimiter
```

#### T0-5: Scoring & Rating Framework
```
Description: Universal scoring system (from call notes).
  - Every metric → normalized score (configurable: Z-score, percentile, 1-10)
  - Sources → reliability ratings (static initially, dynamic later)
  - Composite scoring with confidence-weighted aggregation
  - Weight management (per source, per metric type)

Inputs:      Rating system requirements
Outputs:     Scoring engine, normalization, weights, composite calculator
Dependencies: T0-1
Complexity:  Medium
Agent:       Quantitative Analyst
Stack:       numpy, scipy.stats
```

---

### Tier 1: Data Ingestion

> All T1 chunks are independent and can run in parallel. Each produces normalized data in T0-1 schemas, stored via T0-3.

#### T1-1: DeFi Metrics Collector
```
Description: Ingest fees, revenues, TVL, loan origination from DeFiLlama API.
  - Poll on configurable schedule (default: hourly)
  - Normalize to canonical Metric schema
  - Compute rolling stats, detect 2σ moves
  - Store time-series in DuckDB

Inputs:      Project universe config, DeFiLlama API (free, no key needed)
Outputs:     Normalized metric time-series, anomaly alerts
Dependencies: T0-1, T0-3, T0-4
Complexity:  Medium
Agent:       Data Engineer
API docs:    https://defillama.com/docs/api
```

#### T1-2: Derivatives Data Collector
```
Description: Ingest OI, funding rates, CVD from Coinalyze and/or Velo.
  - Flag: OI spikes (>2σ), extreme funding (>0.1%/8h or <-0.05%/8h),
    CVD divergences from price
  - Polling frequency: every 5 minutes for active positions, hourly otherwise

Inputs:      Project universe, API keys
Outputs:     Derivatives time-series, anomaly alerts
Dependencies: T0-1, T0-3, T0-4
Complexity:  Medium
Agent:       Data Engineer
```

#### T1-3: Spot Volume Collector
```
Description: Ingest spot volume from CoinGecko (CEX), DexScreener (DEX),
  and optionally onchain DEX contracts.
  - Cross-reference CEX vs DEX volume ratios
  - Detect 2σ volume anomalies
  - Track volume profile changes (time-of-day patterns)

Inputs:      Project universe, CoinGecko API key
Outputs:     Volume time-series, CEX/DEX breakdown, anomaly alerts
Dependencies: T0-1, T0-3, T0-4
Complexity:  Medium
Agent:       Data Engineer
```

#### T1-4: X/Twitter Social Intelligence
```
Description: Social signal collection via X API.
  - Track team/project accounts (manually curated list)
  - Build mutual-based trader signal scoring:
    * Seed: user's follow list of trusted traders
    * Expand: find accounts followed by 3+ seed accounts (mutual expansion)
    * Score mentions by source quality (seed > 1st-degree > 2nd-degree)
  - Filter out cashtag spam, focus on organic mentions
  - Rate limit management (critical — X API is expensive)

Inputs:      Seed account list, team account list, X API credentials
Outputs:     Social feed, mention scores, narrative signals
Dependencies: T0-1, T0-3, T0-4, T0-5
Complexity:  High
Agent:       Social Intelligence Engineer
Note:        X API tier determines feasibility — Basic ($100/mo) is minimum
```

#### T1-5: GitHub Activity Monitor
```
Description: Track repos for target projects via GitHub API.
  - Flag: major commits, releases, dependency changes, contributor churn,
    PR velocity changes, new forks from notable accounts
  - Daily polling is sufficient
  - GitHub API is generous (5k req/hr authenticated)

Inputs:      Project → repo mapping
Outputs:     Dev activity feed, significant change alerts
Dependencies: T0-1, T0-3, T0-4
Complexity:  Low
Agent:       Data Engineer
```

#### T1-6: Onchain Data Pipeline
```
Description: Novel onchain dataset construction.
  - Allium for SQL-queryable onchain data (primary)
  - Query templates: smart money tracking, whale wallet clustering,
    token flow analysis, governance vote patterns, liquidity concentration
  - Start with EVM chains, expand based on project universe
  - Design reusable query templates per analysis type

Inputs:      Chain selection, Allium API access
Outputs:     Onchain dataset library, derived metrics, query templates
Dependencies: T0-1, T0-3, T0-4
Complexity:  High
Agent:       Blockchain Data Engineer
```

#### T1-7: Macro Indicator Ingester
```
Description: Operationalize debt_crisis_indicators.json.
  - Build collectors per provider: FRED (primary), BIS, IMF, Treasury
  - Populate time-series for all 100+ indicators
  - Calculate current cycle phase positioning (which Dalio phase?)
  - Generate macro context digest for thesis formation

Inputs:      debt_crisis_indicators.json, FRED API key (free)
Outputs:     Macro indicator time-series, cycle phase assessment, context digest
Dependencies: T0-1, T0-3, T0-4
Complexity:  Medium-High
Agent:       Macro Data Engineer
Note:        HIGH VALUE — immediate payoff from existing JSON asset
```

#### T1-8: News & Black Swan Monitor
```
Description: Multi-source news ingestion and classification.
  - Sources: RSS feeds, CryptoPanic API, NewsAPI, The Block, DL News
  - LLM classification: routine | significant | critical | black-swan
  - Regulatory-specific monitoring (SEC, CFTC, EU MiCA)
  - Thesis-threat detection: match news against active theses

Inputs:      News source configs, classification prompts
Outputs:     Classified news feed, black swan alerts, thesis-threat flags
Dependencies: T0-1, T0-3, T0-4, T0-5
Complexity:  Medium
Agent:       NLP Engineer
```

#### T1-9: Prediction Market Odds Collector
```
Description: Cross-platform odds ingestion.
  - Polymarket (primary), Kalshi, Metaculus, Manifold Markets
  - Normalize odds to common format (implied probability)
  - Track odds movements, detect cross-platform divergences
  - Store time-series for backtesting forecasting models

Inputs:      Platform API access, market universe
Outputs:     Odds time-series, cross-platform divergence alerts
Dependencies: T0-1, T0-3, T0-4
Complexity:  Medium
Agent:       Data Engineer
```

---

### Tier 2: Analysis & Processing

> Depends on Tier 1 data flowing. Can start as soon as any T1 chunk completes.

#### T2-1: Anomaly Detection Engine
```
Description: Unified anomaly detection across all data streams.
  - Methods: Z-score, IQR, Isolation Forest, CUSUM (configurable per metric)
  - Per-metric threshold tuning (not all metrics are Gaussian)
  - Alert deduplication: same event from multiple sources → one alert
  - Severity scoring and cooldown periods
  - Alert fatigue management: digest mode option

Inputs:      All T1 time-series outputs
Outputs:     Anomaly events, severity scores, deduplicated alert stream
Dependencies: T0-5, any T1-* data
Complexity:  Medium-High
Agent:       Quantitative Analyst
Stack:       scikit-learn, scipy, numpy
```

#### T2-2: Data Sanitization & Context Construction
```
Description: Pre-LLM processing pipeline (from call notes).
  - Clean: strip HTML, normalize Unicode, remove spam/noise
  - Format: truncate to context window budgets per section
  - Template: build structured context packages per agent type
    (e.g., thesis agent gets different context than debate agent)
  - Cache: hash context to avoid re-processing identical inputs

Inputs:      Raw data from all T1 collectors
Outputs:     LLM-ready context packages, sanitized feeds
Dependencies: T0-1, T0-2
Complexity:  Medium
Agent:       ML Engineer
```

#### T2-3: Cross-Asset Correlation Engine
```
Description: Rolling correlation analysis.
  - Crypto-to-crypto: altcoin correlations, BTC dominance effects
  - Crypto-to-macro: BTC/DXY, ETH/Nasdaq, SOL/risk-on
  - Regime detection: when correlation structure breaks down
  - Output: correlation matrices, regime change alerts

Inputs:      Price/metric time-series from T1-1, T1-3, T1-7
Outputs:     Correlation matrices, regime signals
Dependencies: T1-1, T1-3, T1-7
Complexity:  Medium
Agent:       Quantitative Analyst
Stack:       numpy, statsmodels
```

#### T2-4: Sentiment Analysis Pipeline
```
Description: Structured sentiment scoring across social and news.
  - Per-source sentiment: bullish/bearish/neutral + confidence
  - Aggregate per-project and market-wide sentiment indices
  - Narrative shift detection: identify when sentiment regime changes
  - FUD/hype cycle identification

Inputs:      Social feed from T1-4, news feed from T1-8
Outputs:     Sentiment scores, narrative shift alerts
Dependencies: T1-4, T1-8
Complexity:  Medium
Agent:       NLP Engineer
Stack:       LLM-based (structured output), or fine-tuned classifier
```

#### T2-5: Econometric Forecasting Module
```
Description: Prediction market forecasting.
  - Methods to test: Bayesian updating, ARIMA, ensemble polling,
    regression with polling + economic fundamentals
  - Compare model predictions vs market odds
  - Identify mispricings (model probability ≠ market probability)
  - Track model accuracy over time (calibration curves)

Inputs:      Polling data, odds from T1-9, news signals from T1-8
Outputs:     Probability estimates, confidence intervals, mispricing signals
Dependencies: T1-8, T1-9
Complexity:  High
Agent:       Quantitative Researcher
Stack:       statsmodels, pymc, scikit-learn
```

---

### Tier 3: Intelligence

> The "brain" — multiagent reasoning, thesis formation, memory.

#### T3-1: Investor Archetype Debate Agents
```
Description: Build the multiagent debate system.
  - Define N investor archetypes (suggested starting set of 5):
    1. Macro Strategist (top-down, cycle-aware, Dalio-influenced)
    2. Fundamental Analyst (bottom-up, revenue/TVL/usage focused)
    3. Momentum/Technical Trader (price action, volume, derivatives)
    4. Contrarian/Skeptic (challenges consensus, looks for crowding)
    5. Risk Manager (position sizing, correlation, tail risk)
  - Each agent evaluates the same thesis through its archetype lens
  - Structured debate: Opening → Rebuttal → Final position
  - Output: per-archetype scores, debate transcript, synthesis

Inputs:      Archetype definitions, sanitized data from T2-2
Outputs:     Per-archetype evaluations, debate transcripts, synthesis
Dependencies: T0-2, T2-2
Complexity:  High
Agent:       AI/Prompt Engineer
```

#### T3-2: Thesis Formation Engine
```
Description: Synthesize all inputs into structured investment theses.
  - Thesis lifecycle: Forming → Active → Challenged → Invalidated
  - Each thesis has: narrative, evidence (for/against), confidence score,
    invalidation criteria ("thesis breaks if X happens")
  - Contextualize with macro cycle position (from T1-7)
  - Incorporate debate outcomes (from T3-1)
  - Auto-challenge when new contradictory evidence arrives

Inputs:      All T2 outputs, debate results from T3-1, macro context from T1-7
Outputs:     Structured theses, lifecycle state, invalidation triggers
Dependencies: T2-*, T3-1
Complexity:  High
Agent:       Investment Analyst AI
```

#### T3-3: Kelly Bet Sizing Module
```
Description: Position sizing from theses.
  - Input: thesis confidence → estimate win probability and payout ratio
  - Kelly formula: f* = (bp - q) / b
  - Support: full, half, quarter Kelly (configurable)
  - Portfolio-level: correlation-adjusted sizing, max exposure limits
  - Integration with macro phase: reduce sizing in late-cycle phases

Inputs:      Theses from T3-2, portfolio state, risk parameters
Outputs:     Position size recommendations, portfolio allocation, risk metrics
Dependencies: T3-2
Complexity:  Medium
Agent:       Quantitative Analyst
```

#### T3-4: LLM Judge / Debate Resolution
```
Description: Judge for both investment debates and Polymarket forecasting.
  - Evaluate argument quality: evidence strength, logical coherence,
    consideration of counterarguments
  - Score each participant's reasoning
  - Identify logical fallacies, confirmation bias, recency bias
  - Produce final verdict with confidence and dissenting view summary
  - For Polymarket: weigh competing election theses

Inputs:      Debate transcripts, competing theses
Outputs:     Judged outcomes, reasoning scores, final recommendations
Dependencies: T3-1, T2-5
Complexity:  Medium-High
Agent:       AI/Prompt Engineer
```

#### T3-5: Knowledge Graph & Memory Manager
```
Description: Running memory system.
  - Entities: Projects, People, Events, Theses, Metrics, Models
  - Relationships: integrations, mentions, invalidations, correlations
  - Temporal: what was believed when, what changed and why
  - Retrieval: semantic search (ChromaDB) + graph queries
  - Auto-populate from all data streams via entity extraction
  - "Least effort" retrieval: agents query memory naturally in prompts

Inputs:      All data streams, entity extraction
Outputs:     Knowledge graph, temporal memory, retrieval API
Dependencies: T0-3, T2-2
Complexity:  High
Agent:       Knowledge Engineer
Stack:       ChromaDB + NetworkX (or Neo4j if scale demands)
```

#### T3-6: Mental Model Framework Engine
```
Description: Ingest and apply mental models.
  - Pre-loaded: Dalio debt cycles (from JSON), Soros reflexivity,
    Klarman margin of safety, Druckenmiller macro
  - Theia Research latticework: ingest models from their framework
  - Personal frameworks: encode user's own mental models
  - Dynamic ingestion: new models can be added via natural language
  - Challenge mode: test models against new evidence, score fitness
  - Output: framework-based evaluations per thesis

Inputs:      Framework definitions, market data, thesis context
Outputs:     Framework evaluations, fitness scores, recommended frameworks
Dependencies: T3-2, T3-5
Complexity:  High
Agent:       Investment Philosopher AI
```

---

### Tier 4: Action & Output

> The "hands" — alerting, visualization, strategy, execution.

#### T4-1: Alert & Notification System
```
Description: Route alerts from all layers to channels.
  - Severity-based routing: black-swan → immediate, significant → digest
  - Channels: Telegram (recommended primary), Discord, email
  - Features: dedup, snooze, acknowledge, escalation
  - Digest mode: configurable hourly/daily summary

Inputs:      All alert streams from Tier 1-3
Outputs:     Delivered notifications, alert history
Dependencies: T2-1
Complexity:  Medium
Agent:       Backend Engineer
Stack:       python-telegram-bot or similar
```

#### T4-2: Dashboard / UI
```
Description: Monitoring dashboard.
  - Views: thesis board, metric scorecards, anomaly feed,
    debate summaries, portfolio recommendations, macro cycle gauge
  - MVP: Streamlit (fast to build)
  - Production: FastAPI + React/Next.js

Inputs:      All system state via T0-3
Outputs:     Web dashboard
Dependencies: T0-3 (build incrementally as data flows)
Complexity:  High
Agent:       Frontend/Fullstack Engineer
Stack:       Streamlit (MVP) → FastAPI + Next.js (production)
```

#### T4-3: Strategy Evolution Engine
```
Description: Self-evolving trading strategies.
  - Strategy genome: entry/exit rules, parameters, risk limits
  - Fitness: Sharpe ratio, max drawdown, profit factor
  - Mutation: parameter perturbation, rule addition/removal
  - Crossover: combine elements of top performers
  - Backtesting harness: replay historical data
  - Paper trading validation before any live deployment

Inputs:      Historical data, strategy templates, fitness criteria
Outputs:     Evolved strategies, backtest results, fitness rankings
Dependencies: T1-1, T1-2, T1-3, T2-1
Complexity:  Very High
Agent:       Quant Developer
Stack:       Custom or OpenEvolve integration
```

#### T4-4: Execution Integration (Perps DEXes)
```
Description: Live execution connectors.
  - Venues: dYdX, Hyperliquid, GMX (configurable)
  - Features: order management, position tracking, PnL, circuit breakers
  - MANDATORY: paper trading mode, max position limits, kill switch
  - ⚠️  LIVE MONEY — extreme care required. Build last.

Inputs:      Strategy signals from T4-3, risk limits
Outputs:     Order execution, position state, PnL tracking
Dependencies: T3-3, T4-3
Complexity:  Very High (+ high risk)
Agent:       Trading Infrastructure Engineer
Stack:       ccxt, web3.py, venue-specific SDKs
```

---

## 5. Recommended Build Sequence

```
Phase 1 (Foundation):     T0-1 + T0-4 (parallel) → T0-2, T0-3, T0-5
Phase 2 (Data - Priority): T1-1, T1-2, T1-3, T1-5, T1-7 (parallel, core altcoin data)
Phase 2b (Data - Social):  T1-4, T1-8 (parallel, depends on API access)
Phase 2c (Data - Advanced): T1-6, T1-9 (parallel, lower priority)
Phase 3 (Analysis):        T2-1, T2-2, T2-3, T2-4 (as data flows)
Phase 4 (Intelligence):    T3-1 → T3-2 → T3-3 (sequential core path)
Phase 4b (Intelligence):   T3-4, T3-5, T3-6 (parallel support systems)
Phase 5 (Output):          T4-1, T4-2 (start early, build incrementally)
Phase 6 (Strategy):        T4-3 → T4-4 (last, most complex, highest risk)
```

---

## 6. Stack Summary

```
Language:       Python 3.11+
Models:         Pydantic v2
Async:          asyncio + aiohttp
Data:           DuckDB (time-series), SQLite (metadata), ChromaDB (vectors)
APIs:           aiohttp, httpx
Rate limiting:  aiolimiter
Config:         pydantic-settings, python-dotenv
Logging:        structlog
LLM:            anthropic SDK (Claude for debate/thesis/judge agents)
Quant:          numpy, scipy, statsmodels, scikit-learn
Alerts:         python-telegram-bot
Dashboard:      Streamlit (MVP)
Trading:        ccxt, web3.py
Testing:        pytest, pytest-asyncio
```

---

## 7. Open Questions (from Interview)

Track answers here as they're resolved:

- [ ] Q1: Project universe size → ___
- [ ] Q2: Real-time latency requirements → ___
- [ ] Q3: Chains in scope → ___
- [ ] Q4: X API tier → ___
- [ ] Q5: Trusted trader seed set → ___
- [ ] Q6: Notification channel → ___
- [ ] Q7: Debate archetypes → ___
- [ ] Q8: Debate format → ___
- [ ] Q9: Kelly fraction → ___
- [ ] Q10: Knowledge graph tech → ___
- [ ] Q11: Mental models to pre-load → ___
- [ ] Q12-14: Polymarket scope → ___
- [ ] Q15-17: Strategy/execution → ___
- [ ] Q18-20: Scoring/sanitization → ___

---

*Generated for 0xhelios multiagent research system. Living document — update as interview questions are resolved and architecture decisions are made.*
