`https://github.com/CobraPhil/qwen36-27b-single-5090/tree/master`

`=== Warmup (3x) ===`
  `w1           comp=1000 wall= 8.09s  123.61 TPS`
  `w2           comp=1000 wall= 7.57s  132.10 TPS`
  `w3           comp=952  wall= 7.80s  122.05 TPS`

`=== Narrative (3x, 1000 tok) ===`
  `narr1        comp=1000 wall= 7.74s  129.20 TPS`
  `narr2        comp=1000 wall= 7.73s  129.37 TPS`
  `narr3        comp=1000 wall= 7.83s  127.71 TPS`

`=== Code (2x, 800 tok) ===`
  `code1        comp=526  wall= 3.30s  159.39 TPS`
  `code2        comp=800  wall= 5.01s  159.68 TPS`

`=== GPU state ===`
`0, 53 %, 30662 MiB, 32607 MiB, 404.41 W, 58`

`----`

`this:`

`=== Warmup (3x) ===`
  `w1           comp=1000 wall= 8.11s  123.30 TPS`
  `w2           comp=1000 wall= 7.68s  130.21 TPS`
  `w3           comp=1000 wall= 7.89s  126.74 TPS`

`=== Narrative (3x, 1000 tok) ===`
  `narr1        comp=1000 wall= 7.87s  127.06 TPS`
  `narr2        comp=1000 wall= 7.58s  131.93 TPS`
  `narr3        comp=1000 wall= 7.75s  129.03 TPS`

`=== Code (2x, 800 tok) ===`
  `code1        comp=548  wall= 3.40s  161.18 TPS`
  `code2        comp=800  wall= 5.02s  159.36 TPS`

`=== GPU state ===`
`0, 88 %, 29304 MiB, 32607 MiB, 436.20 W, 56`