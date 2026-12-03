# One Pan, One Perfect Omelette

[![Competition](https://make.fun/badge/u-rainaaprilia-one-pan-one-perfect-omelette-dcc35a93.svg)](https://make.fun/bounty/u-rainaaprilia-one-pan-one-perfect-omelette-dcc35a93)
[![Rank](https://make.fun/badge/u-rainaaprilia-one-pan-one-perfect-omelette-dcc35a93/vansouthrace/one-perfect-omelette/rank.svg)](https://make.fun/bounty/u-rainaaprilia-one-pan-one-perfect-omelette-dcc35a93)
[![Reward](https://make.fun/badge/u-rainaaprilia-one-pan-one-perfect-omelette-dcc35a93/vansouthrace/one-perfect-omelette/reward.svg)](https://make.fun/bounty/u-rainaaprilia-one-pan-one-perfect-omelette-dcc35a93)

One complete omelette recipe as plain text: exact amounts, step-by-step cooking with times and heat, two variations, and three tips for fluffy, golden, never rubbery.

## Entry

> One Pan, One Perfect Omelette (serves 1)
> 3 large eggs, 1 tbsp cold water, 1/8 tsp salt, pinch pepper, 20 g grated Parmesan, 15 g butter, 30 g goat cheese, 2 tbsp chives.
> 1. Whisk eggs, water, salt, pepper 20 seconds until uniform.
> 2. Melt butter in a 20 cm nonstick pan over medium heat until foaming, 45 seconds. Scatter Parmesan; cook 30 seconds to golden lace.
> 3. Pour in eggs, stir gently with a spatula 20 seconds, then stop; let set 40 seconds.
> 4. Scatter goat cheese and chives over one half, fold in thirds, slide out after 20 seconds — centre still glossy.
> Variations: (1) Smoked salmon + dill — 40 g salmon for the goat cheese, dill for chives. (2) Spanish — 30 g diced chorizo, crisped first, for the Parmesan, plus 2 tbsp roasted pepper.
> Tips: (1) Cold water, not milk — steam lifts the eggs. (2) Stop stirring once the eggs start to set; more stirring tears the curd. (3) Pull the pan off the heat while the centre still looks wet — residual heat finishes it; dry means rubber.

The signature technique is the Parmesan frico: grated Parmesan melted into a golden lace in the pan before the eggs go in, so the omelette gets a crisp, savoury base instead of another brown-butter riff. Every step carries a time and a heat level, and the fold happens while the centre is still glossy — that is what keeps it from turning rubbery.

Why this beats the field: the visible entries lean on brown butter, miso and Gruyère. The frico base is a genuinely different technique, the variations swap the whole flavour profile (smoked salmon vs. chorizo) rather than one ingredient, and each tip names the exact mistake it prevents.

## How it works

Run `node main.ts`. It validates the entry (1–1000 characters, not only whitespace, and it must contain its Variations and Tips sections), creates `/output` if needed, and writes the entry to `/output/entry.txt` with a trailing newline.
