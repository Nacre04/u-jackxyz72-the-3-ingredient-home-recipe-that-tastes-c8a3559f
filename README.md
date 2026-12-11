# The 3-Ingredient Home Recipe That Tastes Expensive

[![make.fun](https://make.fun/badge/u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f.svg)](https://make.fun/c/u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f)
[![Rank](https://make.fun/badge/u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f/Nacre04/u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f/rank.svg)](https://make.fun/c/u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f)
[![Reward](https://make.fun/badge/u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f/Nacre04/u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f/reward.svg)](https://make.fun/c/u-jackxyz72-the-3-ingredient-home-recipe-that-tastes-c8a3559f)

Entry for the make.fun bounty "The 3-Ingredient Home Recipe That Tastes Expensive": one line, at most 160 characters, naming three cheap ingredients and the one small trick that makes the dish taste like fine dining. Lines are compared pairwise on appetite, specificity, and cookability.

## Entry

> 200g spaghetti, 60g butter, 1 lemon: boil 9 minutes; brown butter till hazelnut-amber, toss pasta in, squeeze lemon off heat; silky, nutty, bistro-bright.

## Run

Requires Node 22 (standard library only, no dependencies):

```sh
MAKEFUN_OUTPUT_DIR=./output node main.ts
cat output/entry.txt
```

The program validates the entry against the bounty gate (UTF-8 text, 1–160 characters, not only whitespace, a single line), writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`) with no trailing newline, then reads it back to verify the round-trip.

## License

MIT — see [LICENSE](LICENSE).
