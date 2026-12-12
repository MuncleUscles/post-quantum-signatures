# Exact retry-cap allocation for heterogeneous signing jobs

For jobs with equal per-attempt work, let r_i in [0,1) be the rejection probability of job i. Attempt outcomes are independent across jobs and within a job. Allocate integer caps c_i >= 1 and sum c_i = B. The probability all jobs succeed is the product of 1-r_i^c_i.

Start with cap one per job. For each remaining attempt, choose a job with maximum ratio (1-r_i^(c_i+1))/(1-r_i^c_i). The ratio is 1 + (1-r_i) r_i^c_i/(1-r_i^c_i). It decreases weakly as c_i grows because x/(1-x) increases with x and r_i^c_i decreases. Hence each job offers a sorted stream of multiplicative improvements. Any feasible cap selects a prefix from every stream. Taking the largest available head repeatedly picks a globally largest remaining value, since every unexposed improvement is bounded by its stream head. The product of the globally largest B-n values upper-bounds every feasible product, and the greedy allocation attains it. Ties can be broken by job index. A heap uses O(n) memory and O(n + (B-n) log n) comparisons after heap construction.

This extends the [balanced-retry-cap direction](https://github.com/MuncleUscles/post-quantum-signatures/pulls?q=is%3Apr+balanced+retry) to heterogeneous retries. For example, with rejection probabilities 1/5, 1/2 and 4/5 and budget 8, greedy can allocate (2, 2, 4). Uniform caps can waste attempts on a job that rarely rejects. The model applies only where profiles really have the same per-attempt work and fixed, independent success probabilities. Caps are reserved in advance. Reassigning unused attempts after early success is a different problem.

Replay with Python 3. The exact Fraction oracle compares greedy with exhaustive static allocations across small heterogeneous instances.
~~~python
from fractions import Fraction as F
from itertools import product
from math import prod

def score(rs, cs):
    return prod(1-r**c for r,c in zip(rs,cs))

def greedy(rs, total):
    cs = [1]*len(rs)
    for _ in range(total-len(rs)):
        i = max(range(len(rs)), key=lambda i:
                (1-rs[i]**(cs[i]+1))/(1-rs[i]**cs[i]))
        cs[i] += 1
    return cs

def allocations(total, jobs):
    if jobs == 1:
        yield (total,)
    else:
        for first in range(1,total-jobs+2):
            for tail in allocations(total-first,jobs-1):
                yield (first,)+tail

for jobs in range(1,5):
    for rs in product([F(0),F(1,5),F(1,2),F(4,5)],repeat=jobs):
        for total in range(jobs,jobs+6):
            assert score(rs,greedy(rs,total)) == max(
                score(rs,cs) for cs in allocations(total,jobs))
print(greedy([F(1,5),F(1,2),F(4,5)],8))
~~~
