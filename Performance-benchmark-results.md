## Results from running performance benchmark script on a 5-year-old Ubuntu laptop

```
aaron@aaron-laptop:~/projects/path-toolkit$ ./node_modules/.bin/gulp benchmark
[14:21:19] Using gulpfile ~/projects/path-toolkit/gulpfile.js
[14:21:19] Starting 'dist'...
[14:21:20] Distributing index.js.map
[14:21:20] Distributing dist/path-toolkit-min.js.map
[14:21:20] Distributing dist/path-toolkit.js
[14:21:20] Distributing index.js
[14:21:20] Distributing dist/path-toolkit-min.js
[14:21:20] Distributing 5 items
[14:21:20] Finished 'dist' after 1.8 s
[14:21:20] Starting 'benchmark'...
[14:21:20] Benchmarking benchmark/00-run-get-dot-index.js
[14:21:20] Running suite Runtime:Get:Dot:Index [/home/aaron/projects/path-toolkit/benchmark/00-run-get-dot-index.js]...
[14:21:26]    tk#get x 6,780,653 ops/sec ±0.65% (101 runs sampled)
[14:21:31]    tkNoCache#get x 2,365,421 ops/sec ±0.31% (97 runs sampled)
[14:21:37]    keypather#get x 58,525 ops/sec ±0.67% (96 runs sampled)
[14:21:43]    lodash#get x 1,097,388 ops/sec ±0.26% (101 runs sampled)
[14:21:48]    native x 37,190,127 ops/sec ±0.34% (100 runs sampled)
[14:21:48] Fastest test is native at 5.5x faster than tk#get
[14:21:48] Benchmarking benchmark/10-pre-get-dot-index.js
[14:21:48] Running suite Precompiled:Get:Dot:Index [/home/aaron/projects/path-toolkit/benchmark/10-pre-get-dot-index.js]...
[14:21:54]    tk#get x 7,906,028 ops/sec ±0.27% (103 runs sampled)
[14:21:59]    lodash#get x 3,598,017 ops/sec ±0.31% (99 runs sampled)
[14:21:59] Fastest test is tk#get at 2.2x faster than lodash#get
[14:21:59] Benchmarking benchmark/20-run-get-dot-prop.js
[14:21:59] Running suite Runtime:Get:Dot:Property [/home/aaron/projects/path-toolkit/benchmark/20-run-get-dot-prop.js]...
[14:22:05]    tk#get x 5,389,082 ops/sec ±0.40% (97 runs sampled)
[14:22:10]    tkNoCache#get x 2,222,401 ops/sec ±0.27% (98 runs sampled)
[14:22:16]    keypather#get x 56,231 ops/sec ±2.70% (95 runs sampled)
[14:22:21]    lodash#get x 547,708 ops/sec ±0.45% (102 runs sampled)
[14:22:27]    native#dot x 39,917,116 ops/sec ±0.26% (99 runs sampled)
[14:22:27] Fastest test is native#dot at 7.4x faster than tk#get
[14:22:27] Benchmarking benchmark/30-pre-get-dot-prop.js
[14:22:27] Running suite Precompiled:Get:Dot:Property [/home/aaron/projects/path-toolkit/benchmark/30-pre-get-dot-prop.js]...
[14:22:32]    tk#get-tokenized x 6,308,741 ops/sec ±1.05% (99 runs sampled)
[14:22:38]    lodash#get x 3,211,907 ops/sec ±0.35% (94 runs sampled)
[14:22:38] Fastest test is tk#get-tokenized at 1.96x faster than lodash#get
[14:22:38] Benchmarking benchmark/40-run-get-bracket-index.js
[14:22:38] Running suite Runtime:Get:Bracket:Index [/home/aaron/projects/path-toolkit/benchmark/40-run-get-bracket-index.js]...
[14:22:43]    tk#get x 5,647,539 ops/sec ±0.40% (98 runs sampled)
[14:22:49]    keypather#get x 18,892 ops/sec ±1.02% (96 runs sampled)
[14:22:54]    lodash#get x 1,075,635 ops/sec ±0.66% (102 runs sampled)
[14:22:54] Fastest test is tk#get at 5.3x faster than lodash#get
[14:22:54] Benchmarking benchmark/41-run-get-bracket-index-array.js
[14:22:54] Running suite Run:Get:Bracket:Index:Array [/home/aaron/projects/path-toolkit/benchmark/41-run-get-bracket-index-array.js]...
[14:23:00]    tk#get x 1,152,438 ops/sec ±0.32% (101 runs sampled)
[14:23:05]    tk#get-simplified x 1,135,275 ops/sec ±0.33% (98 runs sampled)
[14:23:05] Fastest test is tk#get at 1.02x faster than tk#get-simplified
[14:23:05] Benchmarking benchmark/42-run-get-bracket-index-sequence.js
[14:23:05] Running suite Run:Get:Bracket:Index:Sequence [/home/aaron/projects/path-toolkit/benchmark/42-run-get-bracket-index-sequence.js]...
[14:23:11]    tk#get x 1,367,055 ops/sec ±1.07% (93 runs sampled)
[14:23:16]    tk#get-simplified x 1,369,492 ops/sec ±0.31% (101 runs sampled)
[14:23:16] Fastest test is tk#get-simplified at 1.00x faster than tk#get
[14:23:16] Benchmarking benchmark/50-pre-get-bracket-index.js
[14:23:16] Running suite Precompiled:Get:Bracket:Index [/home/aaron/projects/path-toolkit/benchmark/50-pre-get-bracket-index.js]...
[14:23:22]    tk#get-tokenized x 6,667,096 ops/sec ±0.20% (100 runs sampled)
[14:23:22] Benchmarking benchmark/51-pre-get-bracket-index-array.js
[14:23:22] Running suite Precompiled:Get:Bracket:Index:Array [/home/aaron/projects/path-toolkit/benchmark/51-pre-get-bracket-index-array.js]...
[14:23:27]    tk#get-tokenized x 1,320,627 ops/sec ±0.23% (103 runs sampled)
[14:23:27] Benchmarking benchmark/52-pre-get-bracket-index-sequence.js
[14:23:27] Running suite Precompiled:Get:Bracket:Index:Sequence [/home/aaron/projects/path-toolkit/benchmark/52-pre-get-bracket-index-sequence.js]...
[14:23:33]    tk#get-tokenized x 2,309,215 ops/sec ±0.35% (101 runs sampled)
[14:23:33] Benchmarking benchmark/60-run-get-bracket-prop.js
[14:23:33] Running suite Runtime:Get:Bracket:Property [/home/aaron/projects/path-toolkit/benchmark/60-run-get-bracket-prop.js]...
[14:23:38]    tk#get x 1,149,577 ops/sec ±0.23% (100 runs sampled)
[14:23:44]    keypather#get x 19,143 ops/sec ±5.29% (89 runs sampled)
[14:23:49]    lodash#get x 610,821 ops/sec ±0.43% (100 runs sampled)
[14:23:49] Fastest test is tk#get at 1.88x faster than lodash#get
[14:23:49] Benchmarking benchmark/61-run-get-bracket-prop-array.js
[14:23:49] Running suite Run:Get:Bracket:Property:Array [/home/aaron/projects/path-toolkit/benchmark/61-run-get-bracket-prop-array.js]...
[14:23:55]    tk#get x 248,574 ops/sec ±1.07% (101 runs sampled)
[14:24:00]    tk#get-simplified x 247,281 ops/sec ±0.89% (100 runs sampled)
[14:24:00] Fastest test is tk#get at 1.01x faster than tk#get-simplified
[14:24:00] Benchmarking benchmark/62-run-get-bracket-prop-sequence.js
[14:24:00] Running suite Run:Get:Bracket:Property:Sequence [/home/aaron/projects/path-toolkit/benchmark/62-run-get-bracket-prop-sequence.js]...
[14:24:06]    tk#get x 337,746 ops/sec ±1.69% (97 runs sampled)
[14:24:11]    tk#get-simplified x 339,037 ops/sec ±0.38% (98 runs sampled)
[14:24:11] Fastest test is tk#get-simplified at 1.00x faster than tk#get
[14:24:11] Benchmarking benchmark/65-run-get-place-prop.js
[14:24:11] Running suite Runtime:Get:Placeholder:Property [/home/aaron/projects/path-toolkit/benchmark/65-run-get-place-prop.js]...
[14:24:17]    tk#get x 760,163 ops/sec ±0.36% (100 runs sampled)
[14:24:17] Benchmarking benchmark/67-run-get-eval-prop.js
[14:24:17] Running suite Runtime:Get:EvalProperty [/home/aaron/projects/path-toolkit/benchmark/67-run-get-eval-prop.js]...
[14:24:22]    tk#get x 642,939 ops/sec ±0.32% (95 runs sampled)
[14:24:22] Benchmarking benchmark/70-pre-get-bracket-prop.js
[14:24:22] Running suite Precompiled:Get:Bracket:Property [/home/aaron/projects/path-toolkit/benchmark/70-pre-get-bracket-prop.js]...
[14:24:28]    tk#get-tokenized x 1,190,951 ops/sec ±0.21% (103 runs sampled)
[14:24:28] Benchmarking benchmark/71-pre-get-bracket-prop-array.js
[14:24:28] Running suite Precompiled:Get:Bracket:Property:Array [/home/aaron/projects/path-toolkit/benchmark/71-pre-get-bracket-prop-array.js]...
[14:24:34]    tk#get-tokenized x 244,416 ops/sec ±3.51% (91 runs sampled)
[14:24:39]    tk#get-tokenized-simplified x 262,227 ops/sec ±0.44% (98 runs sampled)
[14:24:39] Fastest tests are tk#get-tokenized-simplified,tk#get-tokenized
[14:24:39] Benchmarking benchmark/72-pre-get-bracket-prop-sequence.js
[14:24:39] Running suite Precompiled:Get:Bracket:Property:Sequence [/home/aaron/projects/path-toolkit/benchmark/72-pre-get-bracket-prop-sequence.js]...
[14:24:45]    tk#get-tokenized x 414,399 ops/sec ±0.41% (97 runs sampled)
[14:24:50]    tk#get-tokenized-simplified x 407,487 ops/sec ±1.72% (100 runs sampled)
[14:24:50] Fastest test is tk#get-tokenized at 1.02x faster than tk#get-tokenized-simplified
[14:24:50] Benchmarking benchmark/75-pre-get-place-prop.js
[14:24:50] Running suite Precompiled:Get:Placeholder:Property [/home/aaron/projects/path-toolkit/benchmark/75-pre-get-place-prop.js]...
[14:24:56]    tk#get-tokenized x 801,982 ops/sec ±1.08% (96 runs sampled)
[14:24:56] Benchmarking benchmark/77-pre-get-eval-prop.js
[14:24:56] Running suite Precompiled:Get:EvalProperty [/home/aaron/projects/path-toolkit/benchmark/77-pre-get-eval-prop.js]...
[14:25:01]    tk#get x 544,187 ops/sec ±0.40% (97 runs sampled)
[14:25:01] Benchmarking benchmark/80-run-get-fn-prop.js
[14:25:01] Running suite Runtime:Get:FunctionCall:Property [/home/aaron/projects/path-toolkit/benchmark/80-run-get-fn-prop.js]...
[14:25:07]    tk#get        () x 969,116 ops/sec ±0.30% (100 runs sampled)
[14:25:13]    keypather#get () x 26,966 ops/sec ±1.78% (94 runs sampled)
[14:25:18]    tk#get        (arg) x 773,716 ops/sec ±0.46% (101 runs sampled)
[14:25:24]    keypather#get (arg) x 21,637 ops/sec ±1.68% (94 runs sampled)
[14:25:24] Fastest test is tk#get        () at 1.25x faster than tk#get        (arg)
[14:25:24] Benchmarking benchmark/82-pre-get-fn-prop.js
[14:25:24] Running suite Precompiled:Get:FunctionCall:Property [/home/aaron/projects/path-toolkit/benchmark/82-pre-get-fn-prop.js]...
[14:25:29]    tk#get        () x 1,010,303 ops/sec ±0.32% (100 runs sampled)
[14:25:35]    tk#get        (arg) x 681,815 ops/sec ±0.68% (94 runs sampled)
[14:25:35] Fastest test is tk#get        () at 1.48x faster than tk#get        (arg)
[14:25:35] Benchmarking benchmark/90-set.js
[14:25:35] Running suite Dot Notation: Set [/home/aaron/projects/path-toolkit/benchmark/90-set.js]...
[14:25:40]    tk#set x 2,313,048 ops/sec ±0.54% (97 runs sampled)
[14:25:46]    tk#set-tokenized x 2,703,359 ops/sec ±0.25% (102 runs sampled)
[14:25:51]    keypather#set x 27,413 ops/sec ±2.31% (89 runs sampled)
[14:25:57]    lodash#set x 284,059 ops/sec ±0.86% (99 runs sampled)
[14:25:57] Fastest test is tk#set-tokenized at 1.17x faster than tk#set
[14:25:57] Benchmarking benchmark/91-tk.js
[14:25:57] Running suite tk [/home/aaron/projects/path-toolkit/benchmark/91-tk.js]...
[14:26:02]    simple path - dot only x 3,343,201 ops/sec ±0.48% (100 runs sampled)
[14:26:08]    simple path - specials x 1,488,419 ops/sec ±0.23% (101 runs sampled)
[14:26:13]    simple path - 1 placeholder x 812,573 ops/sec ±2.16% (100 runs sampled)
[14:26:19]    simple path - 2 placeholders x 696,499 ops/sec ±1.91% (95 runs sampled)
[14:26:25]    simple path - 1 context prefix x 1,281,707 ops/sec ±0.96% (97 runs sampled)
[14:26:30]    function execution - no fn args x 731,799 ops/sec ±2.00% (98 runs sampled)
[14:26:36]    function execution - one fn arg x 592,529 ops/sec ±1.57% (97 runs sampled)
[14:26:41]    indirect property reference x 424,922 ops/sec ±0.42% (100 runs sampled)
[14:26:41] Fastest test is simple path - dot only at 2.2x faster than simple path - specials
[14:26:41] Benchmarking benchmark/99-lexer.js
[14:26:41] Running suite Lexing [/home/aaron/projects/path-toolkit/benchmark/99-lexer.js]...
[14:26:47]    tk#getTokens-dot x 2,009,902 ops/sec ±1.65% (98 runs sampled)
[14:26:52]    esprima#tokenize-dot x 224,583 ops/sec ±0.71% (99 runs sampled)
[14:26:58]    tk#getTokens-bracket x 122,959 ops/sec ±0.44% (99 runs sampled)
[14:27:04]    esprima#tokenize-bracket x 155,083 ops/sec ±0.55% (97 runs sampled)
[14:27:09]    tk#getTokens-paren x 87,070 ops/sec ±0.30% (102 runs sampled)
[14:27:15]    esprima#tokenize-paren x 125,871 ops/sec ±0.39% (99 runs sampled)
[14:27:15] Fastest test is tk#getTokens-dot at 8.9x faster than esprima#tokenize-dot
[14:27:15] Benchmarking 25 items
[14:27:15] Finished 'benchmark' after 5.9 min
```