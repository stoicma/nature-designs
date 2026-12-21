# nature-designs

An agent skill that gives your coding agent a design starting point from nature.

A language model needs a starting point, or every app comes out looking the same. Nature has already solved packing, branching, signalling and rhythm. This skill matches the real content of your screen to a natural subject whose structure does the same job, and writes a nature sheet: one layout idea, rules, colours from a real photo, and one signature motion. Your agent builds from the sheet.

<table>
  <tr>
    <td width="33%"><img src="assets/honeybee.jpg" alt="A honeybee on a flower"></td>
    <td width="33%"><img src="assets/canyon.jpg" alt="A canyon with a river"></td>
    <td width="33%"><img src="assets/daisy.jpg" alt="A daisy"></td>
  </tr>
  <tr>
    <td><img src="assets/honeybee-screen.jpg" alt="A workout tracker built from the honeybee: the sets sit in comb cells"></td>
    <td><img src="assets/canyon-screen.jpg" alt="A health app built from the canyon: the week is seven ledges of rock"></td>
    <td><img src="assets/daisy-screen.jpg" alt="A health app built from the daisy: the week is seven rays around a disc"></td>
  </tr>
  <tr>
    <td>Honeybee. The sets of a workout sit in comb cells.</td>
    <td>Canyon. A week of health scores is seven ledges of rock.</td>
    <td>Daisy. The same week is seven rays around a disc.</td>
  </tr>
</table>

The two health screens hold the same content. Only the subject changed.

Try it in the browser first: https://stokic.ai/nature. Pick a photo, say what you are building, and get the sheet and a first screen.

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
- `subjects.json`: 222 subjects (animals, plants, fungi, places), each with its Wikipedia page and a photo on Wikimedia Commons.

Your agent fetches one photo and one Wikipedia text for each subject it picks. Nothing else leaves your machine because of this skill.

## Credits

Photos are on Wikimedia Commons under their own licences. `subjects.json` names the author and the licence of each. Facts come from Wikipedia.

The three photos on this page, each cropped to fit: [honeybee](https://commons.wikimedia.org/wiki/File:Apis_mellifera_Western_honey_bee.jpg) by Andreas Trepte, CC BY-SA 2.5. [Canyon](https://commons.wikimedia.org/wiki/File:Canyon_River_Tree_(165872763).jpeg) by Lennart Sikkema, CC BY 3.0. [Daisy](https://commons.wikimedia.org/wiki/File:Bellis_perennis_sl1.jpg) by Stefan.lefnaer, CC BY-SA 4.0.

Made by Marko Stokić. https://stokic.ai
