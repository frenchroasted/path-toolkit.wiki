## Results from running performance benchmark script on a 5-year-old Ubuntu laptop

```
aaron@aaron-laptop:~/projects/path-toolkit$ ./node_modules/gulp/bin/gulp.js benchmark
[10:04:00] Using gulpfile ~/projects/path-toolkit/gulpfile.js
[10:04:00] Starting 'dist'...
[10:04:02] Distributing index.js.map
[10:04:02] Distributing dist/path-toolkit-min.js.map
[10:04:02] Distributing dist/path-toolkit.js
[10:04:02] Distributing dist/path-toolkit-min.js
[10:04:02] Distributing index.js
[10:04:02] Distributing 5 items
[10:04:02] Finished 'dist' after 2 s
[10:04:02] Starting 'benchmark'...
[10:04:02] Benchmarking benchmark/00-run-get-dot-index.js
[10:04:02] Running suite Runtime:Get:Dot:Index [/home/aaron/projects/path-toolkit/benchmark/00-run-get-dot-index.js]...
[10:04:08]    tk#get x 8,463,079 ops/sec ±0.23% (99 runs sampled)
[10:04:14]    tkNoCache#get x 1,729,993 ops/sec ±0.37% (95 runs sampled)
[10:04:19]    keypather#get x 115,773 ops/sec ±0.39% (98 runs sampled)
[10:04:25]    lodash#get x 985,482 ops/sec ±0.36% (100 runs sampled)
[10:04:30]    mout#get x 2,522,722 ops/sec ±0.16% (101 runs sampled)
[10:04:36]    native x 35,304,586 ops/sec ±0.36% (96 runs sampled)
[10:04:36] Fastest test is native at 4.2x faster than tk#get
[10:04:36] Benchmarking benchmark/10-pre-get-dot-index.js
[10:04:36] Running suite Precompiled:Get:Dot:Index [/home/aaron/projects/path-toolkit/benchmark/10-pre-get-dot-index.js]...
[10:04:41]    tk#get x 6,384,235 ops/sec ±0.20% (101 runs sampled)
[10:04:47]    lodash#get x 2,513,723 ops/sec ±0.17% (102 runs sampled)
[10:04:47] Fastest test is tk#get at 2.5x faster than lodash#get
[10:04:47] Benchmarking benchmark/20-run-get-dot-prop.js
[10:04:47] Running suite Runtime:Get:Dot:Property [/home/aaron/projects/path-toolkit/benchmark/20-run-get-dot-prop.js]...
[10:04:52]    tk#get x 5,530,818 ops/sec ±0.32% (100 runs sampled)
[10:04:58]    tkNoCache#get x 1,643,178 ops/sec ±0.64% (98 runs sampled)
[10:05:03]    keypather#get x 114,276 ops/sec ±0.90% (97 runs sampled)
[10:05:09]    lodash#get x 488,085 ops/sec ±0.87% (101 runs sampled)
[10:05:14]    mout#get x 2,432,023 ops/sec ±0.53% (99 runs sampled)
[10:05:20]    native#dot x 45,051,716 ops/sec ±0.22% (102 runs sampled)
[10:05:20] Fastest test is native#dot at 8.1x faster than tk#get
[10:05:20] Benchmarking benchmark/30-pre-get-dot-prop.js
[10:05:20] Running suite Precompiled:Get:Dot:Property [/home/aaron/projects/path-toolkit/benchmark/30-pre-get-dot-prop.js]...
[10:05:25]    tk#get-tokenized x 5,283,997 ops/sec ±0.50% (101 runs sampled)
[10:05:31]    lodash#get x 2,435,509 ops/sec ±0.14% (98 runs sampled)
[10:05:31] Fastest test is tk#get-tokenized at 2.2x faster than lodash#get
[10:05:31] Benchmarking benchmark/40-run-get-bracket-index.js
[10:05:31] Running suite Runtime:Get:Bracket:Index [/home/aaron/projects/path-toolkit/benchmark/40-run-get-bracket-index.js]...
[10:05:36]    tk#get x 5,671,723 ops/sec ±0.31% (96 runs sampled)
[10:05:42]    keypather#get x 31,674 ops/sec ±1.26% (98 runs sampled)
[10:05:47]    lodash#get x 880,990 ops/sec ±0.47% (100 runs sampled)
[10:05:47] Fastest test is tk#get at 6.4x faster than lodash#get
[10:05:47] Benchmarking benchmark/41-run-get-bracket-index-array.js
[10:05:47] Running suite Run:Get:Bracket:Index:Array [/home/aaron/projects/path-toolkit/benchmark/41-run-get-bracket-index-array.js]...
[10:05:53]    tk#get x 902,918 ops/sec ±7.00% (92 runs sampled)
[10:05:58]    tk#get-simplified x 937,576 ops/sec ±0.29% (102 runs sampled)
[10:05:58] Fastest test is tk#get-simplified at 1.04x faster than tk#get
[10:05:58] Benchmarking benchmark/42-run-get-bracket-index-sequence.js
[10:05:58] Running suite Run:Get:Bracket:Index:Sequence [/home/aaron/projects/path-toolkit/benchmark/42-run-get-bracket-index-sequence.js]...
[10:06:04]    tk#get x 1,141,260 ops/sec ±2.55% (96 runs sampled)
[10:06:09]    tk#get-simplified x 1,169,643 ops/sec ±0.37% (101 runs sampled)
[10:06:09] Fastest test is tk#get-simplified at 1.02x faster than tk#get
[10:06:09] Benchmarking benchmark/50-pre-get-bracket-index.js
[10:06:09] Running suite Precompiled:Get:Bracket:Index [/home/aaron/projects/path-toolkit/benchmark/50-pre-get-bracket-index.js]...
[10:06:15]    tk#get-tokenized x 5,355,312 ops/sec ±0.30% (102 runs sampled)
[10:06:15] Benchmarking benchmark/51-pre-get-bracket-index-array.js
[10:06:15] Running suite Precompiled:Get:Bracket:Index:Array [/home/aaron/projects/path-toolkit/benchmark/51-pre-get-bracket-index-array.js]...
[10:06:20]    tk#get-tokenized x 1,138,186 ops/sec ±1.93% (95 runs sampled)
[10:06:20] Benchmarking benchmark/52-pre-get-bracket-index-sequence.js
[10:06:20] Running suite Precompiled:Get:Bracket:Index:Sequence [/home/aaron/projects/path-toolkit/benchmark/52-pre-get-bracket-index-sequence.js]...
[10:06:26]    tk#get-tokenized x 2,133,101 ops/sec ±0.15% (100 runs sampled)
[10:06:26] Benchmarking benchmark/60-run-get-bracket-prop.js
[10:06:26] Running suite Runtime:Get:Bracket:Property [/home/aaron/projects/path-toolkit/benchmark/60-run-get-bracket-prop.js]...
[10:06:31]    tk#get x 1,054,961 ops/sec ±0.13% (100 runs sampled)
[10:06:37]    keypather#get x 24,883 ops/sec ±1.55% (97 runs sampled)
[10:06:42]    lodash#get x 467,249 ops/sec ±1.13% (97 runs sampled)
[10:06:42] Fastest test is tk#get at 2.3x faster than lodash#get
[10:06:42] Benchmarking benchmark/61-run-get-bracket-prop-array.js
[10:06:42] Running suite Run:Get:Bracket:Property:Array [/home/aaron/projects/path-toolkit/benchmark/61-run-get-bracket-prop-array.js]...
[10:06:48]    tk#get x 312,195 ops/sec ±0.51% (97 runs sampled)
[10:06:53]    tk#get-simplified x 310,809 ops/sec ±0.52% (154 runs sampled)
[10:06:53] Fastest tests are tk#get,tk#get-simplified
[10:06:53] Benchmarking benchmark/62-run-get-bracket-prop-sequence.js
[10:06:53] Running suite Run:Get:Bracket:Property:Sequence [/home/aaron/projects/path-toolkit/benchmark/62-run-get-bracket-prop-sequence.js]...
[10:06:59]    tk#get x 422,429 ops/sec ±0.83% (100 runs sampled)
[10:07:05]    tk#get-simplified x 406,519 ops/sec ±1.65% (97 runs sampled)
[10:07:05] Fastest test is tk#get at 1.04x faster than tk#get-simplified
[10:07:05] Benchmarking benchmark/65-run-get-place-prop.js
[10:07:05] Running suite Runtime:Get:Placeholder:Property [/home/aaron/projects/path-toolkit/benchmark/65-run-get-place-prop.js]...
[10:07:10]    tk#get x 564,328 ops/sec ±0.64% (99 runs sampled)
[10:07:10] Benchmarking benchmark/67-run-get-eval-prop.js
[10:07:10] Running suite Runtime:Get:EvalProperty [/home/aaron/projects/path-toolkit/benchmark/67-run-get-eval-prop.js]...
[10:07:16]    tk#get x 515,116 ops/sec ±0.83% (99 runs sampled)
[10:07:16] Benchmarking benchmark/70-pre-get-bracket-prop.js
[10:07:16] Running suite Precompiled:Get:Bracket:Property [/home/aaron/projects/path-toolkit/benchmark/70-pre-get-bracket-prop.js]...
[10:07:21]    tk#get-tokenized x 1,000,058 ops/sec ±0.53% (98 runs sampled)
[10:07:21] Benchmarking benchmark/71-pre-get-bracket-prop-array.js
[10:07:21] Running suite Precompiled:Get:Bracket:Property:Array [/home/aaron/projects/path-toolkit/benchmark/71-pre-get-bracket-prop-array.js]...
[10:07:27]    tk#get-tokenized x 350,571 ops/sec ±1.35% (98 runs sampled)
[10:07:32]    tk#get-tokenized-simplified x 347,151 ops/sec ±0.56% (102 runs sampled)
[10:07:32] Fastest test is tk#get-tokenized at 1.01x faster than tk#get-tokenized-simplified
[10:07:32] Benchmarking benchmark/72-pre-get-bracket-prop-sequence.js
[10:07:32] Running suite Precompiled:Get:Bracket:Property:Sequence [/home/aaron/projects/path-toolkit/benchmark/72-pre-get-bracket-prop-sequence.js]...
[10:07:38]    tk#get-tokenized x 489,133 ops/sec ±0.36% (99 runs sampled)
[10:07:43]    tk#get-tokenized-simplified x 492,933 ops/sec ±0.40% (100 runs sampled)
[10:07:43] Fastest test is tk#get-tokenized-simplified at 1.01x faster than tk#get-tokenized
[10:07:43] Benchmarking benchmark/75-pre-get-place-prop.js
[10:07:43] Running suite Precompiled:Get:Placeholder:Property [/home/aaron/projects/path-toolkit/benchmark/75-pre-get-place-prop.js]...
[10:07:49]    tk#get-tokenized x 659,724 ops/sec ±1.35% (99 runs sampled)
[10:07:49] Benchmarking benchmark/77-pre-get-eval-prop.js
[10:07:49] Running suite Precompiled:Get:EvalProperty [/home/aaron/projects/path-toolkit/benchmark/77-pre-get-eval-prop.js]...
[10:07:54]    tk#get x 614,084 ops/sec ±0.37% (99 runs sampled)
[10:07:54] Benchmarking benchmark/80-run-get-fn-prop.js
[10:07:54] Running suite Runtime:Get:FunctionCall:Property [/home/aaron/projects/path-toolkit/benchmark/80-run-get-fn-prop.js]...
[10:08:00]    tk#get        () x 912,256 ops/sec ±0.66% (97 runs sampled)
[10:08:05]    keypather#get () x 85,695 ops/sec ±0.53% (98 runs sampled)
[10:08:11]    tk#get        (arg) x 738,955 ops/sec ±1.47% (97 runs sampled)
[10:08:16]    keypather#get (arg) x 46,760 ops/sec ±0.27% (98 runs sampled)
[10:08:16] Fastest test is tk#get        () at 1.23x faster than tk#get        (arg)
[10:08:16] Benchmarking benchmark/82-pre-get-fn-prop.js
[10:08:16] Running suite Precompiled:Get:FunctionCall:Property [/home/aaron/projects/path-toolkit/benchmark/82-pre-get-fn-prop.js]...
[10:08:22]    tk#get        () x 982,692 ops/sec ±0.61% (100 runs sampled)
[10:08:27]    tk#get        (arg) x 758,293 ops/sec ±0.49% (100 runs sampled)
[10:08:27] Fastest test is tk#get        () at 1.30x faster than tk#get        (arg)
[10:08:28] Benchmarking benchmark/90-set.js
[10:08:28] Running suite Dot Notation: Set [/home/aaron/projects/path-toolkit/benchmark/90-set.js]...
[10:08:33]    tk#set x 2,667,287 ops/sec ±0.48% (103 runs sampled)
[10:08:39]    tk#set-tokenized x 1,932,541 ops/sec ±1.23% (97 runs sampled)
[10:08:44]    keypather#set x 31,234 ops/sec ±1.65% (98 runs sampled)
[10:08:50]    lodash#set x 237,021 ops/sec ±0.46% (100 runs sampled)
[10:08:55]    mout#set x 258,911 ops/sec ±0.44% (97 runs sampled)
[10:08:55] Fastest test is tk#set at 1.38x faster than tk#set-tokenized
[10:08:55] Benchmarking benchmark/91-tk.js
[10:08:55] Running suite tk [/home/aaron/projects/path-toolkit/benchmark/91-tk.js]...
[10:09:01]    simple path - dot only x 4,343,358 ops/sec ±0.89% (90 runs sampled)
[10:09:06]    simple path - specials x 1,754,931 ops/sec ±0.29% (103 runs sampled)
[10:09:12]    simple path - 1 placeholder x 762,154 ops/sec ±2.11% (97 runs sampled)
[10:09:17]    simple path - 2 placeholders x 622,888 ops/sec ±1.03% (98 runs sampled)
[10:09:23]    simple path - 1 context prefix x 989,547 ops/sec ±1.06% (101 runs sampled)
[10:09:28]    function execution - no fn args x 736,750 ops/sec ±0.23% (98 runs sampled)
[10:09:34]    function execution - one fn arg x 588,937 ops/sec ±1.44% (99 runs sampled)
[10:09:40]    indirect property reference x 470,969 ops/sec ±0.35% (100 runs sampled)
[10:09:40] Fastest test is simple path - dot only at 2.5x faster than simple path - specials
[10:09:40] Benchmarking benchmark/99-lexer.js
[10:09:40] Running suite Lexing [/home/aaron/projects/path-toolkit/benchmark/99-lexer.js]...
[10:09:45]    tk#getTokens-dot x 1,169,669 ops/sec ±0.24% (101 runs sampled)
[10:09:51]    esprima#tokenize-dot x 273,221 ops/sec ±1.84% (98 runs sampled)
[10:09:56]    tk#getTokens-bracket x 121,083 ops/sec ±0.69% (98 runs sampled)
[10:10:02]    esprima#tokenize-bracket x 192,439 ops/sec ±0.68% (96 runs sampled)
[10:10:07]    tk#getTokens-paren x 82,580 ops/sec ±0.99% (96 runs sampled)
[10:10:13]    esprima#tokenize-paren x 157,154 ops/sec ±1.73% (101 runs sampled)
[10:10:13] Fastest test is tk#getTokens-dot at 4.3x faster than esprima#tokenize-dot
[10:10:13] Benchmarking 25 items
[10:10:13] Finished 'benchmark' after 6.22 min
```