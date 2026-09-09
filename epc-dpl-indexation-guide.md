# EPC Indexation — DPL Preparation Guide
## Sheet Pile Installation Example & General Design Principles

**Version:** 1.0
**Date:** 9 September 2026
**Status:** Draft for verification (Fable)
**Prepared using:** private AI tools on own infrastructure — no project-sensitive information shared.

---

## 0. Purpose of this document

This document answers one design question: **how should the Detailed Price List (DPL) be structured so that PCC price indexation can be applied cleanly, simply and profitably** — illustrated with sheet pile installation as the working example.

It is written to be handed to an independent verifier (Fable). Every claim that is a matter of contract interpretation or index mathematics is stated with its basis. Where a claim depends on the actual contract wording, this is flagged explicitly as a "CHECK" so it is not mistaken for a settled fact.

Three questions are answered head-on:

1. Should supply and installation be **two DPL lines** (same qty / UoM), each carrying its own index category?
2. Should we instead show **only installation** at DPL level and hide labour/material/equipment in the unit price analysis?
3. Does **equipment rental** need to appear as its own (indexed) line?

**Answer in one line:** Option 1 (two lines), do NOT carve equipment out into its own line, keep equipment inside the installation activity rate, and let the general index carry installation.

---

## 1. The conceptual basis: DPL lines are deliverables, not cost inputs

The single most important principle, and the answer to question 3:

> **The DPL prices deliverables. The unit price analysis explains cost. Indexation attaches to the deliverable line and its category — not to the internal cost build-up.**

Two different layers must never be confused:

| Layer | What it is | What it is used for |
|---|---|---|
| **Detailed Price List (DPL)** | Priced **deliverables** / work items that get installed, measured and billed | Contract value, progress measurement, monthly payment applications, **indexation** |
| **Unit price analysis (UPA)** | Internal build-up of **one deliverable's** price from inputs (labour, material, equipment, overhead) | Cost justification of the deliverable price; **not itself billed or indexed** |

The DGBAS construction-cost sub-indices (Metal Products, Cement & Products, Sand & Gravel, Equipment Rental, Labour) are **input-price indices**. They track the purchase price of inputs.

The PCC indexation clause indexes **contract deliverables** (DPL price lines). A deliverable is indexed according to **what the deliverable is**, not according to the mix of inputs hidden inside its price.

Consequences:

- **Supply of sheet piles** is a deliverable whose dominant input is a tracked material. It maps to the **Metal Products** index.
- **Installation of sheet piles** is a deliverable of construction work (crew + plant + small consumables). No single tracked material dominates it. It maps to the **General Construction Index (總指數)**, which is a composite that already embeds the movement of labour, equipment and materials together.
- **Equipment rental** embedded in an installation rate is an *input*. It has no independent existence as a deliverable unless you deliberately carve it out and bill it as its own line. If you do not create that line, there is nothing to index separately — and there is no basis for the client to demand one.

**This is the basis for saying equipment does not need its own line.** The general index already tracks equipment cost inflation through its composite weight. By keeping plant inside the installation activity rate, equipment inflation is captured by the general index — no separate line needed, no separate index application.

---

## 2. Why Option 1 beats Option 2

| | Option 1 (two lines) | Option 2 (one line + UPA split) |
|---|---|---|
| DPL shows | Supply line + Installation line, same qty/UoM | One combined installation line |
| Index split | Supply → metal; Install → general | Entire line indexed as one |
| Risk | Low. Clean, auditable, deliverable-based | **High.** The unit price analysis is exactly where the client QS will dig. Once labour/material/equipment are spelled out, the client can argue each cost element should move on its own index: material → metal, labour → general, equipment → equipment-rental index. |
| Net effect on equipment | Captured inside install → **general CCI (~3.9%)** | Carved out → **equipment-rental index (~0.1%)** |

The killer number is equipment. Equipment rental is a real DGBAS index category — but it is moving only **+2.60%** against a **2.5%** threshold, i.e. **~0.1% recoverable**. If you let the client split equipment out, you are trading ~3.9% general-index recovery for ~0.1% equipment-index recovery on that portion. That is a factor of ~40 against you. Option 1 prevents that split from ever being arguable.

**Option 2 hands the client the exact lever they need to cut your recovery.** Do not put labour/material/equipment in the UPA *as if it were a priced structure* — the UPA stays a cost justification, and the DPL stays deliverables.

---

## 3. The recommended DPL structure (sheet pile example)

Two lines, identical quantity and UoM, each with its own index category. Progress is measured once (the tonnage or m² driven into the ground); that single measurement feeds both lines at their own rate.

| DPL ref | Description | Qty | UoM | Index category | Tier |
|---|---|---|---|---|---|
| S-XXX | Supply of sheet piles | 1,000 | t | Metal Products (金屬製品類) | Tier 1 or 2 (see 3.1) |
| S-XXX | Installation of sheet piles | 1,000 | t | General Construction Index (總指數) | Tier 3 |

**Why same qty/UoM:** supply and install both scale with the amount of pile actually driven. One progress measurement, no ambiguity, no double counting of quantity.

**Do not add an equipment-rental line.** Equipment lives inside the installation rate (UPA only), and installation is indexed on the general index.

### 3.1 The one decision that changes everything: is sheet pile "specifically listed"?

Whether the **supply** line recovers anything today depends on the contract's indexation clause wording. **CHECK the contract clause text** before finalising:

- **Sheet pile NOT named** in the clause → general "Metal Products" → **Tier 2**, threshold **5%**.
- **Sheet pile / H-beam / steel explicitly named** in the clause → **Tier 1**, threshold **10%**.

This is a binary decision and it is the single biggest variable in the whole model. Do not assume. Read the clause.

---

## 4. Current index snapshot (basis for the worked example)

Source: DGBAS Construction Cost Index, dataset `prO501aim.xml` (data.gov.tw). Base year 2021 = 100. Base index month = **June 2025** (open tender, bid-opening month). **CHECK** the actual base month against the tender route.

Movement June 2025 → June 2026:

| Category | Jun 2025 | Jun 2026 | Δ | Threshold | Recoverable over threshold |
|---|---|---|---|---|---|
| General Construction Index | 111.97 | 119.16 | **+6.42%** | 2.5% | **~3.92%** |
| Metal Products (steel) | 94.59 | 102.36 | **+8.21%** | 5% (Tier 2) | **~3.21%** |
| — same, Tier 1 threshold | | | +8.21% | 10% (Tier 1) | **0%** (below threshold) |
| Equipment Rental | 117.02 | 120.06 | **+2.60%** | 2.5% | **~0.10%** |
| Cement & Products | 124.71 | 123.55 | −0.93% | 5% | 0% (declined) |
| Sand & Gravel | 107.95 | 107.11 | −0.78% | 5% | 0% (declined) |
| Labour | 114.86 | 121.20 | +5.52% | — | embedded in general |

Two things stand out:
- **General CCI (+6.42%) is recovering MORE (~3.92%) than Tier 2 metal (+8.21% → ~3.21%)**, because the general threshold (2.5%) is lower. Labour inflation (+5.5%) is what is driving the general index.
- **Equipment rental is nearly worthless** (+2.6% vs a 2.5% threshold → ~0.1%). Cement and sand are negative — ignore them entirely.

---

## 5. Worked example: sheet pile line values

Assume a combined supply + install value, split 60/40 between supply and installation. The percentages translate to money per the standard formula:

**Recoverable € = Qty × Unit Price × (Δ% − Threshold%)**  — applied only where Δ% > Threshold%.

**Scenario W1 — sheet pile NOT named (Tier 2 supply):**

| DPL line | Value | Δ% | Threshold | Recoverable % | Indexation € |
|---|---|---|---|---|---|
| Supply (T2, metal) | €600,000 | 8.21% | 5% | 3.21% | **€19,260** |
| Installation (general) | €400,000 | 6.42% | 2.5% | 3.92% | **€15,680** |
| **Total** | €1,000,000 | | | | **€34,940** |

**Scenario W2 — sheet pile named (Tier 1 supply):**

| DPL line | Value | Δ% | Threshold | Recoverable % | Indexation € |
|---|---|---|---|---|---|
| Supply (T1, metal) | €600,000 | 8.21% | 10% | 0% (needs +1.79% more) | **€0** |
| Installation (general) | €400,000 | 6.42% | 2.5% | 3.92% | **€15,680** |
| **Total** | €1,000,000 | | | | **€15,680** |

Scenario W2 supply sits at +8.21% against a 10% threshold. It needs ~1.8% more index movement before it breaks through — at which point recovery jumps from zero to the excess above 10%. Watch it monthly; it is the closest item to breaking through.

**Illustrative only:** the 60/40 split and €1M total are assumed to show the arithmetic. Replace with actual DPL values and the real supply/install split before presenting anywhere.

---

## 6. Tier subtraction is at summary level, not per line

The three-tier mechanism is sequential to prevent double-recovery of the same inflation:

- Tier 1 amounts are deducted from the Tier 2 base.
- Tier 1 + Tier 2 amounts are deducted from the Tier 3 (general) base.

But each DPL line claims against **its own** tier and threshold. In the sheet pile example, supply (steel) and installation (general) index different cost pools — steel purchase price vs. crew+plant installation cost. There is no overlap in the inflation being compensated, so supply-on-metal + install-on-general is **not** a double claim. The deduction arithmetic is done in the summary aggregation, not line by line.

---

## 7. The wider principle: maximise the general index share

Your underlying question was, in effect: "can I just put the general index over everything?"

- **Not on recognisable steel.** Steel has its own tracked index. Section 40.6 of the model contract and the client QS will force metal products onto the Metal Products index wherever a material supply is recognisable as steel. You cannot win that argument, and you do not need to.
- **On everything else, yes — and it is the best outcome, not a compromise.** Offshore / marine / dredging, excavation, general civil works, temporary works, and all installation labour + plant have no dedicated material index. They correctly fall under the General CCI. The general threshold (2.5%) is the *lowest* of the three, so more is recoverable there — and right now the general index is the strongest mover (+6.42%).

Net rule:
- **Material supplies that map to a named sub-index** (steel, and in principle cement/sand) → their own sub-index. For this project that is essentially only steel, and cement/sand are negative so they contribute nothing anyway.
- **Everything else, including all installation and offshore** → General CCI.

Because steel supply is typically a modest share of a marine/offshore EPC (the bulk is offshore + installation), the general index does most of the heavy lifting. That is exactly what you want.

---

## 8. What must be excluded (Section 40.7)

Only direct construction cost is indexable. Under the model contract's Section 40.7 the following are **excluded** and should be isolated as non-indexable lump sums *before* categorising the DPL:

engineering / design fees, quality management, construction pollution control, occupational safety, environmental protection, insurance, management fees, profit, taxes, land rents, survey fees, and paperwork / document costs.

Sort order when preparing the DPL:
1. Separate indexable direct-construction work from Section 40.7 exclusions.
2. Categorise the indexable remainder: named-material supply → its sub-index; all else → general.
3. Split any supply+install deliverable into two lines before categorising.

---

## 9. Practical preparation checklist

1. **Read the indexation clause.** Confirm (a) whether sheet pile / H-beam / steel rebar are named → Tier 1 or Tier 2 for steel; (b) base index month (bid opening vs award); (c) that no waiver box disables the mechanism.
2. **Split every supply+install deliverable** into two DPL lines with identical qty/UoM.
3. **Keep plant inside installation.** No equipment-rental DPL line. (Rationale: equipment is an input; installation is a general-index deliverable; the equipment sub-index is worth ~0.1%.)
4. **Assign each line a category** from a closed set: General CCI / Metal Products / Cement / Sand & Gravel / Equipment Rental. Mark Tier.
5. **Isolate Section 40.7 exclusions** as non-indexable lump sums first.
6. **Record the base index** for each category (June 2025 values above).
7. **Track monthly.** Update the current index each month (DGBAS ~5th). Watch Tier 1 steel — closest to breakthrough.
8. **Retain evidence** — supplier invoices and subcontractor pricing — as the backstop where a highly specific item has no clean index home.
9. **Aggregate tier subtraction at summary level**, not per line.
10. **Frame as "already entitled", not "up to".** The index has already moved; the right already exists.

---

## 10. Caveats for the verifier (Fable)

- **Contract wording governs.** Tier 1 vs Tier 2 for steel, the base month, and any waiver are all determined by the actual EPC contract. Confirm against the signed documents, not this guide.
- **Base index month** used here is June 2025 (open-tender bid opening). If the route differs, shift the base.
- **Index figures** are the latest snapshot (June 2026 data). They are input to the mechanism, not the mechanism itself.
- **Percentages are arithmetic**, but recoverable € depends on real DPL values, the real supply/install split, and the real composition of works. The worked example uses assumed numbers for illustration.
- **The general-index-over-installation position** is the defensible primary reading (installation is a construction deliverable with no dominating tracked material; the composite index already embeds equipment inflation). If the client nevertheless argues a plant-heavy installation should track the equipment sub-index, the counter is that the deliverable is installation, not plant hire — and that separating inputs at UPA level is not a basis for re-indexing a deliverable. Do not let the UPA become a priced structure that invites that argument.
