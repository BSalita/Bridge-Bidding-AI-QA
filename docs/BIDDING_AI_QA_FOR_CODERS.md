# Bidding AI Q&A — for coders (implementation notes)

This file is **not** intended for bridge player feedback. It exists to keep implementation/pseudocode separate from the public-facing player document (`docs/BIDDING_AI_QA_FOR_PLAYERS.md`).

## Source material (pseudocode and example payloads)

Below is the original extracted content (kept largely as-is).

---

## Examples

- [Q1: Why wasn't the hand opened 2♥?](#q1)
- [Q2: How many points does E have?](#q2)
- [Q3: Estimated par score and par contracts (by seat perspective)](#q3)
- [Q4: How many tricks does a seat think it can take?](#q4)
- [Q5: Show a tricks grid (by declarer × strain), per seat’s world view](#q5)
- [Q6: Estimate suit lengths for each direction, per seat’s world view](#q6)
- [Q7: If I declare 3NT, what is the expected opening lead?](#q7)
- [Q8: How lead-sensitive is 3NT? (best vs worst vs expected lead)](#q8)
- [Q9: How did RHO’s call change my world view and contract expectations?](#q9)
- [Q10: What are the top 5 expected auctions?](#q10)
- [Q11: What has surprised you in the auction?](#q11)

<a id="q1"></a>
### Q1 (prompt): "Why wasn't the hand opened 2♥?"

**AI speak**: At the opening decision, assuming **2♥ = weak two** (roughly 5–10 HCP and 6+ hearts in this context), explain why **2♥** was not chosen for the hand `♠Kx ♥AQxxxx ♦Kxx ♣Qx`. List the specific requirement(s) that failed, or if it qualifies, give the top reason **1♥** is preferred.

This is a **counterfactual explanation** question. The system must:

1. Identify the decision point (opening bid)
2. Retrieve the actual bid chosen and its criteria
3. Explain why 2♥ was not selected

#### Implementation

```python
def explain_why_not_bid(hand, auction_so_far, candidate_bid, actual_bid):
    """
    Explain why candidate_bid was not chosen over actual_bid.
    """
    response = {
        "question": f"Why wasn't the hand opened {candidate_bid}?",
        "hand": format_hand(hand),
        "actual_bid": actual_bid,
        "candidate_bid": candidate_bid,
    }

    # Get criteria for candidate bid
    candidate_criteria = get_bid_criteria(candidate_bid)

    # Check each criterion against the hand
    failures = []
    for criterion in candidate_criteria:
        if not criterion.matches(hand):
            failures.append({
                "criterion": criterion.name,
                "requirement": criterion.description,
                "hand_value": criterion.extract(hand),
                "required_value": criterion.threshold,
            })

    if failures:
        response["reason"] = "Hand does not meet the following requirements for " + candidate_bid
        response["failed_criteria"] = failures
    else:
        # Hand met criteria but another bid was preferred
        response["reason"] = f"Hand qualifies for {candidate_bid}, but {actual_bid} was preferred"
        response["preference_explanation"] = compare_bid_utilities(hand, candidate_bid, actual_bid)

    return response
```

#### Example response

```json
{
    "question": "Why wasn't the hand opened 2♥?",
    "hand": "♠Kx ♥AQxxxx ♦Kxx ♣Qx",
    "actual_bid": "1♥",
    "candidate_bid": "2♥",
    "reason": "Hand does not meet the following requirements for 2♥",
    "failed_criteria": [
        {
            "criterion": "HCP range",
            "requirement": "5-10 HCP for weak two",
            "hand_value": 14,
            "required_value": "5-10"
        }
    ],
    "explanation_text": "The hand has 14 HCP, which exceeds the 5-10 HCP range for a weak two-bid. With 14 HCP and 6 hearts, the hand should be opened 1♥ to show opening strength."
}
```

<a id="q2"></a>
### Q2 (prompt): "How many points does E have?"

**AI speak**: Using the auction so far (and no access to East’s hand), estimate **East’s HCP** as a distribution: give a center (mean/median), a credible interval (e.g., 90%), and 1–2 auction facts driving the estimate.

This is a **posterior inference** question. The system must:

1. Identify the seat (East)
2. Retrieve all inferences about that seat from the auction
3. Present the HCP distribution

#### Implementation

```python
def infer_seat_hcp(seat, auction, pinned_hand=None):
    """
    Return the posterior HCP distribution for a seat given the auction.
    """
    # Get matched deals for this auction
    matched = get_matched_deals(auction)

    # Extract HCP values for the target seat
    seat_hcp_values = matched[f'{seat}_hcp'].values

    # Compute distribution
    hcp_counts = np.bincount(seat_hcp_values, minlength=38)
    hcp_probs = hcp_counts / hcp_counts.sum()

    # Summary statistics
    mean_hcp = np.average(range(38), weights=hcp_probs)
    std_hcp = np.sqrt(np.average((np.arange(38) - mean_hcp)**2, weights=hcp_probs))

    # Credible interval
    cumsum = np.cumsum(hcp_probs)
    lower_5 = np.searchsorted(cumsum, 0.05)
    upper_95 = np.searchsorted(cumsum, 0.95)

    return {
        "seat": seat,
        "mean_hcp": round(mean_hcp, 1),
        "std_hcp": round(std_hcp, 1),
        "range_90_pct": f"{lower_5}-{upper_95}",
        "distribution": {i: round(p, 3) for i, p in enumerate(hcp_probs) if p > 0.001},
        "explanation_text": f"Based on the auction, {seat} has approximately {round(mean_hcp, 1)} HCP (90% CI: {lower_5}-{upper_95})."
    }
```

#### Example response

```json
{
    "question": "How many points does E have?",
    "seat": "E",
    "mean_hcp": 8.3,
    "std_hcp": 3.2,
    "range_90_pct": "4-14",
    "distribution": {"4": 0.05, "5": 0.08, "6": 0.12, "7": 0.15, "8": 0.18, "9": 0.16, "10": 0.12, "11": 0.08, "12": 0.04, "13": 0.02},
    "explanation_text": "Based on the auction, East has approximately 8.3 HCP (90% CI: 4-14). East passed as dealer, limiting their hand to at most 11 HCP in most systems, then competed over our 1♠ with 2♣, suggesting 8-11 HCP with a club suit."
}
```

<a id="q3"></a>
### Q3 (prompt): "What are the estimated par score and par contracts from each seat's perspective?"

**AI speak**: For the given auction (and any pinned hand if provided), report **estimated par score** and the **top 3 par contracts with probabilities** from each seat’s perspective (N/E/S/W). Keep it compact; emphasize what differs between NS and EW views.

This is a **per-seat world view** question. Each seat has different information, leading to different par estimates.

#### Implementation

```python
def compute_per_seat_par_estimates(auction, pinned_deal=None):
    """
    Compute par score and contract estimates from each seat's perspective.

    Each seat knows:
    - Their own hand (if pinned_deal is provided and seat is ours)
    - The auction so far
    - The bidding system constraints

    Different seats have different posteriors and thus different par estimates.
    """
    results = {}

    for seat in ['N', 'E', 'S', 'W']:
        # Get matched deals from this seat's perspective
        if pinned_deal and seat in ['N', 'S']:  # Our side
            matched = get_matched_deals_with_pinned(auction, pinned_deal, seat)
        else:
            matched = get_matched_deals_opponent_view(auction, seat)

        # Compute par distribution
        par_scores = matched['Par_Score'].values
        par_contracts = matched['Par_Contracts'].values

        # Score statistics
        mean_par = np.mean(par_scores)
        std_par = np.std(par_scores)

        # Most likely contracts
        contract_counts = Counter(par_contracts)
        top_contracts = contract_counts.most_common(3)

        results[seat] = {
            "perspective": seat,
            "mean_par_score": round(mean_par, 0),
            "par_score_std": round(std_par, 0),
            "likely_par_contracts": [
                {"contract": c, "probability": round(n / len(par_contracts), 2)}
                for c, n in top_contracts
            ],
            "information_state": describe_seat_knowledge(seat, auction),
        }

    return {
        "question": "What are the estimated par scores from each seat's perspective?",
        "auction": format_auction(auction),
        "perspectives": results,
        "explanation_text": generate_perspective_comparison(results),
    }
```

#### Example response

```json
{
    "question": "What are the estimated par scores from each seat's perspective?",
    "auction": "1♠ - P - 2♠ - 3♣ - 3♠ - P - P - P",
    "perspectives": {
        "N": {
            "perspective": "N",
            "mean_par_score": 140,
            "par_score_std": 85,
            "likely_par_contracts": [
                {"contract": "3♠=", "probability": 0.45},
                {"contract": "4♠=", "probability": 0.25},
                {"contract": "3♠+1", "probability": 0.15}
            ],
            "information_state": "N knows their hand, partner's 6-9 HCP with 3+ spades, and E's club overcall"
        },
        "E": {
            "perspective": "E",
            "mean_par_score": -110,
            "par_score_std": 95,
            "likely_par_contracts": [
                {"contract": "3♠=", "probability": 0.35},
                {"contract": "4♣-1", "probability": 0.20},
                {"contract": "3♠-1", "probability": 0.18}
            ],
            "information_state": "E knows their club suit, partner passed, opponents have 8+ spades and 18-24 combined HCP"
        },
        "S": {
            "perspective": "S",
            "mean_par_score": 130,
            "par_score_std": 80,
            "likely_par_contracts": [
                {"contract": "3♠=", "probability": 0.42},
                {"contract": "4♠=", "probability": 0.28},
                {"contract": "3♠+1", "probability": 0.12}
            ],
            "information_state": "S knows their hand, partner's 12-21 HCP with 5+ spades, and E's club overcall"
        },
        "W": {
            "perspective": "W",
            "mean_par_score": -120,
            "par_score_std": 90,
            "likely_par_contracts": [
                {"contract": "3♠=", "probability": 0.40},
                {"contract": "3♠+1", "probability": 0.22},
                {"contract": "4♣-1", "probability": 0.15}
            ],
            "information_state": "W knows their hand, partner's 8-15 HCP with 5+ clubs, opponents have game-invitational values in spades"
        }
    },
    "explanation_text": "North-South expect to make 3♠ for +140 on average. East-West see 3♠ making for -110 from their perspective, with some chance that 4♣ doubled goes only -1. The key uncertainty is whether the ♠ finesse works and how the clubs split."
}
```

<a id="q4"></a>
### Q4 (prompt): "How many tricks does a seat think it can take?"

**AI speak**: Given the auction so far and a specified **perspective seat** (whose “world view” to use), estimate the **expected number of tricks** available for a chosen contract context (declarer + strain + optional level). Return a range/distribution (not just one number).

This is a **world-view trick estimate** question. The system must:

1. Choose a **perspective** (“world view”) seat (auction-only, or auction + pinned hand if applicable)
2. Produce a reference set of deals consistent with that perspective
3. Aggregate a trick-count distribution for the requested strain/contract

#### Implementation

```python
def worldview_tricks(
    perspective_seat: str,
    auction: str,
    contract_level: int | None,
    strain: str | None,          # "C","D","H","S","N" (N=NT)
    declarer: str | None,        # "N","E","S","W"
    pinned_hand: str | None = None,
    max_deals: int = 2000,
    seed: int | None = None,
):
    """
    Return trick-count estimates under a specified seat's "world view".

    High-level steps:
      1) Determine what information the perspective seat conditions on
         (auction-only, or auction + pinned hand if perspective seat has it).
      2) Build a matched-deals reference set consistent with that information.
      3) Aggregate DD trick outcomes for the requested declarer/strain/level.
    """
    worldview = build_world_view(perspective_seat, auction, pinned_hand=pinned_hand)
    matched = get_matched_deals(worldview, max_deals=max_deals, seed=seed)

    # If contract context missing, return a by-strain summary (C/D/H/S/N) to avoid guessing.
    if strain is None or declarer is None:
        return summarize_tricks_by_strain(matched, declarer=declarer)

    # Prefer precomputed DD trick columns if present; otherwise compute DD for sampled deals.
    tricks = extract_dd_tricks(matched, declarer=declarer, strain=strain, level=contract_level)
    return summarize_trick_distribution(tricks)
```

#### Example response

```json
{
  "question": "How many tricks does E think declarer can take in 3NT?",
  "perspective": "E",
  "auction": "1N - P - 3N - P - P - P",
  "contract": {"level": 3, "strain": "N", "declarer": "S"},
  "sample": {"matched_deals": 1840, "method": "matched-deals aggregation"},
  "tricks": {
    "mean": 8.6,
    "median": 9,
    "range_90_pct": "7–10",
    "p_ge_9": 0.58,
    "distribution": {"6": 0.03, "7": 0.14, "8": 0.25, "9": 0.31, "10": 0.20, "11": 0.07}
  },
  "notes": [
    "This is from East's world view (auction-conditioned; no access to declarer's full hand).",
    "If a pinned hand is provided for the asking seat, the distribution will usually tighten."
  ]
}
```

<a id="q5"></a>
### Q5 (prompt): "Show a tricks grid (by declarer × strain), per seat’s world view"

**AI speak**: For a specified **perspective seat**, show a **declarer × strain** grid of trick estimates: rows N/E/S/W, columns ♣♦♥♠NT. Each cell should be expected tricks (or expected + a small uncertainty summary).

This is a **matrix summary** question. The system must:

1. Build a world view (perspective seat)
2. Compute trick estimates for each declarer (N/E/S/W) and each strain (♣♦♥♠NT)
3. Present results compactly and mark uncertainty

#### Implementation

```python
def worldview_tricks_grid(
    perspective_seat: str,
    auction: str,
    pinned_hand: str | None = None,
    max_deals: int = 2000,
    seed: int | None = None,
):
    """
    Return a declarer×strain grid of expected tricks under a perspective seat's world view.
    Rows: declarer N/E/S/W
    Cols: strain C/D/H/S/N
    """
    worldview = build_world_view(perspective_seat, auction, pinned_hand=pinned_hand)
    matched = get_matched_deals(worldview, max_deals=max_deals, seed=seed)

    grid = {}
    for declarer in ["N", "E", "S", "W"]:
        grid[declarer] = {}
        for strain in ["C", "D", "H", "S", "N"]:
            tricks = extract_dd_tricks(matched, declarer=declarer, strain=strain, level=None)
            grid[declarer][strain] = summarize_trick_distribution(tricks)
    return grid
```

#### Example response

```json
{
  "question": "Show a tricks grid by suit (East world view)",
  "perspective": "E",
  "auction": "1N - P - 3N - P - P - P",
  "sample": {"matched_deals": 1840},
  "grid": {
    "N": {"C": {"mean": 8.1}, "D": {"mean": 7.6}, "H": {"mean": 8.4}, "S": {"mean": 7.8}, "N": {"mean": 7.9}},
    "E": {"C": {"mean": 7.0}, "D": {"mean": 7.3}, "H": {"mean": 6.5}, "S": {"mean": 7.2}, "N": {"mean": 6.8}},
    "S": {"C": {"mean": 8.0}, "D": {"mean": 7.5}, "H": {"mean": 8.3}, "S": {"mean": 7.7}, "N": {"mean": 8.6}},
    "W": {"C": {"mean": 7.1}, "D": {"mean": 7.4}, "H": {"mean": 6.6}, "S": {"mean": 7.3}, "N": {"mean": 6.9}}
  },
  "notes": [
    "Each cell is an aggregate over matched deals (auction-conditioned).",
    "In production, cells can include ranges/quantiles and uncertainty flags."
  ]
}
```

<a id="q6"></a>
### Q6 (prompt): "Estimate suit lengths for each direction, per seat’s world view"

**AI speak**: For a specified **perspective seat**, estimate each direction’s **suit length distributions** (S/H/D/C). Return compact ranges (e.g., 90% intervals) and highlight any hard auction-implied constraints.

This is a **shape posterior** question. The system must:

1. Choose perspective seat (world view)
2. Compute suit-length posteriors for all directions
3. Summarize as ranges or small histograms

#### Implementation

```python
def worldview_suit_lengths(
    perspective_seat: str,
    auction: str,
    pinned_hand: str | None = None,
    max_deals: int = 2000,
    seed: int | None = None,
):
    """
    Return suit-length distributions for each direction (N/E/S/W) under a perspective seat's world view.
    """
    worldview = build_world_view(perspective_seat, auction, pinned_hand=pinned_hand)
    matched = get_matched_deals(worldview, max_deals=max_deals, seed=seed)

    out = {}
    for direction in ["N", "E", "S", "W"]:
        out[direction] = {}
        for suit in ["S", "H", "D", "C"]:
            lengths = extract_suit_lengths(matched, direction=direction, suit=suit)
            out[direction][suit] = summarize_length_distribution(lengths)
    return out
```

#### Example response

```json
{
  "question": "Estimate suit lengths by East world view",
  "perspective": "E",
  "auction": "1♠ - P - 2♠ - 3♣ - 3♠ - P - P - P",
  "sample": {"matched_deals": 2200},
  "lengths": {
    "N": {"S": {"range_90_pct": "4–6"}, "H": {"range_90_pct": "2–4"}, "D": {"range_90_pct": "2–4"}, "C": {"range_90_pct": "1–3"}},
    "E": {"S": {"range_90_pct": "1–3"}, "H": {"range_90_pct": "2–4"}, "D": {"range_90_pct": "2–5"}, "C": {"range_90_pct": "4–6"}},
    "S": {"S": {"range_90_pct": "3–5"}, "H": {"range_90_pct": "2–4"}, "D": {"range_90_pct": "2–4"}, "C": {"range_90_pct": "1–3"}},
    "W": {"S": {"range_90_pct": "1–3"}, "H": {"range_90_pct": "2–5"}, "D": {"range_90_pct": "2–5"}, "C": {"range_90_pct": "3–5"}}
  }
}
```

<a id="q7"></a>
### Q7 (prompt): "If I declare 3NT, what is the expected opening lead?"

**AI speak**: Assuming a **3NT** contract (specify declarer), predict the **opening lead distribution from LHO’s perspective**: top 3 lead suits (optionally top cards) with probabilities and a brief rationale from the auction.

This is a **lead prediction** question. The system must:

1. Fix the contract context (3NT, declarer)
2. Use the actual leader’s perspective (LHO) to estimate likely leads
3. Return a probability-ranked list of lead candidates

#### Implementation

```python
def expected_opening_lead_3nt(
    auction: str,
    declarer: str,
    perspective_leader: str,          # typically LHO
    pinned_hand: str | None = None,
    max_deals: int = 1500,
    seed: int | None = None,
):
    """
    Return an opening-lead distribution for a 3NT contract.

    Two possible backends:
      A) empirical lead-frequency model (if lead logs exist)
      B) bounded DD lead evaluation (compute which leads defend best most often)
    """
    worldview = build_world_view(perspective_leader, auction, pinned_hand=pinned_hand)
    matched = get_matched_deals(worldview, max_deals=max_deals, seed=seed)

    if has_empirical_lead_model():
        return lead_model_predict(matched, contract={"level": 3, "strain": "N", "declarer": declarer})

    candidates = enumerate_plausible_opening_leads(matched, leader=perspective_leader, contract_level=3, strain="N")
    outcomes = evaluate_leads_dd(matched, contract_level=3, strain="N", declarer=declarer, leader=perspective_leader, leads=candidates)
    return summarize_lead_distribution(outcomes)
```

#### Example response

```json
{
  "question": "If I declare 3NT, what is the expected opening lead?",
  "auction": "1N - P - 3N - P - P - P",
  "contract": {"level": 3, "strain": "N", "declarer": "S"},
  "leader_perspective": "W",
  "lead_distribution": [
    {"suit": "♠", "p": 0.44},
    {"suit": "♦", "p": 0.28},
    {"suit": "♥", "p": 0.18},
    {"suit": "♣", "p": 0.10}
  ],
  "notes": ["Distribution is conditioned on the leader’s world view and the auction."]
}
```

<a id="q8"></a>
### Q8 (prompt): "How lead-sensitive is 3NT? (best vs worst vs expected lead)"

**AI speak**: For **3NT** (specify declarer/leader), quantify **lead sensitivity**: expected tricks under (a) expected lead distribution, (b) best-defense lead, and (c) worst-defense lead. Report the trick deltas between (b) vs (a) and (c) vs (a).

This is a **lead sensitivity** question. The system must:

1. Evaluate a set of plausible opening leads
2. Compute outcome differences between best-defense, worst-defense, and expected lead
3. Report trick deltas (and optionally score deltas)

#### Implementation

```python
def lead_sensitivity_3nt(
    auction: str,
    declarer: str,
    leader: str,
    pinned_hand: str | None = None,
    max_deals: int = 1500,
    seed: int | None = None,
):
    """
    Compare expected vs best-defense vs worst-defense opening leads for 3NT.
    """
    lead_dist = expected_opening_lead_3nt(
        auction=auction, declarer=declarer, perspective_leader=leader, pinned_hand=pinned_hand, max_deals=max_deals, seed=seed
    )
    matched = get_matched_deals(build_world_view(leader, auction, pinned_hand=pinned_hand), max_deals=max_deals, seed=seed)
    candidates = enumerate_plausible_opening_leads(matched, leader=leader, contract_level=3, strain="N")
    outcomes = evaluate_leads_dd(matched, contract_level=3, strain="N", declarer=declarer, leader=leader, leads=candidates)

    expected = expected_outcome_under_lead_distribution(outcomes, lead_dist)
    best_def = best_defense_outcome(outcomes)   # hurts declarer most
    worst_def = worst_defense_outcome(outcomes) # helps declarer most
    return {"expected": expected, "best_defense": best_def, "worst_defense": worst_def}
```

#### Example response

```json
{
  "question": "Lead sensitivity for 3NT",
  "auction": "1N - P - 3N - P - P - P",
  "contract": {"level": 3, "strain": "N", "declarer": "S"},
  "leader": "W",
  "tricks": {
    "expected_lead": {"mean": 8.6},
    "best_defense_lead": {"mean": 7.9},
    "worst_defense_lead": {"mean": 9.4},
    "delta_best_minus_expected": -0.7,
    "delta_worst_minus_expected": 0.8
  },
  "takeaway": "This contract is lead-sensitive; a good lead can swing ~1 trick versus expected."
}
```

<a id="q9"></a>
### Q9 (prompt): "How did RHO’s call change my world view and contract expectations?"

**AI speak**: Compare my beliefs **before vs after RHO’s last call**: list the top belief shifts (partner strength/shape, fits/strain) and the top outcome shifts (expected tricks, game probability, par/EV if available). Attribute changes specifically to RHO’s call.

This is a **delta-of-beliefs** question. The system must:

1. Compute a “before” world view from the auction prefix (pre-RHO call)
2. Compute an “after” world view including the RHO call
3. Compare and summarize the top belief and outcome shifts

#### Implementation

```python
def rho_impact(
    perspective_seat: str,
    auction_before_rho: str,
    rho_call: str,
    pinned_hand: str | None = None,
    max_deals: int = 2000,
    seed: int | None = None,
):
    """
    Quantify how a single RHO call changes beliefs and outcome expectations.
    """
    before = build_world_view(perspective_seat, auction_before_rho, pinned_hand=pinned_hand)
    after = build_world_view(perspective_seat, f"{auction_before_rho}-{rho_call}", pinned_hand=pinned_hand)

    matched_before = get_matched_deals(before, max_deals=max_deals, seed=seed)
    matched_after = get_matched_deals(after, max_deals=max_deals, seed=seed)

    beliefs_before = summarize_key_beliefs(matched_before)
    beliefs_after = summarize_key_beliefs(matched_after)
    outcomes_before = summarize_outcomes(matched_before)
    outcomes_after = summarize_outcomes(matched_after)
    return diff_summaries(beliefs_before, beliefs_after, outcomes_before, outcomes_after)
```

#### Example response

```json
{
  "question": "How has RHO's call changed my world view?",
  "perspective": "S",
  "auction_before_rho": "1♠ - P - 2♠",
  "rho_call": "3♣",
  "belief_shifts": [
    {"name": "RHO clubs length", "delta": "↑", "note": "Higher probability RHO has 6+ clubs"},
    {"name": "EW fit in clubs", "delta": "↑", "note": "Higher probability of an EW club contract"},
    {"name": "NS spade game safety", "delta": "↓", "note": "More defensive pressure / possible ruffs"}
  ],
  "outcome_shifts": {
    "P(4♠ making)": {"before": 0.42, "after": 0.31},
    "expected_tricks_in_spades": {"before": 9.2, "after": 8.7}
  }
}
```

<a id="q10"></a>
### Q10 (prompt): "What are the top 5 expected auctions?"

**AI speak**: Given the auction prefix so far (and any pinned hand if provided), list the **top 5 most likely full auctions** (completed auctions ending in three passes). For each, include its probability and the implied final contract (level/strain/declarer).

This is a **future-auction prediction** question. The system must:

1. Define the conditioning context (auction prefix + perspective seat, if any)
2. Enumerate plausible continuations of the auction
3. Score/normalize those continuations into a top-5 list

#### Implementation

```python
def top_expected_auctions(
    perspective_seat: str,
    auction_prefix: str,
    pinned_hand: str | None = None,
    k: int = 5,
    max_nodes: int = 20000,
):
    """
    Return the top-k most likely completed auctions from a given prefix.

    Strategy (high-level):
      - Resolve prefix to BT node (CSR traversal).
      - Expand to candidate continuations using next-bid indices / historical counts.
      - Complete auctions by appending passes as needed.
      - Normalize to probabilities and return top-k.
    """
    worldview = build_world_view(perspective_seat, auction_prefix, pinned_hand=pinned_hand)
    node = resolve_prefix_to_bt_node(worldview, auction_prefix)
    candidates = expand_auction_continuations(node, max_nodes=max_nodes)  # returns (auction, weight)
    completed = [complete_to_pass_out(a) for a, w in candidates]
    scored = normalize_and_topk(completed, k=k)
    return scored
```

#### Example response

```json
{
  "question": "What are the top 5 expected auctions from here?",
  "perspective": "S",
  "auction_prefix": "1N - P",
  "top_auctions": [
    {"auction": "1N - P - 3N - P - P - P", "p": 0.28, "final_contract": "3NN"},
    {"auction": "1N - P - 2N - P - 3N - P - P - P", "p": 0.16, "final_contract": "3NN"},
    {"auction": "1N - P - 2C - P - 2D - P - 2N - P - P - P", "p": 0.11, "final_contract": "2NN"},
    {"auction": "1N - P - 2H - P - 2N - P - P - P", "p": 0.09, "final_contract": "2NN"},
    {"auction": "1N - P - P - P", "p": 0.06, "final_contract": "Pass"}
  ],
  "notes": ["Probabilities are relative to this model and this conditioning context."]
}
```

<a id="q11"></a>
### Q11 (prompt): "What has surprised you in the auction?"

**AI speak**: Identify the 1–3 most **surprising** calls in the auction (lowest model probability at the time). For each, provide the estimated probability and what it changed about the current contract expectations.

This is a **model surprise** question. The system must:

1. Define “surprise” as low probability under the model at the time of the call
2. Identify the most surprising action(s)
3. Explain what each implies now (what beliefs shifted)

#### Implementation

```python
def auction_surprises(
    auction: str,
    perspective_seat: str,
    pinned_hand: str | None = None,
):
    """
    Rank auction actions by surprise, defined as low model probability at the time of the call.
    """
    steps = split_auction_into_steps(auction)
    surprises = []
    prefix = ""
    for step in steps:
        p_call = estimate_call_probability(prefix, step)  # from BT next-bid frequencies
        surprises.append({"prefix": prefix, "call": step, "p": p_call, "surprise": -log(p_call)})
        prefix = extend_prefix(prefix, step)
    return topk_surprises(surprises, k=3)
```

#### Example response

```json
{
  "question": "What has surprised you in the auction?",
  "auction": "1♠ - P - 2♠ - 3♣ - 3♠ - P - P - P",
  "surprises": [
    {
      "call": "3♣",
      "prefix": "1♠ - P - 2♠",
      "p": 0.06,
      "surprise": 2.81,
      "implication": "Increases probability of long clubs for RHO and raises sacrifice/competition likelihood."
    }
  ],
  "notes": [
    "Surprise is computed from model frequencies at the time of the call, not from hindsight.",
    "A surprising call can also indicate different system meaning; treat implications as probabilistic."
  ]
}
```

