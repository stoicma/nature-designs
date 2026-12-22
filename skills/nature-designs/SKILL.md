---
name: nature-designs
description: "Gives an app screen or web page a design direction of its own, taken from a natural subject whose structure fits the content: one layout idea, rules, colours measured from a real photo, and one signature motion. Use when someone says their app or site looks generic, boring, templated or AI-made, asks for a design direction, a visual style, design inspiration or \"nature design\", or starts a new screen that has no look yet. Offers three different directions to choose from, then builds the chosen one. On a product that keeps its look it suggests structure and motion only. Not for small style fixes, bug fixes, or work inside a finished design system."
---

# Nature direction

A language model needs a starting point. Nature has already solved many layout problems: packing, branching, signalling, growth, rhythm. This skill matches your content to natural subjects whose structure does the same job. You get a nature sheet for each subject and you build from it.

It is a tool for inspiration at the start of a design. A sheet is a direction, not a finished design. It is not for a product with a set identity: there it gives structure only, and often the right answer is "keep as is".

Everything you need is in this folder. The skill needs no internet access, no service and no install.

## Step 1. Which case is it?

Read the project's design notes, its styles and the live page first.

- **No look yet** (a new idea, an unstyled prototype, "show me what this could be"): three directions, dose `vivid`. This is what the skill is for.
- **A serious product with no look yet, and the person wants one calm direction**: one direction, dose `quiet`.
- **It has a look** (its own colours, typeface, a signature element, written design rules): one direction, dose `structure`. The look stays. You give structure and motion only, no colours and no image.
- **The person wants a new look** ("it looks generic", "it looks AI-made", "make it less boring", or a request for radical ideas): three directions, dose `vivid`. Say in your notes that the look was put aside on request. If it is a live product with a deliberate look and the request is not clear, ask once whether the look may go.

## Step 2. Write down the content

Write the real content of the one screen or page as plain text: real names, real numbers, real copy, in the order of importance. The subjects are picked from the shape of this content. Vague content gives a vague direction. If the person gave no content, ask for it or write realistic sample content and say that you did. If the content is partial (it names 2 of 9 items), design for the full count and use the given items as they are.

Also write down the hard constraints of the project: banned looks, banned colours, tone ("a sensitive health topic: never playful, never alarming"), house rules. They win over every subject.

## Step 3. Pick the subjects

Read `subjects.json` in this folder. It lists every subject with its key, name, kind (animal, plant, fungus, alga, place), habitat, and one line on the structure it offers.

Start from the content, not from a mood. Name the shape of each main piece of content: one part of a whole, branching, steps in order, a daily rhythm, many equal items packed together, a path, layers, a thing that fills up, effort and rest. Then pick subjects whose body or behaviour already has that shape and does the same job. For a place, the body is its form (channels, zones, layers, cells) and the behaviour is what changes it in time (tide, flood, season, growth).

Rules for the pick:

- For three directions: each subject matches a different shape of the content, or solves it in a different way. The three differ as much as possible in kind, habitat, colour, light and tempo. Never two from the same habitat. At least one is a plant or a fungus. Plants and fungi do not run, so match them by how they grow, pack, branch, open, spread and time themselves.
- Not the literal one. If the content is already named after a natural thing (a family tree, a web, a hive, a feed, a stream), do not pick that thing. It adds nothing the content did not say.
- Decide on the second and third shape, not only the first. Many subjects have "steps in order". The right one also matches what is special about this content.
- The character must fit the product.
- If the product is about health, distress or loss, never pick a subject whose match is hunting, trapping, poison, threat or decay, and never frame the product or its user as predator or prey.
- Do not pick by taste or by what you used last time. If the person asks for other options, pick again and leave out every subject already shown.

Before the final pick of three, make a shortlist of four or five and read their notes (Step 4). Compare "look" and "colours". Two subjects with the same main colour give two directions that look alike, so drop one of them.

For each pick write two short sentences (the content shape, and the structure of the subject that matches it) and three words for the feeling it would give.

The person can also name a subject that is not in the list. Then work from facts you are sure of, and ask for a photo if they have one. Without a photo, say that the colours come from general knowledge and not from a measured photo.

## Step 4. Read the note of each subject

Each subject has a note in the `notes` folder, named after its key. The honeybee is `notes/honeybee.json`. Read the notes of your shortlist only.

- `structures`: parts and habits of the subject, the shape of content each one holds, and examples of use.
- `look`: what the photo shows, in words.
- `colours`: the main colours of the whole photo, measured, with their share. The background is in there too. `look` tells you which colours belong to the subject.
- `motion`: how the subject moves or changes, and what that means for a screen.
- `fits` and `careful`: where it works, and what goes wrong.
- `photo`: the page of the photo, its author and its licence.

The colours of the sheet come from this note, not from memory. The note is a source of facts, not a finished design: the examples in `structures` show the kind of match to look for, and your match comes from the person's own content.

## Step 5. Write one nature sheet for each subject

Read `sheet-rules.md` in this folder. It holds the method, the exact form of the sheet, and the text of each dose. Write the sheet as it says: SUBJECT, FACTS, SHAPES, THE ONE IDEA, RULES, COLOURS, SIGNATURE MOTION, DROPPED. Follow the dose from Step 1.

Write each sheet on its own, without the other sheets in view. If you can start helper agents, give each one subject, its note, the content, the constraints, and `sheet-rules.md`.

## Step 6. Show the directions

Before you build, show the person each direction: the subject, a link to its photo page with the author and the licence, the three feeling words, the one idea, and the colours. Let them choose, or build all three as separate pages when they asked for options.

Write this in your reply, not only in your own notes. It also holds when the person tells you to pick yourself: your final reply then lists all three directions, says which one you built and why, and only then describes the page.

Do not mix two sheets into one page: one subject always wins, and the mix reads as neither. Taking one idea from a second direction into the chosen one is fine when the person asks for it.

## Step 7. Build from a sheet

1. The one idea first. It must change the layout, not only the surface. If the screen already does what the idea says, say so and take only what is new.
2. Follow SHAPES. Where it says "nothing, stays plain", keep that part plain.
3. Vivid dose: the ground and the accents both come from the sheet's colours. The strongest match from SHAPES sets the main layout. The controls the hand needs stay clear and standard. It stays a product an adult uses every day. No cartoon and no drawing of the subject.
4. Quiet dose: the subject shows in four places only: accent colour (under 15 percent of the screen), one signature element as abstract geometry that carries real data, the motion, and the rhythm of spacing and type. No drawing of the subject.
5. Structure dose: use only the project's own colours, type and components. Nothing from the subject may be seen as a new colour, picture or texture. The one signature element is the only new thing on the screen, and it is drawn with the existing colours. A person who knows the product must still recognise it at once. Expect little: one or two real gains are a good result.
6. The photo of the subject is for the person to look at, not for the design. Do not put it on the page.
7. The sheet's numbers are a direction. If a spacing, size or duration breaks on the real screen (labels collide, a tap target is under 44 px, a state cannot be seen), fix the number and keep the idea.
8. Content stays readable: full-opacity text, nothing under 13 px, nothing cut off or covered.
9. Add nothing that is not in the content: no extra links, numbers or sections.
10. The project's own typeface and house rules win over the sheet.
11. Look at your page at real size, then fix what looks unfinished or generated. If the page has states or motion, play through them and look at each state, also the empty first state.

## Credits

The colours were measured from photos on Wikimedia Commons. Each note names the page, the author and the licence. The photos are not part of this skill. If a person wants to use a photo, its own licence applies.
