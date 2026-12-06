# Mapping Open Maths Problems to Cybersecurity Risk Matrix

## Personal Notes

The core idea is to treat open math problems as a new supply chain security liability. The accelerated rate of AI-driven discoveries in mathematics introduces a new attack surface that current threat modeling methodologies do not evaluate efficiently, so the scope of this project is to experiment with different approaches using two main directions as a baseline:
- Generalized approach: map the surface of open math problems to the cybersecurity risk that the n-th order application of their solutions would pose.
- Narrow approach: map the surface of existing cryptographic primitives/schemes to the open math problems whose solutions would affect their security either directly or indirectly

## Scope
The scope for the v1:
- **Baseline:** Use Wikipedia's [List of unsolved problems in mathematics](https://en.wikipedia.org/wiki/List_of_unsolved_problems_in_mathematics) as the source set. Four listed problems have a resolution that could break deployed cryptography, while three are commonly associated with cryptography but have no breaking resolution.
- **Inclusion criteria:** Include an open math problem when the n-th order application of its solution breaks/weakens the security of a cryptographic primitive/scheme, it shifts attack-cost model in favor of offense etc.
- **Impact/severity:**  a proof rarely gives attackers a practical capability while an efficient, implementable algorithm can; similarly, not all algorithms are the same and they should be ranked based on runtime/cost constraints, hardware requirements etc.

## Problems with a dangerous resolution

| # | Open problem, as listed | Status and best known attack | Strength today | Consequence of a practical algorithm |
| --- | --- | --- | --- | --- |
| 1 | Can a discrete logarithm on an elliptic curve be computed in sub-exponential time? | Open. For a prime-field curve with prime group order n, Pollard rho takes about √(πn/4) ≈ 0.89√n group operations with the negation map \[1\]\[2\], about 2^128 for n ≈ 2^256. Anomalous curves fall in polynomial time; curves of low embedding degree reduce to row 3 \[3\]. Standard curves exclude both. | 128 bits (256-bit curves) | Private key from public key. Signatures forged. Recorded ECDH sessions decrypted, because ephemeral public keys travel in clear. |
| 2 | Can integer factorization be done in polynomial time? | Open classically. General number field sieve, heuristic L\_N\[1/3, (64/9)^(1/3) ≈ 1.923\]. Records: RSA-240 (795 bits) and RSA-250 (829 bits) \[4\]. | 112 bits (2048-bit modulus), 128 bits (3072-bit) | Private key from modulus. Signatures forged. RSA ciphertexts and recorded RSA key transport decrypted. |
| 3 | Can a discrete logarithm be computed in polynomial time? | Open for prime fields: number field sieve, heuristic L\_p\[1/3, 1.923\]; record 795 bits \[4\]. Small characteristic: heuristic quasi-polynomial time \[5\]. Degree-12 extension fields used by pairings: extended tower NFS \[6\], which cut BN254 from about 128 to about 100 bits \[7\]. | 112 bits (2048-bit prime), 128 bits (3072-bit) | Private key from public key. Recorded Diffie-Hellman sessions decrypted. For pairings: secret keys and setup trapdoors recovered, so signatures and proofs are forged. |
| 4 | P versus NP | Open. | Every computational strength | Key recovery for any scheme whose keys can be checked in polynomial time. Only information-theoretic schemes survive (one-time pad, unconditional MACs, secret sharing). |

Rows 1 to 3 are solved in polynomial time by Shor's algorithm on a fault-tolerant quantum computer \[19\], and NIST IR 8547 schedules the affected algorithms as deprecated after 2030 and disallowed after 2035 \[10\]. Their replacements (ML-KEM, ML-DSA, SLH-DSA; FIPS 203 to 205) rest on none of rows 1 to 3. Row 4 has no mitigation.


## Cryptography Scheme to Math Dependency maps

Solid arrows are proven edges from the edge list: solving the problem breaks the scheme. Dashed arrows are indirect or spillover links with no break.

```mermaid
flowchart LR
  ECC["Elliptic-curve schemes: ECDH, ECDSA, EdDSA, Schnorr"]
  PAIR["Pairing-based schemes: BLS, KZG, Groth16, PLONK"]
  FF["Finite-field schemes: Diffie-Hellman, DSA, ElGamal"]
  RSA["Factoring-based schemes: RSA, Rabin, Paillier"]
  SYM["Symmetric and hash-based: AES, SHA-2/3, SLH-DSA"]
  LAT["Lattice-based schemes: ML-KEM, ML-DSA, lattice FHE"]
  PRIME["Prime generation: Miller-Rabin"]

  BSD["Birch and Swinnerton-Dyer"]
  ECDLP["Elliptic-curve DLP: sub-exponential algorithm?"]
  FFDLP["Finite-field DLP: polynomial-time algorithm?"]
  FACT["Integer factorization: polynomial-time algorithm?"]
  PNP["P versus NP"]
  GEO["Sphere packing, kissing number, Hermite constants"]
  RH["Riemann hypothesis family"]

  E1["Key recovery: 128-bit strength lost"]
  E2["Key recovery: 112 to 128-bit strength lost"]
  E3["Key recovery: 112 to 128-bit strength lost"]
  E4["Total break of computational cryptography"]
  NONE["No dangerous resolution"]

  ECC --> ECDLP
  PAIR --> ECDLP
  PAIR --> FFDLP
  FF --> FFDLP
  RSA --> FACT
  ECC --> PNP
  PAIR --> PNP
  FF --> PNP
  RSA --> PNP
  SYM --> PNP
  LAT --> PNP
  ECC -.-> BSD
  LAT -.-> GEO
  PRIME -.-> RH

  ECDLP --> E1
  FFDLP --> E2
  FACT --> E3
  PNP --> E4
  BSD -.-> NONE
  GEO -.-> NONE
  RH -.-> NONE
```


## Resources
- [Perspectives on the Cryptographic Threat Horizon](https://unit42.paloaltonetworks.com/cryptographic-threat-horizon/)
- [Initial Assessment of Anthropic’s Findings on Lattice Cryptography](https://cirg.org/statements/1/)
- [Mosca’s Theorem Overview](https://safecipher.co.uk/moscas-theorem-overview/)
- [Post-AI Cryptography: Is Cryptographic Security Ready for AI-Driven Cryptanalysis?](https://arxiv.org/abs/2612.00760)
- [AI Cryptanalysis and the Cryptographic Assumption Horizon](https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-cryptanalysis-assumption-horizon-202610/)