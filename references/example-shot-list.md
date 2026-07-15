# Example: article shot list

A worked example of turning an article into an illustration plan. Content here is
generic — replace with the real article when you run the skill.

## Article claim (one sentence)

The core argument the illustrations must serve. Keep it to one sentence so every
image can be checked against it.

## Illustration beats

| Slot | Article section | Core sentence | Reader should understand | Visual metaphor | Use |
| --- | --- | --- | --- | --- | --- |
| 01 | Opening | The problem stated as a surprising number | Scale of the problem is visible | Many faint items, a few highlighted | Cover |
| 02 | Point one | First failure mode | Why the first attempt broke | Several objects, one kept | Section |
| 03 | Point two | Same idea in different shells | One core behind many forms | Empty shells around one node | Section |
| 04 | Point three | The real failure cause | Cost comes from a broken path | A gap bridged by a marker | Section |
| 05 | Method | The lightweight rule | The fix is small, not heavy | A few blank cards as a workbench | Method |

## Output directory

```text
<workspace>/<article-slug>/
├── plan.md
├── <slug>-cover-v01.png
├── <slug>-section-a-v01.png
├── <slug>-section-b-v01.png
├── <slug>-section-c-v01.png
└── <slug>-method-v01.png
```

## QA notes

- The cover should work as a standalone header image.
- Section images carry the argument; keep any recurring character small.
- Each image must trace back to the one-sentence article claim, or cut it.
