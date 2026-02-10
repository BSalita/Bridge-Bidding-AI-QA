# Bidding AI Q&A — for players

**Status**: Draft for public comment (2026-02-02)  
**Audience**: Bridge players (no coding required)

This document contains player-facing “Q&A style” interactions with a bidding assistant. The goal is to pressure-test **what questions matter**, **what a high-quality answer looks like**, and **what should be shown vs hidden** during bidding.

## What feedback we want

- **Correctness**: Are the explanations directionally right / bridge-sensible?
- **Usefulness**: Would this help a strong player make a better decision or understand a decision?
- **Tone**: Should it be more direct, less verbose, more table-like?
- **Missing questions**: What Q&A types are we missing (common expert questions)?
- **Numbers**: Which numbers are essential vs distracting?
- **Failure modes**: Where would this mislead, overfit, or encourage bad habits?

## Scope / non-goals

- These examples focus on **bidding-time explanations**, not cardplay.
- The assistant should be **faithful** to whatever evidence it has; it should not invent “reasons”.
- When the system cannot know something from its inputs, it should say **unknown** and state what would be needed.

## Glossary (minimal)

- **Auction**: the bidding sequence so far.
- **Seat / direction**: N/E/S/W.
- **HCP**: high-card points.
- **Posterior**: a probability distribution over unknown quantities (e.g., partner HCP) conditioned on the auction.
- **Counterfactual**: “why not bid X?” comparing the chosen bid to an alternative.
- **Par**: double-dummy optimal result (score/contract) assuming perfect information.

## Example Prompts

- [Q1: Why wasn't the hand opened 2♥?](#q1)
- [Q2: How many points does E have?](#q2)
- [Q3: Estimated par score and par contracts (by seat perspective)](#q3)
- [Q4: How many tricks do you think you can take?](#q4)
- [Q5: Show a tricks grid by suit (per seat’s world view)](#q5)
- [Q6: Estimate suit lengths (per seat’s world view)](#q6)
- [Q7: If I declare 3NT, what is the expected opening lead?](#q7)
- [Q8: Lead sensitivity (best vs worst vs expected)](#q8)
- [Q9: How has RHO’s bid changed my world view?](#q9)
- [Q10: What are the top 5 expected auctions?](#q10)
- [Q11: What has surprised you in the auction?](#q11)

<a id="q1"></a>
### Q1 (prompt): "Why wasn't the hand opened 2♥?"

**AI speak**: At the opening decision, assuming **2♥ = weak two** (roughly 5–10 HCP and 6+ hearts in this context), explain why **2♥** was not chosen for the hand `♠Kx ♥AQxxxx ♦Kxx ♣Qx`. List the specific requirement(s) that failed, or if it qualifies, give the top reason **1♥** is preferred.

**What a good answer should do**:

- Identify the **decision point** (opening bid).
- State whether the hand **qualifies** for the bid, and if not, which requirement(s) fail.
- If it *does* qualify, explain **why another bid was preferred** (what metric/risk dominates).
- Be explicit about **system assumptions** (e.g., what 2♥ means in this context).

**Example answer (illustrative, player-facing)**:

For most meanings of an opening 2♥ as a “weak two”, the hand is **too strong**.

- A weak 2♥ typically shows roughly **5–10 HCP** and a 6-card suit.
- This hand has about **14 HCP** with 6 hearts, so opening **1♥** is the normal action to show opening strength and keep game exploration available.

<a id="q2"></a>
### Q2 (prompt): "How many points does E have?"

**AI speak**: Using the auction so far (and no access to East’s hand), estimate **East’s HCP** as a distribution: give a center (mean/median), a credible interval (e.g., 90%), and 1–2 auction facts driving the estimate.

**What a good answer should do**:

- Clarify **whose perspective** (are we estimating from the auction only? do we have a pinned hand?).
- Provide a **range** and a **center** (mean/median) rather than a single number.
- Explain *why* the range is what it is (which auction actions constrain it).
- Avoid over-precision.

**Example answer (illustrative, player-facing)**:

From the auction alone, East looks like a **lower-to-mid range** hand.

- Estimate: about **8 HCP on average**, with a **wide range** (roughly **4–14 HCP**).
- Why the range is wide: the auction constraints usually cap extremes, but still allow multiple hand types.

<a id="q3"></a>
### Q3 (prompt): "What are the estimated par score and par contracts from each seat’s perspective?"

**AI speak**: For the given auction (and any pinned hand if provided), report **estimated par score** and the **top 3 par contracts with probabilities** from each seat’s perspective (N/E/S/W). Keep it compact; emphasize what differs between NS and EW views.

**What a good answer should do**:

- Say explicitly that different seats have different information states, so estimates differ.
- Present **top contracts + probabilities** (not a long list).
- Compare **NS vs EW** takeaways in plain language.

**Example answer (illustrative, player-facing)**:

Seats can legitimately disagree because they condition on different information. A compact summary might look like:

- **NS side**: expects something like **+140** on average, with the most likely contract around **3♠ making**.
- **EW side**: sees the same outcome as about **−110**, and may consider a club sacrifice depending on vulnerability and fit.

Top “par-contract” candidates (illustrative) might include **3♠=**, **4♠=**, or an EW club contract that goes down a trick.

<a id="q4"></a>
### Q4 (prompt) — “How many tricks do you think you can take?”

**AI speak**: Given the auction so far and a specified **perspective seat** (whose “world view” to use), estimate the **expected number of tricks** available for a chosen contract context (declarer + strain + optional level). Return a range/distribution (not just one number).

**What a good answer should do**:

- Specify **whose world view** is being used (which seat’s information state).
- Return a **distribution or range**, not only one number (e.g., “most likely 8–9 tricks”).
- Clarify **strain context** (no-trump vs a suit contract; “in which suit?”).
- If the auction doesn’t imply a strain yet, ask/assume a default (or present by strain).

**How the system answers (high-level)**:

- **Pick the perspective (“world view”)**: the seat whose information we condition on (auction so far, plus a pinned hand if the asker is one of our seats).
- **Build a reference set of similar deals** consistent with that world view (matched deals).
- **Aggregate trick outcomes** over that reference set (by strain/contract), returning a range/distribution rather than a single number.

<a id="q5"></a>
### Q5 (prompt) — “Show a tricks grid by suit (per seat’s world view)”

**AI speak**: For a specified **perspective seat**, show a **declarer × strain** grid of trick estimates: rows N/E/S/W, columns ♣♦♥♠NT. Each cell should be expected tricks (or expected + a small uncertainty summary).

**What a good answer should do**:

- Present a compact **4×5 table** (declarer N/E/S/W × strain ♣♦♥♠NT).
- Label clearly whether values are **expected tricks**, **most likely**, or **P(tricks ≥ k)**.
- Include a short “why” summary: what auction constraints are driving key cells.
- Flag **high-uncertainty cells** (wide distributions) rather than over-precise numbers.

**How the system answers (high-level)**:

- For each perspective seat (N/E/S/W), compute its matched-deals reference set.
- For each declarer and each strain (♣♦♥♠NT), aggregate expected tricks (or a small distribution summary).
- Present results as a compact table and highlight cells with high uncertainty.

<a id="q6"></a>
### Q6 (prompt) — “Estimate suit lengths by seat’s world view”

**AI speak**: For a specified **perspective seat**, estimate each direction’s **suit length distributions** (S/H/D/C). Return compact ranges (e.g., 90% intervals) and highlight any hard auction-implied constraints.

**What a good answer should do**:

- Provide suit-length **ranges** (or small histograms) per direction: e.g., “E spades: 2–4 (mode 3)”.
- Explain the **auction-derived constraints** (fit shown, splinters, preempts, etc.).
- Distinguish between **hard constraints** vs **probabilistic tendencies**.

**How the system answers (high-level)**:

- Choose the perspective seat (who is “thinking”).
- Use its matched-deals reference set to estimate each direction’s suit-length distributions.
- Return ranges (e.g., “E spades 2–4, mode 3”) or small histograms; separate hard constraints from soft tendencies.

<a id="q7"></a>
### Q7 (prompt) — “If I declare 3NT, what is the expected opening lead?”

**AI speak**: Assuming a **3NT** contract (specify declarer), predict the **opening lead distribution from LHO’s perspective**: top 3 lead suits (optionally top cards) with probabilities and a brief rationale from the auction.

**What a good answer should do**:

- Output top lead candidates with **probabilities** (e.g., top-3 suits, optionally top cards).
- State what information is used: auction-only vs known system tendencies vs any lead model.
- Say whether this is from **LHO’s perspective** (the actual leader’s world view).
- Include a short “why”: unbid suits, partner’s bid suit, lead-directing cues, etc.

**How the system answers (high-level)**:

- Condition on the auction (and pinned hand if available) to produce a matched-deals reference set.
- From the actual leader’s perspective (LHO), estimate lead tendencies using either:
  - **Empirical lead frequencies** (if opening-lead data exists), or
  - **Double-dummy lead evaluation** on a bounded sample of matched deals to infer which leads defend best most often.
- Return a probability-ranked list of lead candidates (usually by suit, optionally by card).

<a id="q8"></a>
### Q8 (prompt) — “Lead sensitivity: best vs worst vs expected lead”

**AI speak**: For **3NT** (specify declarer/leader), quantify **lead sensitivity**: expected tricks under (a) expected lead distribution, (b) best-defense lead, and (c) worst-defense lead. Report the trick deltas between (b) vs (a) and (c) vs (a).

**What a good answer should do**:

- Define “damaging” (for declarer): fewer tricks / worse score.
- Provide a small summary like: **expected lead** vs **best defense lead** vs **worst defense lead**, with trick deltas.
- Include uncertainty bands if the lead model is uncertain.
- Give a short actionable takeaway: “Contract hinges on lead choice; consider safety line / avoid NT / upgrade/downgrade.”

**How the system answers (high-level)**:

- Using the same lead engine as Q7, evaluate a bounded set of plausible opening leads on matched deals.
- Compute three summaries:
  - **Expected lead**: average outcome under the lead distribution.
  - **Best defense lead**: outcome under the lead that hurts declarer most.
  - **Worst defense lead**: outcome under the lead that helps declarer most.
- Report trick deltas (and optionally score deltas) plus a “lead sensitivity” indicator.

<a id="q9"></a>
### Q9 (prompt) — “How has RHO’s bid changed my world view?”

**AI speak**: Compare my beliefs **before vs after RHO’s last call**: list the top belief shifts (partner strength/shape, fits/strain) and the top outcome shifts (expected tricks, game probability, par/EV if available). Attribute changes specifically to RHO’s call.

**What a good answer should do**:

- Compare **before vs after**: show the top 2–3 changed beliefs (e.g., partner HCP, fit, strain).
- Show how that translates into **contract outcome changes** (e.g., +ΔP(game), +ΔEV, +Δpar).
- Attribute changes to the **single action** (RHO’s call), not the whole auction.

**How the system answers (high-level)**:

- Compute a “before” world view from the auction prefix (just before RHO acted).
- Compute an “after” world view from the auction including RHO’s call.
- Compare the two and report:
  - the biggest shifts in beliefs (partner strength/shape, fits, strain),
  - and how those shifts change contract expectations (e.g., game chances, expected tricks/score).

<a id="q10"></a>
### Q10 (prompt) — "What are the top 5 expected auctions?"

**AI speak**: Given the auction prefix so far (and any pinned hand if provided), list the **top 5 most likely full auctions** (completed auctions ending in three passes). For each, include its probability and the implied final contract (level/strain/declarer).

**What a good answer should do**:

- Clearly state the conditioning context (auction prefix + perspective seat if relevant).
- Return only the **top 5** with probabilities that sum to ~1 over the returned set (or explicitly say they are “top-5 of many”).
- Include the implied final contract for each line.
- Keep it compact and readable (one line per auction).

**How the system answers (high-level)**:

- Enumerate plausible continuations from the current BT node (using CSR traversal / next-bid indices).
- Score/weight continuations using historical frequencies (and any model rules if enabled).
- Complete to full auctions (append passes as needed) and normalize probabilities.

<a id="q11"></a>
### Q11 (prompt) — “What has surprised you in the auction?”

**AI speak**: Identify the 1–3 most **surprising** calls in the auction (lowest model probability at the time). For each, provide the estimated probability and what it changed about the current contract expectations.

**What a good answer should do**:

- Define “surprise” as **low-probability events under the model** (not vibes).
- List 1–3 surprising calls with their estimated probability and “what it implies now”.
- Offer the most likely explanations (e.g., different system meaning, psych, unusual shape) while being explicit about uncertainty.

**How the system answers (high-level)**:

- Define “surprise” as a **low-probability call under the model** at the time it was made.
- For each call, estimate \(P(\text{call} \mid \text{auction prefix})\) using historical/BT frequencies.
- Report the most surprising action(s) and then summarize what each one implies now (what beliefs shifted).

<a id="q11"></a>
### Q12 (prompt) — “Should I double this contract for penalties?”

**AI speak**: Look at the possible worlds compatible with the bidding so far. Evaluate the probability of the contract making; evaluate the expected gain or loss from doubling. Include in your considerations the possibility that the opponents redouble or retreat to a safer contract. 

**What a good answer should do**:

- Return a **distribution or range**, not only one number (e.g., “most likely 8–9 tricks”).
- Return a **probable reactione**, whether the opponents will pass, redouble or try to escape.
- Return **expected score** for each of opponents' options (pass, redouble or escape).
- Return **possible escape bids and their scores** for each of opponents' possible escape bids.
- Consider the form of scoring

**Example answer (illustrative, player-facing)**:

If you double the contract, and the opponents leave the double in, they will probably go down two for a score of -500 (a probability of 80%); go down one for a score of -200 (a probability of 10%) or make their contract for a score of 890 (with a probability of 10%). 
Your expectation is therefore +361. The best alternative strain for the opponents is 4NT, which goes down three. Rational opponents would therefore not try to escape.

## How to comment

- Preferred: open a GitHub **Discussion** (link here): `(add link)`
- Alternative: open a GitHub **Issue** labeled `public-feedback` (link here): `(add link)`

## Implementation notes

Technical details and pseudocode are in `docs/BIDDING_AI_QA_FOR_CODERS.md`.

