# Strategy

One whole-text regex: `/^.*\n|([A-Z])\1*/g`. Without the `m` flag, `^` anchors only at the very start, so the first alternative matches exactly the T line and the callback deletes it; everywhere else the second alternative matches each maximal letter run and the callback emits length+letter. Newlines match neither alternative and pass through untouched, so runs never merge across lines and no split/map/join is needed. A 10,000-letter run prints its full length; nothing is capped or split.

Size choices: a single `f=require('fs')` binding beats destructuring three renamed imports; `readFileSync(...)+''` beats the `'utf8'` argument; the output name is `n.slice(0,-2)+'out'` since the input name always ends in `.in`.

Directories come from `MAKEFUN_INPUT_DIR`/`MAKEFUN_OUTPUT_DIR` env vars (how the harness passes them), destructured with `/input` and `/output` defaults so a bare run still works; destructuring-with-defaults is shorter than `||` fallbacks and the repeated `MAKEFUN_` prefix compresses well.

Validation: grade-local 100/100 (3/3 examples), compressed size 850.210 bytes.
