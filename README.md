## Euclidean Space Tree Cover
Contributors: Yu Chen, Zihan Tan, Hangyu Xu

**Project Structure**
- `./upperbound/Two_Blocks.pdf`: An alternative construction of a constant-distortion $2$-tree cover in $\mathbb{R}^2$. A view of considering trees as "blocks" and "openings". Conducted by human and formalized by Astra-6.3.
- `./upperbound/K.pdf`: A constant-distortion upper bound for a $d$-tree cover in $\mathbb{R}^d$. A more refined "opening" assignment (to trees) strategy and analysis. Conducted by Astra-6.3.

- `./lowerbound/RobustCycle.pdf`: A polynomial-distortion lower bound for a $2$-tree cover in $\mathbb{R}^3$. Finding "robust cycles" on the "boundary" (hard pairs) of the first tree. Conducted by human.
- `./lowerbound/RobustCycleComplete.pdf`: Completes the proof of the conjectured topological proposition (Lemma 11 in `./lowerbound/RobustCycle.pdf`); Conducted by Astra-6.
- `./lowerbound/K.pdf`: A polynomial-distortion lower bound for a $(d-1)$-tree cover in $\mathbb{R}^d$. Iteratively finding the "boundary" of each new tree inside the shared "boundary" of the previous ones. Leverages the connection to Lebesgues’s covering dimension established by Artur Bikeev, Andrey Kupavskii, Maxim Turevskii (Theorem 6, https://arxiv.org/pdf/2508.16875). Conducted by Astra-6.

To be rewritten soon.