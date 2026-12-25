---
title: "Gamma: Encrypted AMM with Concentrated Liquidity"

authors:
  - Jung Hee Cheon
  - Kevin Choi
  - me
  - Taeseong Kim
  - Junho Lee

date: "2026-12-25T00:00:00Z"
publishDate: "2026-12-25T00:00:00Z"

publication_types: ["article"]

peer_reviewed: false
open_access: true
share: false

abstract: |
  Gamma is a privacy-preserving automated market maker (AMM) combining single-trade privacy with concentrated liquidity. It evaluates the concentrated-liquidity logic of Uniswap v3/v4 using CKKS homomorphic encryption, exploiting SIMD parallelism to handle many price intervals efficiently. The work develops high-precision encrypted comparison, inversion, lookup, and bootstrapping methods for this application. The reported single-GPU implementation processes a trade in 86.4 ms at 64-bit precision with 1,024 price intervals, and the 256-bit extension processes a trade in 179.4 ms.

summary: "A privacy-preserving automated market maker combining single-trade privacy with concentrated liquidity using high-precision CKKS."

tags:
  - Homomorphic Encryption
  - CKKS
  - Privacy-Preserving Finance

featured: false

links:
  - type: pdf
    url: https://eprint.iacr.org/2026/3567.pdf
  - type: custom
    label: IACR ePrint
    url: https://eprint.iacr.org/2026/3567

image:
  caption: ''
  focal_point: ''
  preview_only: false

projects: []
slides: ""
---
