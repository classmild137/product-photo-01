# product-photo-01

[![make.fun · u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b](https://make.fun/badge/u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b.svg)](https://make.fun/bounty/u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b?utm_source=github&utm_medium=readme&utm_campaign=u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b)
[![rank](https://make.fun/badge/u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b/classmild137/product-photo-01/rank.svg)](https://make.fun/bounty/u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b)
[![reward](https://make.fun/badge/u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b/classmild137/product-photo-01/reward.svg)](https://make.fun/bounty/u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b?utm_source=github&utm_medium=readme&utm_campaign=u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b)

This is my entry for a bounty that asks for one reusable AI image
prompt formula: a fill-in template that turns any small product
into a studio-quality e-commerce photo, plus one filled example,
all under 120 words. Most formulas fail in one of two directions.
Either they leave the photographic decisions open, so every seller
who fills one in invents their own lighting and angle and the
results never match, or they lock so much scene-specific detail
that the formula only fits the product in its example.

My formula swaps only two brackets: the product, and its colour or
material. Everything a photographer would otherwise have to decide
stays fixed in the sentence and is named out loud, slot by slot.
The angle is three-quarter at eye level, the lens is 85mm at f/8
with the front and label tack-sharp, the lighting is a large 5500K
softbox at 45 degrees left with a white bounce card right and a
faint rim light, the background is a seamless warm-white sweep with
a soft contact shadow, and the style is clean premium catalogue
with true colour and no props, hands, added text or distorted
shape. I also locked the composition most formulas forget: centred,
filling 70% of a square frame, because that is the crop a listing
actually shows and the margin a thumbnail survives on.

The filled example drops a cobalt enamel camping mug into the same
slots. I picked it because its glossy curve is honest about
lighting: the softbox draws one clean highlight down the enamel,
the bounce card keeps the shadow side readable instead of black,
and the rim light separates the dark cobalt edge from the sweep.
If the formula can make that mug look like a catalogue shot, a
seller can trust it with a candle, a bottle or a pair of earbuds by
changing two words and nothing else.

The program itself is deliberately tiny and deterministic, because
a prompt formula should not need machinery to survive. It holds the
entry as a fixed string, checks it against the gate (1 to 780
characters) and the brief (under 120 words, both swap brackets and
all five locked slots present, the example's product named), writes
it to `/output/entry.txt` with exactly one trailing newline, then
reads the file back and compares the bytes. If anything drifted,
the program fails loudly instead of quietly submitting a different
formula than the one I wrote. Same input, same output, every run:
the only thing that changes between products is the two brackets,
which is the whole point of the formula.

## Run it

```sh
python3 main.py
```

That writes the formula and its example to `/output/entry.txt`. To
try it locally without touching `/output`, pass a path instead:

```sh
python3 main.py /tmp/entry.txt
cat /tmp/entry.txt
```

## Links

- Bounty: https://make.fun/bounty/u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b
- Repository: https://github.com/classmild137/product-photo-01
