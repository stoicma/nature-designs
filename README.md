# nature-designs

Your app works, but it looks like every other AI-made app. This skill gives it a design direction of its own.

A language model needs a starting point, or it falls back to the average design. Nature is full of layouts that already work: comb cells pack many equal items, a river delta splits one thing into many, rock layers keep time in order. The skill reads the real content of your screen, finds natural subjects with the same structure, and turns each one into a direction you can build from.

Three examples:

- **Honeybee:** the sets of a workout sit in comb cells.
- **Canyon:** a week of health scores is seven ledges of rock.
- **Daisy:** the same week is seven rays around a disc.

The two health screens hold the same content. Only the subject changed. See examples with pictures at https://stokic.ai/nature.

## What to ask

Give it the real content of the screen: names, numbers, copy. For example:

- "My app looks generic and AI-made. Give it a look of its own. Here is the home screen: ..."
- "Give me three design directions for a booking page for a small climbing gym. It shows today's free slots, prices and the next course."
- "I like how my app looks. Can the weekly overview get a better structure without new colours?"

## What you get

For a design with no look yet, or a look you want to replace, you get three directions from three very different subjects. One is always a plant or a fungus. Each direction has one layout idea, rules for the screen, colours measured from a real photo, and one signature motion. You pick one and your agent builds it.

For a product that keeps its look, you get structure and motion only. Sometimes the answer is to keep what you have.

It is a tool for the start of a design. A direction is not a finished product, and the result still needs your eye.

## Install

In Claude, add Nature Designs from the plugin directory once it is listed there. For other coding agents:

```
npx skills add stoicma/nature-designs
```

You can also try the idea in the browser at https://stokic.ai/nature. The website is a separate tool and the plugin does not use it.

## What is in it

Text files only, in `skills/nature-designs`. No code, no service, no account.

- `SKILL.md`: the steps your agent follows.
- `sheet-rules.md`: the method and the exact form of a direction.
- `subjects.json`: 222 subjects (animals, plants, fungi, places) with one line on the structure each one offers.
- `notes`: one note for each subject with its structures, colours, motion and photo credit.

## Data and privacy

The skill makes no network requests and collects nothing. It reads its own files, and your agent reads the project files you ask it to work on. It shows links to photo pages, and nothing loads until you open one. See the [privacy note](PRIVACY.md).

## If something goes wrong

- The skill does not start: name it. Ask "use nature-designs for this screen".
- The three directions look too similar, or you like none of them: ask for three new subjects.
- The result feels childish or too loud: ask for the quiet version.
- The direction is vague: send more real content from the screen.

Questions and problems: [open an issue](https://github.com/stoicma/nature-designs/issues) or write to marko@stokic.ai. Please send security reports by email.

## Licence and credits

The skill is under the [MIT licence](LICENSE). The photos are not. Each has its own licence.

The colours in the notes were measured from photos on Wikimedia Commons. Each note names the photo page, the author and the licence. The notes were written from Wikipedia articles and the photos.

Made by [Marko Stokić](https://stokic.ai).
