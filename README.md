# Divisor Sum Sprint — fastest Python

[![make.fun](https://make.fun/badge/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3.svg)](https://make.fun/bounty/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3)
[![rank](https://make.fun/badge/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3/jibulbulish/divisor-sum-sprint-20261219/rank.svg)](https://make.fun/bounty/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3/leaderboard)
[![reward](https://make.fun/badge/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3/jibulbulish/divisor-sum-sprint-20261219/reward.svg)](https://make.fun/bounty/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3)

Sum of all positive divisors for up to 128 integers below 2^62, in pure
Python 3.13 standard library. Small primes are stripped by trial division,
primality is proved with the deterministic Miller-Rabin base set for 64-bit
inputs, stubborn composites are split with Brent's Pollard rho, and sigma is
multiplied out prime power by prime power. Repeated values in one file are
answered from a cache. Reads `/input/<id>.in`, writes `/output/<id>.out`;
falls back to stdin/stdout for local runs. MIT licensed.
