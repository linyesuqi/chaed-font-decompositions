# CHAED Font Decompositions

Decomposition of the 79 multi-component characters of CHAED
(Sun et al., IJCAI 2015) in ten reference fonts: 790 decompositions.
CHAED's own images are not included: download CHAED separately.

## Structure

The zip file uses the same format as CHAED's `Radical` folders:

- `GBxxxx/`: one folder per character, same names as CHAED
  - `<Font>_k_cut.bmp`: image of component *k* alone
  - `<Font>_cut.txt`: corners of each component box, two lines per component, in order. The first line is the top-left corner, the second the bottom-right corner, each written as `x y`.
  - `<Font>_preview.png`: the decomposition shown in colour, one colour per component (for visual checking only).

## Coordinates

Coordinates refer to the image of the whole character in that font, which is not included: the character rendered at 300 pixels, cropped to its ink, with a 10-pixel white margin on each side (so the ink starts at x = 11, y = 11). x = column from the left, y = row from the top, starting from 1. The size of each component image equals its box: width x2 − x1 + 1, height y2 − y1 + 1. Components are in the same order as in CHAED's handwriting.

## Fonts

The font files are not included, because their licences do not allow
redistribution. To regenerate the decompositions, obtain them as follows:

| Style      | File                        | Source                        |
|------------|-----------------------------|-------------------------------|
| Song       | FZSSJW.TTF                  | FounderType (foundertype.com) |
| Kai        | FZKTJW.TTF                  | FounderType                   |
| Li         | FZLSJW.TTF                  | FounderType                   |
| Shoujinshu | FZSJSJW.TTF                 | FounderType                   |
| Yao        | FZYTJW.TTF                  | FounderType                   |
| Zhunyuan   | FZY3JW.TTF                  | FounderType                   |
| Hei        | STHeiti Medium.ttc (face 1) | macOS                         |
| Fangsong   | STFANGSO.ttf                | macOS                         |
| Weibei     | WeibeiSC-Bold.otf           | macOS                         |
| Xingkai    | Xingkai.ttc (face 0)        | macOS                         |
## How it was made

With a semi-automatic tool (automatic proposal, clicks and watershed segmentation); every decomposition was checked by hand.

Author: Yesuqi Lin, Université Paris-Saclay, 2026.
