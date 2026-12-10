# Anti-slop audit

Find the design decisions that make an existing product feel unfinished. For each, explain what becomes harder to see, understand, trust or do. Preserve the product’s distinctive choices and the parts that already work.

## Start from the task

Identify what a person came to do, the information they need first and the next action they should be able to take. Use real content when available. Record whether you are looking at production, a local build, a mockup or a supplied screenshot. A screenshot can establish a visible symptom. It cannot establish the implementation or the behavior after a click.

With a supplied example, separate the problems stacked together. For each one, state a testable hypothesis and a valid exception. For example, repeated units can crowd a column when a shared heading already supplies them. Keep the units when rows mix scales or travel independently. This makes the lesson transferable without banning a visual pattern.

## Make two passes

**1. Trace the reported pattern.** Find the shared component, data transformation, layout constraint or interaction state behind it. Inspect its consumers and alternative implementations. Check computed styles, inherited rules, overrides, inline styles and generated content where relevant. Search matches are leads. Confirm what actually renders and compare a working sibling before proposing a global change.

**2. Look beyond the example.** Follow a real task from entry through action and recovery. For a broad review, map distinct templates and heavily reused controls, then sample representative screens and outliers. A grid of small screenshots makes monotonous patterns and hierarchy problems easy to spot. Inspect the details at actual size. On a second review, prioritize new journeys and states over repeating known findings.

Pick the checks that fit the product.

| Check | How to expose the problem |
| --- | --- |
| Hierarchy and repetition | Read ten adjacent items. Which words, icons, wrappers and colors never change? Where does the first meaningful difference appear? Try removing one cue mentally and name what would be lost. |
| Content fit | Compare real artwork, names, numbers and long translations at wide and narrow widths. Check clipping, awkward wraps, tiny text, placeholders, orphan punctuation and controls competing with content. |
| Interaction | Compare selected, hovered, focused, disabled and idle states. Use keyboard and touch where supported. Check what receives the action, including under sticky elements. Try a second action, reversal, Back, refresh and direct entry. |
| Trust and copy | Follow the same item across views. Check that labels, values, units, dates, counts and destinations agree. Look for sample data, internal terminology and misleading affordances. Preserve essential disclosures and uncertainty. |
| Resilience | Try sparse and dense data, loading, empty results, errors and restricted access where available. Check navigation, recovery and the primary action with overlays, larger text and supported themes. |

## Separate evidence from taste

Group by shared cause. Rank blocked tasks and misleading states first, then repeated friction and visual distractions. Distinguish reproduced defects, design judgments and unverified leads. A deliberate house style can be unfamiliar and still work.

Give each finding a stable ID, a specific location and state, the observed consequence, evidence and the smallest useful correction. Link a screenshot or reproduction and the owning source when available. Use counts with a denominator and describe the sample. Call out what was inaccessible or untested. Stop the audit once the remaining screens repeat known causes or fall outside scope.

## When fixes are requested

Fix the smallest shared cause that fits the affected uses. Keep intentional exceptions, accessible names, focus cues, public and private boundaries, and existing task paths. Prefer removing redundant elements or correcting the underlying data or layout over adding an override.

Replay the failing interaction on the original surface and a representative sibling. Check one case where the old design was appropriate. Match data, viewport and state for before-and-after comparisons. Add a focused regression check when the failure has a stable, observable condition. Report what changed, what was verified and what remains uncertain. Keep release actions within the user's authorization.
