# How AI Bids Bridge -- Solving Humanity's Last Game
## by Robert Salita, Paris, France


Version v0.0 (2026-02-06)

> **Status (preliminary working draft)**: This is a technical design paper written ahead of full code completion, testing, and benchmarking. As a result, performance claims and quantitative results are intentionally high-level and may be revised.
>
> **Novelty claims**: The "Claims of Novelty" section is anticipatory at this time. A formal literature search and direct comparisons to prior work are planned.
>
> **Audience**: Currently technical (builders/researchers) with some bridge-player framing. As benchmarks and results solidify, later versions will reframe and may split material by audience.
>
> **Evaluation & validity**: Benchmarking and validation tooling already exist in the open-source codebase; this paper will incorporate measured results as they stabilize.

---

## Table of Contents

1. [Humanity's Last Game](#humanitys-last-game)
2. [Claims of Novelty](#claims-of-novelty)
3. [Core Philosophy](#core-philosophy)
4. [How Humans Learn to Bid — and How AI Differs](#how-humans-learn-to-bid--and-how-ai-differs)
5. [Glossary of Terms](#glossary-of-terms)
6. [A Technical Discussion of the Bidding Table (BT)](#a-technical-discussion-of-the-bidding-table-bt)
7. [Criteria: The Language of Bidding Constraints](#criteria-the-language-of-bidding-constraints)
8. [Bid Categories](#bid-categories)
9. [Valid, Rejected, and Invalid Bids](#valid-rejected-and-invalid-bids)
10. [Statistics: Measuring Bid Quality](#statistics-measuring-bid-quality)
11. [Par Score: The Gold Standard](#par-score-the-gold-standard)
12. [Selecting and Scoring Bids](#selecting-and-scoring-bids)
13. [Guardrails: Injecting Common Sense](#guardrails-injecting-common-sense)
14. [Estimated Tricks and Quick Losers](#estimated-tricks-and-quick-losers)
15. [Ordering Recommendations](#ordering-recommendations)
16. [A Technical Discussion of the AI Model Path](#a-technical-discussion-of-the-ai-model-path)
17. [Interference and Competition](#interference-and-competition)
18. [Sacrifice Bidding](#sacrifice-bidding)
19. [The Double Threat: Risk Assessment in Competitive Auctions](#the-double-threat-risk-assessment-in-competitive-auctions)
20. [Information and Uncertainty](#information-and-uncertainty)
21. [A Technical Discussion of the AI Bidding Pipeline](#a-technical-discussion-of-the-ai-bidding-pipeline)
22. [Introducing Par Bidding](#introducing-par-bidding)
23. [Future Directions](#future-directions)

---

## Humanity's Last Game

Contract bridge is the last major game that remains **unsolved** by artificial intelligence. In this context, "unsolved" means that no existing AI model plays bridge at a superhuman level — no program consistently outperforms the best human experts across the full scope of the game. Chess fell to Deep Blue in 1997. Go fell to AlphaGo in 2016. Poker was cracked by Libratus and Pluribus shortly after. Bridge still stands.

The distinction is not merely one of difficulty — it is structural. Chess and Go are games of **complete information**: both players see the entire board at all times. Every piece, every stone, every possible move is visible. There is nothing hidden. This property is what makes brute-force search and positional evaluation so powerful in those domains — an engine can, in principle, evaluate every reachable game state because the state is fully observable. Bridge, by contrast, is a game of **partial information**. Each player sees only their own 13 cards. The remaining 39 cards are hidden — distributed among the other three hands in ways that can only be inferred from the bidding, the play, and the statistical constraints of the deal. Every decision in bridge is made under uncertainty: uncertainty about partner's hand, uncertainty about the opponents' hands, uncertainty about how the cards lie. This is not a minor complication layered atop an otherwise solvable game. Partial information changes the fundamental nature of the problem. In a complete-information game, the optimal strategy can be computed by looking deep enough into the game tree. In a partial-information game, there is no single game tree — there is a vast forest of possible worlds, each consistent with what the player can observe, and the optimal action depends on reasoning probabilistically across all of them. Poker shares this partial-information property, which is why it resisted AI longer than chess and Go. But bridge adds a layer that poker lacks: **cooperative partnership**. In poker, each player acts alone. In bridge, two players must coordinate their actions through a severely constrained communication channel (the auction) without being able to see each other's cards. This combination — partial information, partnership cooperation, adversarial competition, and a communication protocol embedded in the game itself — is what makes bridge uniquely hard.

Why does it remain unsolved? Because bridge is a game of two fundamentally distinct phases, each presenting its own AI challenge.

### Phase 1: The Auction

Every bridge deal begins with the **auction** (also called bidding). The four players, seated in two partnerships, take turns making calls — bids, passes, doubles, or redoubles — to establish a **contract**: the trump suit (or notrump) and the number of tricks the declaring side commits to win. The auction is a structured conversation under severe constraints: partners communicate information about their hands through the bids themselves, but they cannot see each other's cards and may not exchange any private signals. Each bid simultaneously conveys information, extracts information from partner's response, and competes against the opponents who are conducting their own parallel conversation.

This makes bidding a problem of **cooperative communication under uncertainty with adversarial interference** — a combination that is extraordinarily difficult for AI. The best current AI bidding models perform at roughly a **beginner-to-intermediate level**. They can follow basic conventions but struggle with the nuanced judgment, inference, and partnership coordination that experienced human players develop over years of practice.

### Phase 2: Play of the Cards

Once the auction concludes and a contract is established, the deal enters the **card play** phase. One player (the declarer) plays both their own hand and the exposed dummy hand, attempting to fulfill the contract. The defenders coordinate to defeat it. Card play involves planning, counting, deception, and deep combinatorial reasoning.

Currently, some **closed-source AI models** (notably GIB, used on Bridge Base Online) play the cards at an **advanced intermediate level** — competent enough to challenge most club players but still well below expert and world-class standard. These engines handle routine technique adequately but fall short on the complex squeeze plays, endplays, deceptive gambits, and defensive inferences that define expert card play.

### The Unsolved Frontier

Bridge's combination of imperfect information, partnership communication, and the need to excel at both bidding and play makes it uniquely resistant to the approaches that conquered other games. This document focuses on the bidding phase — the harder of the two problems and the one where AI has the most ground to make up.

Yet there is strong reason for optimism. An AI model trained on millions of real-world deals — each annotated with double-dummy par scores, hand evaluations, and auction outcomes — has the potential to uncover bidding principles that a century of human literature has only approximated. Where textbooks rely on heuristics refined through intuition and limited sample sizes, a data-driven model can expose the true statistical relationships between hand features, auction sequences, and optimal contracts. Such a model would not merely replicate what strong players already know; it could reveal systematic biases in conventional bidding wisdom, identify undervalued hand patterns, and quantify the real cost of common bidding errors with a precision that human analysis cannot match. In short, AI may not only solve bridge bidding — it may fundamentally deepen our understanding of what optimal bidding actually looks like.

---

## Claims of Novelty

This project departs from prior bridge AI efforts in several fundamental ways. The novelty claims in this section are **anticipatory**: this paper is being written ahead of full code completion, testing, and benchmarking, and a formal literature search is forthcoming. As a result, claims here should be read as statements of intended contributions and design commitments, not as finalized research conclusions.

Taken individually, each represents a meaningful advance. Taken together, they aim to define an approach to bridge bidding that, to our knowledge, is not well-represented in the existing literature.

### Superhuman as the Explicit Goal

Most bridge AI systems aim to play at a "competent" or "expert" level — to match strong human performance. This project sets a deliberately higher bar: **superhuman bidding**. The goal is not to replicate what the best humans do, but to surpass it — to discover bidding strategies that yield higher expected scores than any human system achieves. This is not aspirational rhetoric; it is an architectural commitment. Every design decision — the par-based objective function, the statistical evaluation pipeline, the guardrail system — is oriented toward identifying bids that optimize outcomes beyond what human intuition and convention can reach. To our knowledge, no existing bridge AI project, open or closed source, has declared superhuman bidding as its primary design target.

### Open Source Availability

The strongest bridge-playing programs in existence — GIB, Bridge Baron, and others — are **closed source**. Their algorithms, training data, and evaluation metrics are proprietary. This means the bridge community cannot inspect, reproduce, critique, or build upon their methods. Progress is siloed inside commercial products.

This project is fully **open source**. The codebase, the data pipelines, the evaluation tools, the bidding table, and the documentation are all publicly available. Any researcher, developer, or bridge enthusiast can examine how bids are selected, run the system against their own deals, identify weaknesses, and contribute improvements. Open source is not merely a distribution choice — it is a commitment to **transparency and reproducibility** that is essential for genuine scientific progress. If this system claims a bid is optimal, anyone can verify or refute that claim by examining the evidence and the code that produced it.

### Par Bidding as a First-Class Technique

Traditional bridge AI systems evaluate bids using heuristics borrowed from human bidding theory — point count thresholds, suit quality metrics, convention adherence. These are proxies for what actually matters: **the score on the board**.

This project introduces **Par Bidding** as a first-class evaluation technique. Every candidate bid is assessed against the double-dummy par score — the theoretically optimal result when both sides play correctly. This is not a secondary metric or a post-hoc analysis tool; it is the **primary objective function** that drives bid selection. A bid is good if it steers the auction toward the par contract; a bid is bad if it steers away from it, regardless of whether it "correctly describes" the hand in conventional terms.

To our knowledge, no prior bridge AI system has placed par score optimization at the center of its bid evaluation pipeline. Systems that use double-dummy analysis typically apply it to card play (planning declarer play or defensive strategy), not to bid selection itself. Par Bidding reframes the auction as a score-optimization problem rather than a hand-description problem — a conceptual shift that, to our knowledge, is novel.

### A Deterministic, Evidence-Based Approach

The dominant paradigm in modern game AI is the neural network: train a deep model on millions of examples, and let it learn opaque internal representations that produce strong play. This approach has been spectacularly successful in chess (AlphaZero), Go (AlphaGo), and poker (Pluribus). It has also been applied to bridge, most notably by NukkAI's NooK system.

This project takes a fundamentally different path. The bidding engine is **deterministic and evidence-based**: given the same hand, the same auction history, and the same bidding table, it produces the same recommendation every time. There is no stochastic sampling, no neural network inference, no learned embeddings. Instead, the system performs structured lookup against a massive corpus of historically played deals, computes calibrated statistics over matched outcomes, applies interpretable guardrails grounded in bridge fundamentals, and ranks candidates by a transparent composite score.

This deterministic approach offers several advantages that neural methods cannot easily match:

- **Interpretability.** Every recommendation can be fully explained: which deals matched, what their par scores were, which guardrails fired, and why. A neural network can say "bid 2♠ with probability 0.73" but cannot say *why*.
- **Debuggability.** When the system makes a bad recommendation, the cause can be traced to specific data, specific criteria, or specific guardrail thresholds — and fixed. Neural network failures are notoriously difficult to diagnose.
- **Reproducibility.** The same inputs always produce the same outputs. This makes systematic evaluation, regression testing, and A/B comparison of bidding strategies straightforward.
- **Incremental improvement.** New conventions, new guardrails, new evaluation factors, and new data can be added without retraining a monolithic model. The system evolves by accretion of knowledge, not by expensive retraining cycles.

The trade-off is clear: deterministic systems lack the ability to generalize to truly novel situations the way neural networks can. But for a domain as structured and well-documented as bridge bidding — where millions of played deals provide dense coverage of the auction space — the deterministic approach may be not just viable but superior.

---

## Core Philosophy

This system takes a **structured inference approach** to bridge bidding rather than training an end-to-end neural network. Every recommendation is grounded in historical evidence from matched deals in the Bidding Table (BT), ensuring calibrated probabilities and interpretable explanations.

The fundamental belief: **a good bid maximizes expected score while managing risk, and can be explained in terms bridge players understand** — fit, stoppers, range position, trick-taking power, and competitive context.

Key principles:

- **Evidence over opinion**: Recommendations are backed by statistical evidence from thousands of matched deals, not by hard-coded rules or opaque neural outputs.
- **Interpretability**: Every recommendation can be explained via underlying posteriors — suit lengths, HCP distributions, fit quality, par contracts.
- **Common sense guardrails**: Even statistically well-supported bids can violate bridge fundamentals. Guardrails catch bids that exceed trick-taking capacity, ignore total-point requirements, or miss game/slam opportunities.
- **Calibration**: Probabilities are empirically validated against historical outcomes, not just model outputs.
- **Extensibility**: New conventions, decision factors, and heuristics can be added incrementally without retraining a monolithic model.

---

## How Humans Learn to Bid — and How AI Differs

Bridge bidding has been taught, learned, and refined by humans for over a century. Understanding how human players develop bidding skill — and where their methods hit fundamental limits — illuminates why an AI approach is both necessary and powerful, and where humans still hold advantages that AI cannot easily replicate.

### A Brief History of How Bridge Players Learn to Bid

**Stage 1: Rules and Mnemonics (Beginner)**

Every bridge player begins with simple rules distilled from generations of expert experience:

- *Count your points*: A = 4, K = 3, Q = 2, J = 1. Open with 13+. Respond with 6+.
- *Count your shape*: A 5-card major is biddable. Raise partner with 3-card support.
- *Level thresholds*: Game needs 25 points. Slam needs 33 points. Grand slam needs 37.
- *Conventions as recipes*: Stayman asks for 4-card majors. Blackwood asks for aces. Jacoby transfers.

These rules are taught through **textbooks** (Goren, Bergen, Hardy, Lawrence), **classes** (ACBL-affiliated teachers), and **online tutorials**. The pedagogical method is almost always *rule → example → practice*: state the rule, show a hand that illustrates it, then deal practice hands.

**Stage 2: Judgment and Exceptions (Intermediate)**

With experience, players learn that the simple rules have exceptions:

- "I have 12 HCP, but they're all unsupported queens and jacks — this hand plays like 10."
- "I have only 11 HCP, but I have a 6-card spade suit with three honors — I should open."
- "The rule says 25 points for game, but we have a double fit so 22 is enough."

This judgment is acquired through **thousands of hands played** (typically 5,000–20,000 over several years), **post-mortems** with partners and mentors, and **reading expert analysis** in bridge magazines and columns. The learning method is essentially *pattern recognition through repetition* — the player builds an internal library of situations and their correct responses.

**Stage 3: Theory, Inference, and Opponent Modeling (Expert)**

Expert players internalize a deeper theoretical framework:

- **Inference from the auction**: "Partner passed over 1H, so he doesn't have 4+ spades and 6+ HCP — I can place him with a weak hand or short spades."
- **Principle of restricted choice**: "If East plays the queen, it's twice as likely he was forced to play it (from Qx) than that he chose to play it (from QJ)."
- **Total-trick theory**: "We have 9 combined trumps, so bidding to the 3-level is safe."
- **Opponent modeling**: "This pair plays a strong club system — their 1D opening is artificial and says nothing about diamonds."

Expert learning involves **study partnerships** (hundreds of hours discussing specific sequences with a regular partner), **review of expert vugraph** commentary, **simulation** (dealing random hands matching a given auction and analyzing outcomes), and **competitive experience** at the highest levels.

**Stage 4: Partnership Agreements and System Construction (World-Class)**

At the world-class level, pairs spend enormous effort constructing **bidding systems** — comprehensive agreements about what every bid means in every context. A top pair's system notes can run to 50+ pages. This is effectively a human-built "bidding table" — but it lives in the players' memories and notes, covers only the sequences the pair has discussed, and is tested through match play rather than systematic analysis.

### The Limitations of Human Methods

Despite a century of refinement, human bidding methods have fundamental limitations:

| Limitation | Description |
|-----------|-------------|
| **Imprecise metrics** | HCP is a crude proxy for trick-taking power. 4-3-3-3 with 15 HCP plays very differently from 5-5-2-1 with 15 HCP, but the point count is identical. |
| **Small sample size** | Even a prolific player sees 50,000 hands in a lifetime. The BT contains statistics from 100M+ deals. No human can internalize that breadth of experience. |
| **No ground truth** | After a hand is played, humans know the *actual* result, but not the *optimal* result. They can't easily answer "what was the par score?" or "what would have happened in 3NT instead of 4H?" without laborious analysis. |
| **Confirmation bias** | Humans remember spectacular successes and failures, not the thousands of routine hands. A player who once made 7NT on 30 HCP may overbid slams for years. |
| **Rule rigidity** | "Open with 13 points" becomes a constraint rather than a guideline. Intermediate players often pass good 11-point hands because "the rule says 13." |
| **Limited exploration** | Humans stick to bidding sequences they've practiced. A pair that has never discussed 1C-1H-2S-3D won't find the optimal action there — they'll guess. |
| **No systematic optimization** | Humans cannot answer: "If I change my 1NT range from 15-17 to 14-16, how does that affect my expected score across 10,000 deals?" They lack the machinery to evaluate systemic changes. |
| **Cognitive load** | Remembering hundreds of conventions, their exceptions, and their interactions under time pressure leads to errors. Tournament bridge allows ~7 minutes per deal. |

### How AI Approaches the Problem

This system takes a fundamentally different approach at every stage:

| Human Approach | AI Approach |
|---------------|-------------|
| **Learning from textbooks** | Learning from millions of actual tournament deals |
| **Rules as starting point** | Evidence as starting point; rules derived from data |
| **Teacher explains principles** | Statistics reveal principles; domain experts validate |
| **Practice hands (dozens)** | Matched deals (thousands per auction) |
| **Memory-based pattern recognition** | Indexed tree lookup + posterior computation |
| **Judgment built over years** | Judgment encoded in criteria, guardrails, and scoring weights |
| **Post-mortem with partner** | Systematic comparison against double-dummy analysis |
| **"We need 25 for game"** | "Expected tricks: 9.3 (from QT + length + fit). Par score: +420 (4H). TP: 26." |

### Humans vs AI: Detailed Comparison

| Dimension | Human Player | AI System |
|-----------|-------------|-----------|
| **Training data** | 5,000–50,000 hands played in a lifetime | 100M+ historical tournament deals |
| **Strength metric** | HCP (4-3-2-1), sometimes adjusted for shape | HCP + Distribution Points + Total Points + Quick Tricks + LTC + Estimated Partnership Tricks (multi-factor) |
| **Bid evaluation** | "Does this feel right?" + rule check | Criteria gate + composite score (par, typicality, threat, guardrail penalty) |
| **Optimization target** | Win the event (relative scoring; opponent-dependent) | Maximize expected score vs par (absolute scoring; opponent-independent) |
| **Ground truth** | Actual result at the table (noisy — depends on play quality, defense, opening lead) | Double-dummy analysis (optimal play/defense, deterministic) |
| **Par score** | Rarely computed; "could we have done better?" is a vague question | Computed for every deal via `endplay` library; used as the optimization target and scoring anchor |
| **EV estimation** | Intuitive ("this contract usually makes") | Simulation across matched deals; weighted average of DD outcomes per strain/declarer |
| **Sample breadth** | One partnership's experience; biased toward their style | All observed auctions across all players; style-agnostic |
| **Speed** | ~7 minutes per deal (tournament pace) | ~100ms per bid evaluation; full auction path in <5s |
| **Consistency** | Varies by fatigue, pressure, mood, partnership tension | Deterministic given the same inputs |
| **Precision** | "About 25 points between us" | "Expected partnership TP: 25.3 (P10=22, P90=29)" |
| **Exploration** | Only sequences the pair has discussed | Every sequence observed in the BT (~461M nodes) |
| **Convention handling** | Memorized; error-prone under pressure | Encoded in BT criteria; evaluated mechanically |
| **Adaptability to opponents** | Strong — adjusts to opponents' style, skill, and tendencies | Weak — treats all opponents as average tournament players |
| **Partnership dynamics** | Understands partner's tendencies, confidence level, and likely errors | No model of partner's actual tendencies; uses statistical averages |
| **Table presence** | Reads tempo, body language, hesitations (within ethical rules) | No access to table-feel information |
| **Explainability** | "I bid 4H because we have a fit and enough for game" | "Score: +142. Par: +420 (4H by S). EstTricks: 10.2. Guard: 0. Typicality: 0.73." |

### The Significance of Ground Truth

The single most important advantage AI has over human bidding is **access to ground truth**.

**Double-Dummy (DD) Analysis** solves each deal perfectly — computing the maximum number of tricks each side can take in each strain with optimal play and defense. This is the theoretical ceiling: no human or computer can do better than DD results in practice (barring defender errors).

**Par Score** is derived from DD analysis: it is the score that results when both sides bid to their optimal contract given DD trick counts and the scoring rules (vulnerability, game/slam bonuses, undertrick penalties). Par score answers the question humans can rarely answer: *"What should have happened on this deal?"*

**Expected Value (EV)** extends this to uncertainty. Because the bidder doesn't know the exact cards in the other three hands, the system computes EV by simulating across the set of matched deals — deals from the database that are consistent with the auction so far. For each matched deal, DD analysis provides the exact outcome. The weighted average across all matched deals gives the EV of each candidate bid.

This gives the AI a **closed-loop optimization target**: recommend the bid that maximizes expected par-relative score. Humans have no equivalent — they optimize based on heuristics ("points for game"), experience ("this usually works"), and intuition.

### Where AI Excels

**Speed**: The system evaluates every candidate bid in milliseconds. A human considering 3-4 options spends minutes weighing pros and cons. The AI considers *every* legal continuation.

**Precision**: Human estimates ("about 25 points between us") become precise distributions ("E[partnership TP] = 25.3, P10 = 22, P90 = 29"). The system knows not just the expected value but the shape of the uncertainty.

**Experience through data**: The BT encodes the collective experience of millions of tournament players. Even the most prolific human player has seen a tiny fraction of the auctions the system has indexed. For a rare auction like `1C-2D-X-3D-3S`, a human may be guessing; the system has statistics from hundreds or thousands of matching deals.

**Breadth of exploration**: Humans stick to practiced sequences. The system explores every continuation in the BT, including bids the human wouldn't consider. This is especially valuable in competitive auctions where the "obvious" bid may not be optimal.

**Systematic evaluation**: The system can answer questions humans cannot: "What if we change our 1NT range from 15-17 to 14-16? How does that affect expected score?" By replaying auctions through the BT with modified criteria, the system can evaluate systemic changes across thousands of deals.

**Expert guidance without bottleneck**: Domain experts contribute by validating criteria, writing overlay rules, and tuning guardrail weights. Their knowledge is encoded once and applied to every bid thereafter — unlike human teaching, which must be repeated for every student. A single expert's insight about "Stayman requires a 4-card major" is encoded as a criterion and applied to every Stayman sequence in the database.

**Consistency**: The system never has a bad day. It doesn't forget conventions, miscalculate points, or make emotional bids. Given the same inputs, it always produces the same output.

### Where Humans Still Excel

Despite AI's advantages, human players retain significant edges in areas the current system does not model:

**Opponent modeling**: Expert humans adjust their bidding based on who they're playing against. Against a weak pair, they bid more aggressively (opponents will defend poorly). Against a pair that never balances, they open light. Against a pair that always sacrifices, they underbid to set traps. The AI system treats all opponents as generic tournament-average players.

**Partnership tendencies**: A human player knows their partner's style: "Partner tends to overbid with good shape" or "Partner's 1NT range is really 14-16 even though our card says 15-17." The system has no model of a specific partner — it uses the aggregate statistics from all players.

**Metagame and field awareness**: In matchpoint scoring, the optimal bid depends on what the rest of the field is doing. If everyone else is bidding 3NT, there's no gain in bidding 3NT too — you need to find the bid that beats the field. Experts develop a sense of "what the field will do" that the system lacks.

**System innovation**: Top pairs invent new conventions and treatments that improve their results. The AI system can only evaluate bids within the existing BT — it cannot *invent* a new convention (though it can evaluate one if told the criteria). Human creativity drives the evolution of bidding theory; AI can measure the results but not originate the ideas.

**Ethical inference from tempo**: Within the rules of bridge, players receive information from the *timing* of opponents' actions. A long hesitation before passing suggests values or an alternative action; a quick pass suggests a clear decision. This is legal information that the AI system has no access to.

**Contextual judgment in novel situations**: When a human encounters a situation they've never seen, they can reason by analogy, apply general principles, and make a judgment call. The AI system in a novel situation (no BT coverage, no matched deals) has far less basis for a recommendation. Human generalization is still superior to AI's data-dependent inference when data is absent.

### The Path Forward

The strongest approach combines both:

- **AI provides the infrastructure**: fast evaluation, ground-truth comparison, systematic coverage, probabilistic reasoning, and evidence-backed recommendations.
- **Humans provide the knowledge**: convention design, criteria validation, edge-case judgment, opponent modeling, and strategic innovation.

The guardrail system embodies this partnership: AI computes optimal bids from data, and human-defined guardrails inject bridge principles that data alone cannot capture. The custom criteria overlay lets experts patch gaps the AI's statistical extraction missed. The Q&A system translates AI posteriors into concepts humans understand (par score, suit lengths, fit, stoppers).

Neither humans nor AI are sufficient alone. Together, they produce bidding recommendations that are both **statistically grounded** and **bridge-sensible**.

---

## Glossary of Terms

### Bridge Fundamentals

| Term | Definition |
|------|-----------|
| **HCP** | High Card Points. A=4, K=3, Q=2, J=1. Standard measure of hand strength. Range: 0–37. |
| **Distribution Points** | Points awarded for shape: void=3, singleton=2, doubleton=1. Added to HCP to get Total Points. |
| **Total Points (TP)** | HCP + Distribution Points. Used to estimate trick-taking power; ranges roughly 0–40. |
| **Strain** | The denomination of a contract: Clubs (C), Diamonds (D), Hearts (H), Spades (S), or No Trump (NT). |
| **Level** | The number of tricks above 6 contracted for (1–7). A 3NT contract requires 9 tricks. |
| **Vulnerability** | A scoring condition (None, NS, EW, Both) that increases penalties for going down and bonuses for making game/slam. |
| **Dealer** | The player who bids first (N, E, S, W). Determines seat order for the entire auction. |
| **Fit** | When a partnership holds 8+ cards in a suit. A fit improves trick-taking power significantly. |
| **Stopper** | A holding that prevents opponents from running a suit (typically A, Kx, or Qxx+). Critical for NT contracts. |
| **Quick Tricks (QT)** | Tricks that can be cashed immediately without losing the lead. AK=2, AQ=1.5, A=1, KQ=1, Kx+=0.5. |
| **Losing Trick Count (LTC)** | A hand evaluation method counting potential losers (0–3 per suit, 0–12 total). Void=0, singleton without A=1, doubleton missing A/K=up to 2, 3+ cards missing A/K/Q=up to 3. |
| **Par Score** | The theoretically correct result if both sides bid and play optimally. Derived from double-dummy analysis. |
| **Par Contract** | The contract that achieves the par score. Multiple par contracts can exist (e.g., 4H by N and 4H by S). |
| **Double Dummy (DD)** | Analysis assuming all four hands are visible. Gives the maximum tricks achievable with perfect play. |
| **EV (Expected Value)** | The average score across all possible outcomes, weighted by probability. |
| **IMP** | International Match Points. A logarithmic scoring scale that reduces the impact of extreme swings. |

### System-Specific Terms

| Term | Definition |
|------|-----------|
| **BT (Bidding Table)** | A tree structure encoding all captured bidding sequences with their criteria, statistics, and child nodes. ~461M rows. |
| **bt_index** | A unique uint32 identifier for each node in the BT. Used for O(1) lookups via the CSR traversal index. |
| **CSR Index** | Compressed Sparse Row index built at startup (~40s). Provides sub-millisecond BT traversal using direct-address lookup. |
| **Agg_Expr** | Aggregated criteria expressions for each seat at a BT node. Lists of constraint strings like `["HCP >= 10", "SL_S >= 4"]`. |
| **Phase2a** | Auction-conditioned posteriors computed from matched historical deals. Provides distributions for HCP, suit lengths, fit, threats, keycards, and onside probabilities. |
| **EEO** | Evidence-backed Explanation Object. Aggregates par score statistics, contract distributions, and risk metrics into a utility score. |
| **Pinned Deal** | A specific deal selected for analysis. The system evaluates bids against this deal's exact cards, enabling precise criteria checking and trick estimation. |
| **Acting Seat** | The seat whose turn it is to bid (1–4), where Seat 1 is the dealer, Seat 2 is dealer's LHO, Seat 3 is dealer's partner, and Seat 4 is dealer's RHO. Determined from dealer + auction length. The seat is then mapped to a direction (N, E, S, W) via the dealer's identity. |
| **Acting Sign** | +1.0 when the acting seat maps to NS, -1.0 when it maps to EW. Used to flip NS-relative par scores to the acting side's perspective. |
| **Bayesian Shrinkage** | A technique to handle low sample sizes. Scores for bids with few matching deals are shrunk toward 0 (the prior), preventing noisy estimates from dominating. Formula: `base_shrunk = (base × N) / (N + K)` where K=5. |
| **Degraded Mode** | When a bid has too few matching deals (<10), posteriors are unreliable. The system flags this as `degraded_mode` with specific reasons. |

---

## A Technical Discussion of the Bidding Table (BT)

The Bidding Table is the foundation of the entire system. It is a massive tree structure (~461M rows) encoding every observed bidding sequence from BBO (Bridge Base Online) tournament data.

### Structure

Each BT node contains:

- **`bt_index`**: Unique identifier (uint32) for this node
- **`Auction`**: The full auction string up to this point (e.g., `"1C-P-1H"`)
- **`candidate_bid`**: The bid at this node (e.g., `"1H"`, `"P"`, `"X"`)
- **`next_bid_indices`**: List of child `bt_index` values — the bids that can follow
- **`Agg_Expr_Seat_1` through `Agg_Expr_Seat_4`**: Criteria expressions for each seat
- **`is_opening_bid`**: Whether this node represents an opening bid
- **`is_completed_auction`**: Whether the auction ends here (3 consecutive passes after a bid)

### Parent-Child Relationships

The BT is a tree, not a flat table. Traversal starts from opening bids and follows `next_bid_indices` to navigate deeper:

```
Opening (1C) → Response (1H) → Rebid (2NT) → ...
     bt_index=100    bt_index=500    bt_index=2300
```

Each node's `next_bid_indices` contains the `bt_index` values of all possible continuations. The CSR (Compressed Sparse Row) index makes this traversal O(1):

- **`offsets[bt_index]`** → start position in the flat arrays
- **`children[start:end]`** → child `bt_index` values
- **`bidcodes[start:end]`** → encoded bid codes (1–39: P, X, XX, 1C–7NT)
- **`openings`** → maps opening bid strings to their `bt_index`

### BT Construction

The BT is constructed from millions of publicly available tournament deals from ACBL, BBO and ffbridge:

1. Parse auction records from tournament data
2. Build the tree structure by splitting auctions into parent→child relationships
3. Collect criteria for each node by analyzing which hand characteristics are consistent with the bid at each seat
4. Compute statistics (deal counts, EV, par scores) via GPU-accelerated matching
5. Store as Parquet files for efficient loading

---

## Criteria: The Language of Bidding Constraints

Criteria are the bridge knowledge encoded in the BT. They describe what kind of hand is expected when a particular bid is made.

### Types of Criteria

**HCP Constraints:**
- `HCP >= 12` — opener typically has 12+ HCP
- `HCP <= 17` — a 1NT opening shows limited strength

**Suit Length Constraints:**
- `SL_S >= 5` — a 1S opening promises 5+ spades
- `SL_H >= 4` — a 1H response shows 4+ hearts
- `SL_D >= SL_C` — diamonds at least as long as clubs

**Named Criteria (Bitmap-Evaluated):**
- `Biddable` — hand meets minimum standards for the bid
- `Stopper` — hand has a stopper in a relevant suit
- Other precomputed boolean flags stored as bitmap columns

**Complex Expressions:**
- `SL_D >= SL_C & ((SL_D > SL_H & SL_D > SL_S) | ...)` — diamonds is the longest suit

### Evaluation Against a Deal

When a pinned deal is selected, each criterion is evaluated:

1. **Bitmap evaluation** (primary, O(1)): Precomputed boolean columns in `deal_criteria_by_seat_dfs`. Lookup: `criteria_df[criterion_name][deal_row_idx]` → True/False.
2. **Dynamic evaluation** (SL/HCP): For suit-length and HCP comparisons, evaluate against deal columns like `HCP_N`, `SL_N_S`, etc.

**All criteria must pass** (logical AND). If any criterion fails for the acting seat, the bid is marked as "wrong" for that deal.

### Insufficiently Specified Criteria

A known challenge: some BT nodes have **incomplete criteria** — missing HCP ranges, missing suit-length constraints, or no constraints at all. These gaps can lead to the system recommending bids for hands that don't match the bid's intended meaning. The guardrail system (see below) helps mitigate this, and an ongoing effort to audit and backfill criteria continues.

---

## Bid Categories

Each BT node is classified into one or more of **103 semantic categories** that describe the bid's strategic purpose. Categories are assigned by `classify_bid()` in `bbo_bt_classify_bids.py`, which analyzes the auction context.

### Category Groups

**Strategic Purpose:**
- `is_Preempt` — obstructive bid consuming bidding space
- `is_Sacrifice` — deliberately bidding a contract expected to fail, hoping the penalty is less than the opponents' score
- `is_Competitive` — bidding in a contested auction
- `is_Constructive` — cooperatively finding the best contract

**Strength Signals:**
- `is_Forcing` — partner must bid again
- `is_Invitational` — showing enough for game if partner has extras
- `is_SignOff` — requesting partner to pass
- `is_GameTry` — probing for game
- `is_SlamTry` — investigating slam

**Structural Role:**
- `is_Opening` — first substantive bid
- `is_Response` — partner's reaction to opening
- `is_Rebid` — opener's second bid
- `is_Overcall` — bid after opponent's opening
- `is_Balancing` — bid in passout seat

**Strain and Level:**
- `is_Major`, `is_Minor`, `is_Notrump`
- `is_GameLevel`, `is_SlamLevel`, `is_PartScore`

**Humorously Named:**
- `is_Striped_Tail_Ape_Double`, `is_Hail_Mary`

Categories are stored in `bbo_bt_categories.parquet` and displayed in the UI as comma-separated lists.

---

## Valid, Rejected, and Invalid Bids

Not every BT continuation is appropriate for every deal. The system classifies each potential next bid:

### Valid Bids

A bid is **valid** when all criteria in `Agg_Expr_Seat_N` (for the acting seat N) pass against the pinned deal. The hand matches the expected pattern for that bid.

### Wrong/Rejected Bids

A bid is **wrong** (or "rejected") when one or more criteria fail. The system identifies:

- `Wrong_Bid_S1`..`Wrong_Bid_S4`: Boolean flags per seat
- `Invalid_Criteria_S1`..`Invalid_Criteria_S4`: Names of failed criteria

**Special Pass handling:** When `permissive_pass=True` (the default), Pass bids are **never rejected**, even if their criteria fail. This prevents the system from forcing artificial bids when passing is the conservative choice.

### Rejected Continuations

Some BT nodes are rejected for structural reasons:

- **Dead ends**: No children and not a completed auction (`is_dead_end`)
- **Empty criteria**: `Agg_Expr_Seat_N` is empty/null — the system has no basis for evaluation
- **Underspecified criteria**: Missing HCP and Total_Points constraints — insufficient to determine hand suitability
- **Cannot complete**: No path to a completed auction downstream (`can_complete=False`)

### The Filtering Pipeline

```
All BT children at current node
    → Filter out dead ends / empty criteria
    → Check criteria against pinned deal
    → Mark wrong bids (criteria failures)
    → Keep only passing bids (+ Pass if permissive)
    → These are the candidate bids for scoring
```

---

## Statistics: Measuring Bid Quality

For each candidate bid, the system computes rich statistics from matched historical deals — the subset of deals in the BT that reached the same auction point and made the same bid.

### Key Statistics

**Par Score Statistics** (from `/bid-details` response):

| Statistic | Description |
|-----------|-------------|
| `mean` | Average par score across matched deals (NS-positive) |
| `median` | Middle value of par scores |
| `std` | Standard deviation — spread of outcomes |
| `p10`, `p25`, `p75`, `p90` | Percentiles — distribution shape |
| `iqr` | Interquartile range (p75 − p25) — central spread |
| `min`, `max` | Extreme outcomes |
| `p_par_ge_0` | Probability the par score is ≥ 0 (good for acting side) |
| `tail_risk_mean_neg` | Average magnitude of negative par scores — downside risk |

**Par Contract Distribution:**

| Statistic | Description |
|-----------|-------------|
| `topk` | Top-K most likely par contracts with probabilities |
| `contract_entropy` | Shannon entropy of contract distribution — ambiguity |
| `distinct_contracts` | Number of different par contracts seen |

Each `topk` entry contains: `contract` (e.g., "4H"), `pair` (NS/EW), `prob` (frequency), `avg_par_score` (average par for that contract).

**Double-Dummy Tricks:**
- `DD_{declarer}_{strain}`: Tricks achievable with perfect play (0–13)
- Available per declarer (N/E/S/W) and strain (C/D/H/S/NT)

**Expected Values:**
- `Avg_EV`: Precomputed average expected value for a bid
- `Avg_Par`: Precomputed average par score for a bid
- `EV_{pair}_{declarer}_{strain}_{level}`: Fine-grained EV by contract

### Sample Size and Degraded Mode

Statistics quality depends on sample size:

| Matched Deals | Status | Notes |
|---------------|--------|-------|
| < 10 | `degraded_mode="too_few_matches"` | Posteriors forbidden; estimates unreliable |
| 10–99 | `degraded_mode="sparse_match"` | Posteriors allowed with explicit warnings |
| 100+ | Normal | Full statistical confidence |

When sample size is low, **Bayesian shrinkage** pulls the score toward zero:

```
base_shrunk = (base × N) / (N + K),  where K = 5
```

This prevents a single matching deal with an extreme outcome from dominating the recommendation.

---

## Par Score: The Gold Standard

Par score is the central metric for evaluating bid quality. It represents the theoretically optimal result when both sides bid and play correctly.

### Why Par Score Matters

Par score answers the question: **"If the auction leads to optimal play by both sides, what is the expected score?"** It integrates:

- The best contract for the declaring side
- The best defense by the opponents
- The vulnerability context (affecting bonuses and penalties)

A bid that leads to higher average par scores is objectively better — it steers the auction toward favorable contracts.

### How Par Score Is Computed

1. For each matched deal, compute the double-dummy par result using the `endplay` library
2. This gives a `ParScore` (total points, NS-positive) and one or more `ParContracts`
3. Aggregate across all matched deals to get the par score distribution

### Acting-Side Perspective

Raw par scores are NS-positive (positive = good for North-South). To evaluate from the acting side:

```
acting_par = acting_sign × par_score_mean
```

Where `acting_sign = +1.0` when the acting seat maps to NS, `-1.0` when it maps to EW. This ensures a positive score always means "good for the bidder."

### Par Contract Distribution

Not all deals have the same par contract. The `par_contracts.topk` distribution shows:

```
1. 4H by NS (45% likely, avg par = +620)
2. 3NT by NS (30% likely, avg par = +600)
3. 5D by EW (15% likely, avg par = -100)
4. Pass (10% likely, avg par = 0)
```

**Contract entropy** measures ambiguity. High entropy means many different par contracts are possible — the "right" bid is less clear. Low entropy means one contract dominates — the bid's quality is more certain.

### Par and the Guardrail System

The guardrail system uses par contracts to detect:

- **Overbidding**: Bidding above the par level (e.g., 5C when par says 3NT)
- **Underbidding**: Stopping below par when your side owns it (e.g., 2H when par says 4H)
- **Strain inefficiency**: Choosing a strain that requires more tricks for the same score
- **Sacrifice context**: When par belongs to opponents, overbidding may be a deliberate sacrifice

---

## Selecting and Scoring Bids

### The Composite Score

Each candidate bid receives a **composite score** that balances multiple factors:

```
Score = Base + w_desc × DescTerm − w_threat × ThreatTerm − GuardPenalty
```

**Base Score:**
```
Base = acting_sign × mean_par
```
The par score from the acting side's perspective. This is the primary signal — bids leading to higher par scores rank higher.

**Description Term (Typicality):**
```
desc_term = desc_score − 0.5
```
Where `desc_score` (0–1) measures how typical the pinned deal is within the Phase2a posterior distribution for SELF. If the hand is at the 50th percentile for HCP and suit lengths (perfectly typical), `desc_score ≈ 1.0`. Atypical hands (extreme HCP or unusual shape) get lower scores.

- Default weight: `w_desc = 150`

**Threat Term:**
```
threat_term = max(p_them_6plus)  across all suits
```
The maximum probability that opponents hold a 6+ card fit in any suit. Higher threat means the opponents may compete or have game their way.

- Default weight: `w_threat = 120`

**Guard Penalty:**
The sum of all triggered guardrail penalties (see next section), multiplied by `w_guard` (default 1.0).

### Weight Customization

All weights are exposed as UI sliders, allowing users to tune the balance between par score emphasis, typicality, threat sensitivity, and guardrail aggressiveness.

---

## Guardrails: Injecting Common Sense

Guardrails are a safeguard against insufficiently specified criteria in the BT. Even when the BT says a bid is "valid" (criteria pass), the bid may violate basic bridge principles. The guardrail system computes a non-negative penalty that demotes such bids.

### The Seven Guardrail Checks

**Overbid Checks** (bid level too high):

| # | Check | Condition | Penalty | Default Weight |
|---|-------|-----------|---------|----------------|
| 1 | **OVERBID_VS_PAR** | Bid level exceeds par contract level | `levels_over × weight` | 80 per level |
| 2 | **TP_SHORTFALL** | Combined partnership TP below standard minimum for level | `shortfall × weight` | 15 per TP point |
| 3 | **NEG_PAR_HIGH_LEVEL** | Acting-side par is negative at level 4+ | `|acting_par| × weight` | 0.5 multiplier |
| 4 | **STRAIN_INEFFICIENCY** | Bidding 5m (11 tricks) when par is 3NT (9 tricks) | Flat penalty | 60 |
| 5 | **TRICKS_SHORTFALL** | Estimated tricks below required for contract level | `shortfall × weight` | 30 per trick |

**Underbid Checks** (bid level too low):

| # | Check | Condition | Penalty | Default Weight |
|---|-------|-----------|---------|----------------|
| 6 | **UNDERBID_VS_PAR** | Bid level below par contract owned by our side | `levels_under × weight` | 40 per level |
| 7 | **TP_SURPLUS_UNDERBID** | Partnership TP exceeds threshold for a higher level | `surplus × weight` | 8 per TP point |

### Total Points Thresholds

The minimum partnership Total Points for likely making a contract at each level:

| Level | Tricks Required | Min Total Points |
|-------|----------------|-----------------|
| 1 | 7 | 20 |
| 2 | 8 | 22 |
| 3 | 9 | 25 |
| 4 | 10 | 26 |
| 5 | 11 | 29 |
| 6 | 12 | 33 |
| 7 | 13 | 37 |

### Sacrifice Discount

When the par contract belongs to the **opponents** (not our side), overbid checks (1, 2, 3, 5) are discounted by a sacrifice factor (default 70%). The rationale: bidding above par may be a deliberate sacrifice — going down for less than the opponents would score.

The discount does **not** apply to underbid checks (6, 7) or strain inefficiency (4).

---

## Estimated Tricks and Quick Losers

These heuristic models answer the question: **"Given what I can see (my hand) and what I expect (partner's posterior), how many tricks can we take?"**

This is distinct from DD tricks, which assume perfect play with all four hands visible. The estimated trick model uses only information available to the bidder.

### Estimated Partnership Tricks

Combines five components:

```
EstTricks = SelfQT + SelfLength + PartnerQT + PartnerLength + FitBonus
```

**Self Quick Tricks** (exact, from visible hand):
- AK=2, AQ=1.5, A=1, KQ=1, Kx+=0.5 per suit

**Self Length Tricks:**
- Trump suit: cards beyond 3 × 0.5
- Side suits: cards beyond 4 × 0.5

**Partner Quick Tricks** (estimated from HCP posterior):
- `E[partner_HCP] / 3.5` — empirical ratio of ~1 QT per 3.5 HCP

**Partner Length Tricks:**
- `max(0, E[partner_suit_length] − 4) × 0.4` per side suit (discounted for uncertainty)

**Fit Bonus** (trump contracts only):
- `max(0, E[fit_length] − 7) × 0.5` from Phase2a fit histograms

The result is capped at 0–13 and feeds directly into the TRICKS_SHORTFALL guardrail.

### Quick Losers

Estimates tricks opponents can cash immediately (before declarer gains control):

**Trump contracts:**
- Trump suit: 0 quick losers (declarer controls timing)
- Side suits: count missing A and K (0–2 per suit)
- Partner adjustment: if partner is short (≤1 cards) and we have 2 losers, reduce by 1 (partner ruffs)

**NT contracts:**
- Suits where combined length < 7 and missing A: 2 quick losers
- Suits where combined length < 7 and have A but missing K: 1 quick loser
- Suits with AK or combined length ≥ 7: 0 quick losers

### Display Columns

The Advanced table shows:

| Column | Description |
|--------|-------------|
| **EstTricks** | Estimated partnership tricks for the bid's strain |
| **QLosers** | Estimated quick losers |
| **SelfQT** | Self's quick tricks (from exact hand) |
| **SelfLTC** | Self's Losing Trick Count |

These can be compared against DD tricks to see how the heuristic relates to perfect play (typically 1–2 tricks conservative).

---

## Ordering Recommendations

The final bid recommendation list is ordered by composite score (highest first). The ordering process:

1. **Filter**: Remove rejected bids (criteria failures, dead ends, structural issues)
2. **Score**: Compute composite score for each remaining candidate
3. **Penalize**: Apply guardrail penalties
4. **Rank**: Sort by final score (descending)
5. **Present**: Display with full transparency — all components visible

The user sees every factor that contributed to the ranking: par score, typicality, threat level, guardrail penalty, estimated tricks, and quick losers. Nothing is hidden.

### Tie-Breaking

When scores are close, the system implicitly favors:

- Bids with more matched deals (more statistical confidence)
- Bids with lower entropy (less ambiguous outcomes)
- Bids at lower levels (less risk, more information preserved)

---

## A Technical Discussion of the AI Model Path

The AI Model (Advanced) path is a **greedy best-first search** through the BT that builds a complete auction one bid at a time.

### Algorithm

```
1. Start at the current auction position
2. At each step:
   a. Get all next bids from BT (via CSR traversal)
   b. Filter by criteria match against pinned deal
   c. If 0 bids pass: try Pass (if permissive), else stop
   d. If 1 bid passes: take it (no scoring needed)
   e. If 2+ bids pass: score top-N via /bid-details, pick highest
3. Append chosen bid to auction, advance to next step
4. Stop when auction completes (3 trailing passes) or max steps reached
```

### Scoring in the Path

Each candidate in the path is scored with the same composite formula as the Advanced table, plus Bayesian shrinkage:

```
base_shrunk = (acting_sign × mean_par × N) / (N + 5)
score = base_shrunk + w_desc × desc_term − w_threat × threat_term − guard_penalty
```

The shrinkage ensures that bids with very few matching deals don't get outsized scores from noisy estimates.

### Performance

- **CSR traversal**: O(1) next-bid lookup (no scanning)
- **Bitmap criteria**: O(1) per criterion evaluation
- **Parallel scoring**: ThreadPoolExecutor with up to 10 workers
- **Typical auction**: 8–20 steps, 2–5 seconds total

---

## Interference and Competition

Bridge is a competitive game. The opponents bid too, and their bids convey information and consume bidding space.

### Opponent Threat Detection

Phase2a computes **threat metrics** per suit:

| Metric | Description |
|--------|-------------|
| `p_them_6plus` | Probability opponents have 6+ combined cards |
| `p_them_7plus` | Probability opponents have 7+ combined cards |
| `e_fit_them` | Expected combined suit length for opponents |
| `p_us_8plus` | Probability our side has 8+ card fit |

The maximum `p_them_6plus` across all suits becomes the `Threat6+%` column in the Advanced table. Higher threat means opponents are likely to compete or already have a playable contract.

### How Threats Affect Scoring

The threat term is **subtracted** from the composite score:

```
score -= w_threat × max(p_them_6plus)
```

This means bids in auctions where opponents have a strong fit are penalized — the system accounts for the risk that opponents will outbid us or that our contract may fail due to unfavorable distribution.

### Competitive Categories

Bids in competitive auctions are automatically categorized:

- `is_Competitive` — opponents are actively competing in auction
- `is_Direct` — immediately after an opponent's bid
- `is_Balancing` — bidding in the passout seat (preventing opponents from buying the contract cheaply)
- `is_Overcall` — bidding after an opponent's opening

### The Importance of Competing

Bridge axiom: **the side that wins the auction controls the outcome.** Even imperfect contracts often outscore defending against a makeable opponent contract. The system recognizes:

- Letting opponents play at the 2-level when your side has a fit is often a losing proposition
- Competing to the 3-level with a fit, even when you might go down, can be a winning strategy
- Preemptive bids (`is_Preempt`) consume opponents' bidding space, making it harder for them to find their best contract

---

## Sacrifice Bidding

A sacrifice is a deliberate overbid — contracting for a level you expect to fail, hoping the penalty is less than the opponents' score.

### When Sacrifices Make Sense

```
Opponent's game:     4H making = +620
Your sacrifice:      5C down 2 = −300 (not vulnerable)
Net gain from sacrifice: +320
```

### How the System Handles Sacrifices

The guardrail system detects sacrifice context:

1. Check if the top par contract belongs to the **opponents** (`par_is_opponents = True`)
2. If so, reduce overbid penalties by the sacrifice discount (default 70%)
3. This allows the system to recommend bids above par without excessive penalty

The sacrifice discount applies to:
- OVERBID_VS_PAR (check 1)
- TP_SHORTFALL (check 2)
- NEG_PAR_HIGH_LEVEL (check 3)
- TRICKS_SHORTFALL (check 5)

It does **not** apply to underbid checks or strain inefficiency — those are about missing opportunities, not about strategic over-extension.

### Risks of Sacrificing

A sacrifice looks attractive on paper — trade a small penalty for a large opponent score. In practice, sacrifices carry a cascade of risks that can turn an apparent gain into a disaster. The disciplined bidder must weigh each of these before competing further:

1. **The opponents can't make their contract.** This is the most common and most costly sacrifice error. The bidder assumes the opponents' game or slam is laydown, but in reality it would have gone down on normal defense. The sacrifice concedes a real penalty in exchange for "saving" against a contract that was already failing. The result is a score that is worse than both defending and letting the opponents play.

2. **The sacrifice pushes opponents into a makeable game or slam they would not have bid.** An ill-timed sacrifice can jolt the opponents out of a comfortable partscore or game and into a higher contract they had no intention of exploring. The sacrifice bid effectively revalues the opponents' hands for them — they discover a fit, a source of tricks, or extra values they would not have considered without the push. Instead of defending a partscore, you are now defending a game or slam.

3. **The sacrifice forces opponents into a riskier line of play that delivers extra tricks.** Paradoxically, a sacrifice can *improve* the opponents' result even when they do double and defend. The information revealed by the sacrifice bid — your distribution, your suit lengths, the location of your values — can guide declarer toward a line of play they would not otherwise have considered. A declarer who would have taken a routine losing finesse may now play for the drop, or find an endplay, or adopt a ruffing line that produces overtricks. The sacrifice, intended to create pressure, instead eliminates the opponents' uncertainty.

4. **Miscalculation of the number of undertricks.** The sacrifice calculation depends critically on estimating how many tricks you will lose. Going down two doubled not vulnerable costs 300 — a good save against a 620 game. Going down three costs 500 — now you have lost the exchange. Going down four costs 800 — a catastrophe. The margin between a profitable sacrifice and a ruinous one is often a single trick, and estimating trick-taking power in a competitive auction with imperfect information is inherently uncertain.

5. **The sacrifice draws a penalty double.** Not all sacrifices are accepted quietly. When the opponents have clarity about their defensive strength — when they can place their trump tricks, their aces, and their positional advantages — they will double. A doubled sacrifice escalates the penalty dramatically, and the vulnerability context can make it lethal. A sacrifice that assumed the opponents would bid on instead converts into a doubled set that scores worse than any other outcome.

6. **Partner was planning to double for a big set.** This is the cruelest irony in competitive bidding. Your partner, sitting behind the opponent with a stack of trump tricks and defensive values, was preparing to double the opponents' contract for a penalty that would have exceeded any score from your side's declaring. Your sacrifice bid pulls partner out of the penalty position and into a contract your side cannot make. Instead of collecting 500 or 800 on defense, your side is now going down 300 or more on offense. The sacrifice has turned a windfall into a loss — and partner, who cannot tell you about the planned double, is powerless to prevent it.

These risks are not edge cases; they arise routinely in competitive auctions. A data-driven model can estimate their probabilities by examining historical outcomes of sacrifice decisions across thousands of analogous deals, replacing table instinct with calibrated risk assessment.

---

## The Double Threat: Risk Assessment in Competitive Auctions

Every competitive bid carries a hidden question: **will the opponents double?** The answer to this question fundamentally alters the risk calculus of overbidding, sacrifice decisions, and competitive extensions. A bid that goes down undoubled costs relatively little; the same bid doubled can be catastrophic. Understanding when a double is likely — and when it is not — is one of the most underappreciated skills in bridge, and one where data-driven analysis can offer a decisive edge.

### When Opponents Lack Clarity

Not all competitive situations carry equal risk. When the opponents are uncertain about their combined strength — when the auction has been ambiguous, when neither defender has shown a clear picture of distribution or high-card location — the probability of a penalty double drops significantly. Defenders are reluctant to double when they cannot confidently place key cards, assess trump holdings, or predict trick sources. In these murky auctions, a bidder can stretch a level higher with considerably less downside. The expected loss from going down undoubled is modest, and the potential gain from pushing the opponents out of their comfort zone or stealing a partial is substantial.

This is the competitive bidder's opportunity: **when the opponents lack clarity, aggression is underpriced.** The risk of a double is low, and the reward for disrupting the opponents' communication is high.

### When Opponents Have Clarity

The calculus reverses sharply when the opponents have a clear picture. If the auction has revealed the bidder's approximate shape, strength, and suit quality — or if the defenders' own bidding has painted a precise picture of their combined assets — a penalty double becomes far more likely. Experienced defenders double when they can *place* their defensive tricks: when they know their trump holding will yield a trick, when they can see that their high cards are sitting over declarer's suit, when the auction has told them exactly where their partner's values are.

In these situations, overbidding carries a **heightened and quantifiable risk**. The bidder's dilemma is acute: the very bids that might steal the contract cheaply in a fog-of-war auction become invitations to disaster when the opponents have clarity.

### The Deeper Dangers of Overbidding

Drawing a penalty double is not even the worst outcome of an ill-judged competitive bid. Several more damaging consequences lurk:

- **Pushing opponents into a makeable game or slam they would not have bid.** An unnecessary competitive bid at the three- or four-level can jolt opponents out of a comfortable partscore and into a game they had no intention of exploring. The bid effectively does the opponents' work for them — it forces them to revalue their hands upward, and the resulting game or slam scores far more than the partscore they were content to play.

- **Revealing key cards and distributions.** Every bid leaks information. An overbid that shows extra shape or unexpected length in a side suit can awaken the opponents to a fit, a source of tricks, or a card placement they would not otherwise have deduced. The defenders may now find the killing lead, or declarer may adopt a line of play that only works because the overbid revealed the critical distributional clue. Information, once given, cannot be taken back.

- **Forcing opponents into a riskier but winning line of play.** Paradoxically, an overbid can *improve* the opponents' result by pushing them into a contract or play strategy that, while superficially riskier, turns out to succeed precisely because the bid clarified the position. A defender who would have passively cashed out now has the information to try an endplay. A declarer who would have taken a losing finesse now knows to play for the drop. The overbid, intended to create pressure, instead eliminates the opponents' uncertainty and guides them toward the winning action.

### Modeling Double Likelihood

For an AI system, assessing the probability of a penalty double is a concrete, modelable problem. The relevant signals include:

- **Defensive trick concentration.** Do the opponents hold enough sure tricks (aces, kings over declared suits, trump tricks) to warrant a double?
- **Auction transparency.** How much has the auction revealed about each hand? Auctions with many descriptive bids create clarity; auctions dominated by preempts and competitive raises create fog.
- **Vulnerability.** The scoring impact of a doubled contract varies dramatically with vulnerability. A vulnerable doubled undertrick is far more expensive, making opponents more eager to double and bidders more cautious about stretching.
- **Level of the contract.** Doubles at the two-level are rare; doubles at the four- and five-level are common. The higher the level, the more the opponents are forced into a double-or-let-them-play decision.
- **Trump quality signals.** If the opponents' bidding suggests they hold trump tricks (e.g., a defender who has shown length in the trump suit), the double probability rises sharply.

An AI model with access to historical auction data and double-dummy outcomes can estimate these probabilities empirically — not as rough heuristics, but as calibrated likelihoods conditioned on the full auction context. This transforms the bidder's dilemma from an exercise in table feel into a quantitative risk assessment: **what is the expected cost of this bid, weighted by the probability of being doubled, versus the expected gain from competing successfully?**

The best competitive bidders have always made these calculations intuitively. A data-driven model can make them explicitly — and more accurately.

---

## Information and Uncertainty

### Phase2a: Auction-Conditioned Posteriors

The Phase2a system answers: **"Given the auction so far, what do we know about each hand?"**

For each role (SELF, PARTNER, LHO, RHO), it computes:

- **HCP histogram** (0–37): Distribution of possible HCP holdings
- **Total Points histogram** (0–40): HCP + distribution points
- **Suit length histograms** (0–13 per suit): How long each suit could be
- **Fit histograms** (0–26 per suit): Combined partnership suit lengths

These are computed from the subset of historical deals that match the current auction, rotated to the correct dealer perspective.

### Range Percentiles

When a pinned deal is selected, the system can compute **where the actual hand falls** within the Phase2a distribution:

- HCP percentile: "Your 14 HCP is at the 65th percentile for this bid"
- Suit length percentiles: "Your 5 spades is at the 80th percentile"

This measures **typicality** — how representative the pinned hand is for this bid. Atypical hands (extreme percentiles) suggest the bid may not be the best description.

### Entropy and Ambiguity

**Contract entropy** quantifies how uncertain the outcome is:

- Low entropy (< 1 nat): One dominant par contract → clear bid quality signal
- High entropy (> 2 nats): Many possible par contracts → uncertain which is "right"

High-entropy bids are inherently harder to evaluate. The EEO utility formula penalizes entropy:

```
utility = mean_par − λ × tail_risk − μ × entropy
```

Where λ=0.5 and μ=0.25 by default.

### Tail Risk

`tail_risk_mean_neg` measures the **average magnitude of negative outcomes**. A bid might have a good mean par score but terrible worst cases. Tail risk captures this downside.

---

## A Technical Discussion of the AI Bidding Pipeline

Here is the complete flow from a deal being pinned to recommendations appearing:

```
1. DEAL SELECTION
   User pins a deal → Hand strings (Hand_N, Hand_E, Hand_S, Hand_W) loaded
   Dealer, vulnerability established

2. AUCTION INPUT
   User enters or builds an auction (e.g., "1C-P-1H-P")
   Acting seat computed: (dealer_index + auction_length) % 4

3. BT TRAVERSAL
   Walk the CSR index following the auction tokens
   Arrive at the current bt_index node

4. NEXT BIDS ENUMERATION
   Get all children of current node via CSR lookup
   Each child = a candidate bid with its bt_index

5. CRITERIA LOADING
   Load Agg_Expr_Seat_N for the acting seat (on-demand from Parquet)
   Load criteria bitmaps for evaluation

6. CRITERIA EVALUATION
   For each candidate bid:
     Evaluate all criteria against the pinned deal
     Mark as Valid (all pass) or Wrong (any fail)
   Filter to passing bids only (+ Pass if permissive)

7. BID DETAILS
   For each passing bid, call /bid-details:
     a. Find matched deals (same auction + bid in BT)
     b. Compute par score statistics (mean, median, std, percentiles)
     c. Compute par contract distribution (topk, entropy)
     d. Compute Phase2a posteriors (roles, fit, threats)
     e. Compute range percentiles (if pinned deal)

8. TRICK ESTIMATION
   For each bid, using the acting player's visible hand + Phase2a partner posteriors:
     a. Parse bid strain
     b. Call estimate_partnership_tricks() → EstTricks
     c. Call estimate_quick_losers() → QLosers

9. GUARDRAIL EVALUATION
   For each bid, compute guardrail penalty:
     a. Check OVERBID_VS_PAR (bid level vs par level)
     b. Check TP_SHORTFALL (combined TP vs standard minimum)
     c. Check NEG_PAR_HIGH_LEVEL (negative acting-par at 4+)
     d. Check STRAIN_INEFFICIENCY (5m vs 3NT)
     e. Check TRICKS_SHORTFALL (est_tricks vs required)
     f. Check UNDERBID_VS_PAR (bid below par we own)
     g. Check TP_SURPLUS_UNDERBID (TP above threshold for higher level)
     Apply sacrifice discount if par belongs to opponents

10. COMPOSITE SCORING
    score = acting_sign × mean_par
          + w_desc × (typicality − 0.5)
          − w_threat × max(p_them_6plus)
          − w_guard × total_guardrail_penalty

11. RANKING AND DISPLAY
    Sort candidates by score (descending)
    Display in Advanced table with all evidence columns:
      Score, Guard, GuardWhy, ParMean, EstTricks, QLosers,
      SelfQT, SelfTP, PtnrTP, TopPar, Threat6+%, FitUs, ...
```

This pipeline ensures every recommendation is:
- **Grounded** in historical evidence (matched deals)
- **Validated** against bridge fundamentals (guardrails)
- **Transparent** in its reasoning (all factors visible)
- **Tunable** by the user (weight sliders for every component)

---

## Introducing Par Bidding

Traditional bidding theory teaches players to describe their hands — showing point count, suit length, and shape — and to follow system agreements that guide the partnership toward a reasonable contract. For over a century, the implicit goal of bidding has been **hand description**: tell partner what you have, and trust that accurate mutual disclosure will lead to the right contract. Conventions, treatments, and bidding systems are all built on this premise.

**Par Bidding** challenges this assumption at a fundamental level.

In the author's view, AI has revealed Par Bidding to be the equivalent of AlphaGo's **"Move 37"** in bridge: an unconventional, initially counterintuitive solution to optimizing the bidding process that emerges only when you optimize directly for outcomes (score) rather than for convention purity or "classic" hand-description aesthetics.

Par Bidding reframes the goal of the auction. Instead of asking "How do I describe my hand?", the par bidder asks: **"What contract maximizes my side's expected score on this deal?"** The distinction is profound. Hand description is a *means* — par score optimization is the *end*. When these two objectives align, traditional methods work well. But they diverge more often than the literature acknowledges, and it is precisely in those gaps that par bidding reveals its power.

Consider the implications:

- **Bidding is not about truth-telling — it is about score maximization.** A bid that "misdescribes" the hand but steers the auction toward the par contract is, by definition, a better bid than one that faithfully shows shape and strength but lands in an inferior spot. Par bidding makes this trade-off explicit and measurable.

- **Conventions can be evaluated empirically.** Rather than debating whether a convention is "good" based on theoretical elegance or anecdotal experience, par bidding provides a concrete metric: does adopting this convention increase the frequency of reaching par contracts? If not, the convention is overhead without payoff.

- **Competitive decisions become data-driven.** Should you compete to 3♠ or defend 3♥? Traditional advice offers rules of thumb (the Law of Total Tricks, the "5–3" guideline). Par bidding replaces these approximations with direct statistical evidence: across thousands of analogous deals, which action yields a better expected score?

- **Sacrifice and penalty decisions are grounded.** Par bidding naturally incorporates sacrifice analysis. When the opponents own the par contract, the question becomes whether a sacrifice bid improves the expected score — a question answerable through empirical data rather than table feel.

- **Underbidding is exposed as clearly as overbidding.** Traditional teaching emphasizes the danger of overbidding (going down in an ambitious contract), but par bidding reveals that underbidding — stopping short of a makeable game or slam — is an equally costly and far more common error. The par score provides a symmetric benchmark that penalizes timidity as much as recklessness.

Par bidding has the potential to profoundly shift how players perceive the goals of the auction. It moves the conversation from "Did I describe my hand correctly?" to "Did we reach the best contract?" — a question that is ultimately more honest, more measurable, and more aligned with why we keep score in the first place. For students of the game, par bidding offers a clearer learning target: not memorizing more conventions, but developing the judgment to navigate toward optimal outcomes. For AI systems, par bidding provides an unambiguous objective function: maximize expected par score across all deals.

### Race to Par: Clarity of Purpose

Perhaps the most important benefit of par bidding is the **clarity** it brings to the goal of the auction itself.

In traditional bidding, the objective is vague: make the "best bid." But what does "best" mean? Best according to which textbook? Best for hand description? Best for system compliance? Best for partnership confidence? Generations of players have been taught that the "best bid" is the one that most accurately describes the hand — the one that follows system agreements, maintains constructive dialogue with partner, and adheres to the conventions on the card. This framing leaves enormous ambiguity about what the auction is actually trying to achieve.

Par bidding eliminates that ambiguity. The "best bid" is the one that leads your side to recognize the par score — ideally **before the opponents can foresee it**. The goal is not to describe your hand faithfully; the goal is to reach the optimal contract first. Every bid is evaluated not by whether it is "correct" in the textbook sense, but by whether it advances the partnership toward the par result faster than the opponents can react.

Par bidding redefines the obligation of each seat's bid. In traditional theory, each player's duty is to make the "classic" bid — the one that best describes the hand within the partnership's system agreements. In par bidding, the duty is different: make the bid that moves your partnership toward an **accurate understanding of the par score** while actively **depriving the opponents of the same knowledge**. Every call in the auction serves this dual purpose — illuminate the par for your side, obscure it for theirs. A bid that perfectly describes your hand but gives the opponents equal clarity has failed half its job.

This is a profound shift in bidding style. The par bidder no longer prioritizes classic bids — the bids that textbooks endorse, that conventions prescribe, that partners expect. Instead, the par bidder selects from a wide range of bids that traditional theory would label "wrong" — off-shape overcalls, light openings, aggressive preempts, unexpected jumps, unusual notrump calls — with a single unifying criterion: **which bid gets us to par first?**

Consider what this means in practice:

- A bid that "misdescribes" the hand by a point or two but lands the partnership in the par contract on the next round is **superior** to a textbook-perfect bid that leads to a lengthy, uncertain auction the opponents can exploit.
- A preemptive jump that violates the "rule of two and three" but forces the opponents to guess at the four-level — while your side already knows the par — is not a wild gamble. It is a **strategic investment** in information asymmetry.
- A "wrong" response that skips a convention but points directly toward the par strain is not a system violation. It is a **shortcut to the optimal outcome**.

The traditional framework treats these bids as errors to be corrected. Par bidding treats them as tools to be deployed. The question is never "Is this bid correct?" — the question is "Does this bid get us to par before the opponents can adjust?"

This first-to-par mentality transforms competitive auctions most dramatically. In contested sequences, both sides are racing to identify and secure their best contract. The side that recognizes the par score first — and bids accordingly — gains a decisive advantage. The opponents are left responding to a fait accompli rather than conducting their own orderly investigation. Par bidding weaponizes this asymmetry: it selects bids specifically for their ability to clarify the position for your side while obscuring it for theirs.

Effective par bidding requires a prerequisite skill that is often overlooked: the ability to **calculate contract scores at the table**. A par bidder must be able to quickly compute what a given contract scores when it makes, what the penalty is when it goes down (doubled or undoubled, vulnerable or not), and how those numbers compare across competing contracts. Without this skill, the par bidder cannot evaluate whether a sacrifice is profitable, whether pushing to game gains or loses in expectation, or whether a competitive extension is worth the risk. This is not exotic knowledge — it is an ingrained skill in advanced intermediate players, who routinely perform these calculations during competitive and slam auctions. But for developing players, it represents a concrete and teachable competency that par bidding elevates from "nice to have" to essential.

The marriage of par-based evaluation with large-scale deal data may represent the most significant advance in bidding theory since the introduction of point count itself.

---

## Future Directions

The work described in this document is the beginning of a longer journey. Several frontiers remain:

- **Superhuman bidding models.** The current system uses structured inference over historical data. Future iterations may incorporate reinforcement learning, self-play, or hybrid neural-symbolic architectures that learn bidding strategies surpassing any human system.

- **Par bidding as a teaching tool.** Presenting players with par-optimal auction paths alongside their actual auctions — showing where and why they diverged — could accelerate skill development far beyond what traditional post-mortem analysis offers.

- **Convention discovery.** Rather than encoding human-designed conventions, a sufficiently powerful model might *discover* novel bidding agreements that outperform existing ones — agreements no human has considered because they violate conventional wisdom but optimize par outcomes.

- **Integrated bidding and play.** Bidding and play are currently modeled separately, but they are deeply interdependent. A bid that is "wrong" in isolation may be correct when the bidder's card-play skill (or the opponent's weakness) is factored in. Fully integrated models remain a grand challenge.

- **Open-source AI for bridge.** The strongest card-play engines today are closed-source. An open, transparent, community-driven AI — one whose reasoning can be inspected, critiqued, and improved by players and researchers alike — would benefit the entire bridge community and accelerate progress toward solving the game.

Bridge has resisted artificial intelligence longer than any other major game. That resistance is not a sign of impossibility — it is a measure of the game's depth. The tools, data, and computational resources to crack this problem are now within reach. The question is no longer *whether* AI will transform bridge, but *how profoundly*.
