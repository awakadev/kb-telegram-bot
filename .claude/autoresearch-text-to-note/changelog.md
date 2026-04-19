# Autoresearch Changelog — text-to-note

## Experiment 0 — baseline

**Score:** 38/40 (95.0%)
**Change:** No change — original SKILL.md evaluated as-is
**Reasoning:** Establish baseline to understand which evals fail and why
**Result:** 38/40. Eval1 (type), Eval2 (no hallucination), Eval4 (tag count), Eval5 (body structure) all pass 8/8. Eval3 (area/tag separation) fails 2/8.
**Failing outputs:** 
- TC-3: area=[automation], model also adds "automation" as a tag despite rule prohibiting it. Both "automation" and "tooling" appear in the canonical tag vocabulary AND as area values, creating a dual-listing trap.
- TC-6: area=[tooling], model adds "tooling" as a tag despite the area-tag no-duplication rule.
- Root cause: The canonical tag vocabulary explicitly lists "automation" and "tooling" as valid tags, while the area system also uses these exact same words. The rule says "do not duplicate area as tag" but having them in the vocabulary tempts the model to add them.

## Experiment 1 — kept

**Score:** 40/40 (100.0%)
**Change:** Removed `tooling` and `automation` from the canonical tag vocabulary in the Tooling/Frameworks section; added explicit inline note "do NOT use them as tags"
**Reasoning:** The area-tag collision was caused by dual-listing — both words appeared as area values AND canonical tags. Removing them from the vocabulary and adding a negative example directly in the section eliminates the ambiguity that causes the model to add them as tags.
**Result:** All 8 Eval3 checks now pass. TC-3 (automation area) and TC-6 (tooling area) no longer produce area-tag collisions. All other evals unchanged at 8/8.
**Failing outputs:** None — 40/40 achieved on first mutation. Need 2 more consecutive 95%+ experiments to conclude.

## Experiment 2 — kept

**Score:** 40/40 (100.0%)
**Change:** Added explicit note to Деталі style rule: "Required even for short/non-technical input — distribute content across all three sections; do not collapse everything into Суть"
**Reasoning:** TC-8 (coffee shop review) is a genuine risk for Eval5 — a short non-technical input could cause the model to put all content in Суть and leave Деталі nearly empty. Making the requirement explicit prevents this collapse pattern.
**Result:** All 8 TCs pass all 5 evals. 40/40 maintained. No regressions from added rule.
**Failing outputs:** None. Second consecutive 100% experiment. Need 1 more to conclude.

## Experiment 3 — kept

**Score:** 40/40 (100.0%)
**Change:** Added "Common trap" paragraph to Project Assignment Rules: explicitly states that project names found inside content (directory paths like `/home/user/projects/kb-bot`, repo names, bot names in conversation) are NOT valid sources for the `project` field.
**Reasoning:** TC-7 contains a systemd unit file with `WorkingDirectory=/home/awaka/projects/kb-bot`. Without this note, a model might extract `kb-bot` as a project name from the path, violating Eval 2. The explicit path example closes this hallucination vector.
**Result:** All 8 TCs pass all 5 evals. 40/40 maintained. Third consecutive 100% experiment.
**Failing outputs:** None.

---

## Final Summary

**Termination condition met:** 3 consecutive experiments at 95%+ (Exp 1–3 all at 100%).

### What was found

**Baseline (Exp 0): 38/40 (95.0%)**
The original skill had one systematic weakness: Eval 3 (area/tag separation) failed on TC-3 and TC-6 because the words `automation` and `tooling` appeared simultaneously as:
- `area` values (in the Area Assignment Rules)
- Canonical tags (in the Tag Assignment Rules vocabulary)

This dual-listing created a trap where the model would correctly assign `area=[automation]` or `area=[tooling]`, then also add the same word as a tag despite the "do not duplicate area as tag" rule.

### Changes made (all kept)

| Exp | Change | Impact |
|-----|--------|--------|
| 1 | Removed `tooling` and `automation` from canonical tag vocabulary; added inline "do NOT use them as tags" note | Fixed 2 Eval3 failures → 38→40 |
| 2 | Added "Required even for short/non-technical input" clarification to Деталі style rule | Hardened Eval5 for TC-8 (coffee review) |
| 3 | Added "Common trap" paragraph to Project rules calling out paths/repo names in content | Hardened Eval2 for TC-7 (systemd path `kb-bot`) |

### Final skill state
- **Score:** 40/40 (100%)
- **Baseline improvement:** +2 points (+5.0 percentage points)
- **3 changes total**, all additive/clarifying — no structural rewrites
- **SKILL.md** is ready for production use
