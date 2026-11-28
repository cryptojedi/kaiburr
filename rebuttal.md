We would like to thank the reviewers for their detailed and thoughtful
comments.  Please find below replies to the questions and most important
concerns.

Keeping q and n: The motivation of the paper is not to design the best (for
some definition) MLWE-based KEM, but to investigate how to scale ML-KEM with
minimal changes. This allows existing implementations in hardware or software
to share large parts of code and, for formally verified implementations, also
proofs between ML-KEM and Kaiburr.  Most importantly this includes the
typically highly optimized polynomial arithmetic. In the same spirit of
staying close to ML-KEM, we also decided not to go for ternary noise (CBD1),
which is more likely to require a different security analysis.

Anomalies for Kaiburr-4608 and Kaiburr-6144: We thank Reviewer B for pointing
this out. We have identified the cause of the anomalies: the estimator's dual
and dual-hybrid code limits the block size to the number of samples, not to
the lattice dimension. This limit only matters for Kaiburr-4608 and
Kaiburr-6144, where the optimal BKZ block size is larger than the number of
samples. It is also in the upstream lattice-estimator, and we will report it.
We have made the necessary fixes. With the corrected estimator, the cheapest
attack on Kaiburr-4608 and Kaiburr-6144 is the dual-hybrid attack, at 2^1193.9
and 2^1593.6. This is 87 and 123 bits below our Core-SVP estimates.
Kaiburr-1792 remains unchanged. We will revise Table 3 and remove the claim
that BDD is the cheapest attack.

Hybrid relying entirely on lattice assumptions: We agree that the hybrid does
not protect against a general break of LWE, and that if the structured
component breaks, only the smaller FrodoKEM set remains. We will make this
trade-off explicit in the recommendation, not only in the discussion. For
users/developers who also want protection against a general LWE break, Section
8 already suggests adding X25519 or HQC-3; we will emphasize this more.

Exact version of FrodoKEM: We benchmarked standard (salted) FrodoKEM, but
Table 4 listed eFrodoKEM's ciphertext sizes. We will correct them (e.g., 9,752
bytes for FrodoKEM-640). Public keys are identical in both variants, so our
parameter selection is unchanged. We compared Kaiburr against FrodoKEM-SHAKE
so that all schemes use the same symmetric primitives, which isolates the cost
of the lattice arithmetic. We agree with Reviewer A that hardware acceleration
for AES (AES-NI) on Intel is a part of the comparison and we will add the
FrodoKEM-AES results for completeness. For reference, it is about 2× faster
than FrodoKEM-SHAKE; Kaiburr-1792 remains about 10× faster than
FrodoKEM-640-AES, and FrodoKEM-976 + Kaiburr-1792 remains about 1.7× faster
than FrodoKEM-1344 in both variants.

Hybrid implementation: We implemented a FrodoKEM-976 + Kaiburr-1792 hybrid
with the key combiner of NIST SP 800-227 i.e. SHA3-256 over both shared
secrets, both public keys, and both ciphertexts. On Skylake, the hybrid takes
8.49M / 9.16M / 9.01M cycles for key generation / encapsulation /
decapsulation. We will update the paper to include these results.
