# nature-designs

An agent skill that gives your coding agent a design starting point from nature.

A language model needs a starting point, or every app comes out looking the same. Nature has already solved packing, branching, signalling and rhythm. This skill matches the real content of your screen to a natural subject whose structure does the same job, and writes a nature sheet: one layout idea, rules, colours from a real photo, and one signature motion. Your agent builds from the sheet.

## Install

```
npx skills add stoicma/nature-designs
```

Or send this repo's link to your agent and ask it to install the skill.

## Use

Ask your agent for a design direction from nature, and give it the real content of the screen: names, numbers, copy.

- For a design with no look yet it picks three subjects that differ as much as they can. One is always a plant or a fungus. You get three sheets to choose from.
- For a product with a set identity it gives structure and motion only, and it will often tell you to keep what you have.

## What is in it

Three text files in `skills/nature-designs/`. No code, no service, no account.

- `SKILL.md`: the steps your agent follows.
- `sheet-rules.md`: the method and the exact form of a nature sheet.
- `subjects.json`: 172 subjects (animals, plants, fungi, places), each with its Wikipedia page and a photo on Wikimedia Commons.

Your agent fetches one photo and one Wikipedia text for each subject it picks. Nothing else leaves your machine because of this skill.

## Credits

Photos are on Wikimedia Commons under their own licences. `subjects.json` names the author and the licence of each. Facts come from Wikipedia.

Made by Marko Stokić. https://stokic.ai
