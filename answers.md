# CMPS 2200 Recitation 10

## Answers

**Name:** Zack Mitra

Place all written answers from `recitation-10.md` here for easier grading.



- **1) (3 pts)** In star contraction, what is the probability that a vertex $v$ with degree $d$ is removed?

Probability all neighbors d choose tails is (1/2)^d
So the probability that at least one neighbor chooses heads is 1 - (1/2)^d

Therefore: Probability that v chooses tails is P = (1/2)(1 - (1/2)^d)


- **2) (2 pts)** Suppose I come up with a contraction algorithm that is guaranteed to reduce $|V|$ by 5 at each iteration. In Big-Oh notation, what is the worst-case number of iterations this contraction algorithm will have?

If we have initial vertices n then after one iteration there is n - 5 rhen n- 10 so after t iterations n - 5t

n - 5t <= 1

t >= (n-1) / 5

So O(|V|)