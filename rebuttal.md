We thank the reviewers for their detailed and thoughtful
comments. Please find below replies to the most important
concerns.

Keeping q and n: The motivation of the paper is not to design the best 
MLWE-based KEM, but to investigate how to scale ML-KEM with
minimal changes. This allows existing implementations in hardware or software
to share large parts of code and, for formally verified implementations, also
proofs between ML-KEM and Kaiburr.  Most importantly, this includes the 
highly optimized polynomial arithmetic. Staying close to ML-KEM is 
also why we avoid ternary noise (CBD1), which would likely require a different 
security analysis.

Table 3 anomalies: We have identified the cause: the estimator's dual and 
dual-hybrid code limits the block size to the number of samples, not to the 
lattice dimension. It also affects the upstream lattice-estimator, and we 
will report it. With the corrections, the cheapest attack 
on Kaiburr-4608 and Kaiburr-6144 is the dual-hybrid attack, at 2^1193.9 and 2^1593.6. 
We will revise Table 3 and the BDD claim accordingly.

Decryption failure target: Kaiburr targets higher security of the underlying 
MLWE problem. We chose a decryption-failure target of 2^-128 because exploiting 
failures requires decryption queries. With at most 2^64 of them, the chance of 
observing even one failure stays below 2^-64, so Kaiburr's CCA security against 
failure attacks is at about NIST Level 1. We will separate the KEM's overall 
security target from the lattice margin and show where the failure probability 
enters the FO bound.

Compression: Removing compression costs nothing within our budget, since it 
would not allow a larger k for any set (Kaiburr-1792 and Kaiburr-4608 are limited by 
the failure probability, which compression worsens, and Kaiburr-6144 by the public 
key, which ML-KEM doesn't compress). The formally verified failure bound follows 
as a consequence and holds against an adversary who knows the secret key and chooses the message.

Lattice assumptions: We agree that the hybrid does
not protect against a general break of LWE, and that if the structured
component breaks, only the smaller FrodoKEM set remains. We will make this
trade-off explicit in the recommendation. For protection against a general LWE break, Section
8 already suggests adding X25519 or HQC-3; we will emphasize this.

Exact version of FrodoKEM: We benchmarked standard (salted) FrodoKEM, but
Table 4 listed eFrodoKEM's ciphertext sizes. We will correct them and also 
add the FrodoKEM-AES results. On Skylake, FrodoKEM-AES is 2.5–3.1× faster than FrodoKEM-SHAKE; 
Kaiburr-1792 remains 8.5–10× faster than FrodoKEM-640-AES.

Hybrid implementation: We implemented a FrodoKEM-976 + Kaiburr-1792 hybrid with 
the key combiner of NIST SP 800-227. On Skylake, it is 1.6–1.7× faster than FrodoKEM-1344 with SHAKE 
and 1.4–1.55× faster with AES, and uses 26% less peak stack.

Why not FrodoKEM-976 + ML-KEM-1024: If structured lattices are broken, 
both hybrids fall back to FrodoKEM-976. If lattice attacks improve in general, 
FrodoKEM-976 + Kaiburr-1792 survives much larger improvements, at a small cost 
in cycles and bandwidth. We will add this comparison to Section 8.

Reviewer C: The suffix is the lattice dimension 256k (Table 2).

AI statement: The EasyCrypt proofs of the correctness bounds were adapted from
a previous work to Kaiburr with the help of AI (Claude Opus 5.5). All proofs are 
machine-checked by EasyCrypt. The cross-check tests of Jasmin and C implementations
and ACC tests against a Python model were also generated using the same model. AI was
also used for grammar, spelling, and punctuation checks.
