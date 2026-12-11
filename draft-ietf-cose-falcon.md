---
title: "FN-DSA for JOSE and COSE"
category: std

docname: draft-ietf-cose-falcon-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Security"
workgroup: "CBOR Object Signing and Encryption"
keyword:
 - JOSE
 - COSE
 - PQC
 - FN-DSA

venue:
  group: "CBOR Object Signing and Encryption"
  type: "Working Group"
  mail: "cose@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/cose/"
  github: "cose-wg/draft-ietf-cose-falcon"
  latest: "https://cose-wg.github.io/draft-ietf-cose-falcon/draft-ietf-cose-falcon.html"

author:
 -
    fullname: "Michael Prorock"
    organization: mesur.io
    email: "mprorock@mesur.io"
 -
    fullname: "Orie Steele"
    organization: Tradeverifyd
    email: "orie@or13.io"
 -
    fullname: Hannes Tschofenig
    organization: University of the Bundeswehr Munich
    abbrev: UniBw M.
    city: Neubiberg
    region: Bavaria
    country: Germany
    code: 85577
    email: hannes.tschofenig@gmx.net

contributor:
 -
    fullname: "Rafael Misoczki"
    organization: Google
    email: "rafaelmisoczki@google.com"
 -
    fullname: "Michael Osborne"
    organization: IBM
    email: "osb@zurich.ibm.com"
 -
    fullname: "Christine Cloostermans"
    organization: NXP
    email: "christine.cloostermans@nxp.com"

normative:
  RFC7515:
  RFC7517:
  RFC9052:
  RFC9053:
  RFC9054:
  RFC7518:
  I-D.draft-ietf-cose-dilithium: ML-DSA
  USNIST.FIPS.206:
    title: "Fast Fourier Transform over NTRU-Lattice-Based Digital Signature Algorithm"
    target: https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards

informative:
  IANA.jose: IANA.jose
  IANA.cose: IANA.cose
  I-D.ietf-cose-hash-envelope:
  I-D.draft-ietf-pquip-pqc-engineers:
  USNIST.FIPS.204:
    title: "Module-Lattice-Based Digital Signature Standard"
    target: https://doi.org/10.6028/NIST.FIPS.204
  USNIST.FIPS.205:
    title: "Stateless Hash-Based Digital Signature Standard"
    target: https://doi.org/10.6028/NIST.FIPS.205
  GPV08:
    title: "Trapdoors for Hard Lattices and New Cryptographic Constructions"
    author:
      - ins: C. Gentry
        name: Craig Gentry
      - ins: C. Peikert
        name: Chris Peikert
      - ins: V. Vaikuntanathan
        name: Vinod Vaikuntanathan
    date: 2008
    seriesinfo: "Proceedings of the 40th Annual ACM Symposium on Theory of Computing (STOC '08), pp. 197–206"
    target: https://doi.org/10.1145/1374376.1374407
    doi: 10.1145/1374376.1374407
    organization: "Association for Computing Machinery (ACM)"
    address: "New York, NY, USA"
  DP16:
    title: "Fast Fourier Orthogonalization"
    author:
      - ins: L. Ducas
        name: Léo Ducas
      - ins: T. Prest
        name: Thomas Prest
    date: 2016
    seriesinfo: "Proceedings of the 2016 ACM International Symposium on Symbolic and Algebraic Computation (ISSAC '16), pp. 191–198"
    target: https://doi.org/10.1145/2930889.2930923
    doi: 10.1145/2930889.2930923
    organization: "Association for Computing Machinery (ACM)"
    address: "New York, NY, USA"
  FGGJK26:
    title: "A Closer Look at Falcon"
    author:
      - ins: P.-A. Fouque
        name: Pierre-Alain Fouque
      - ins: P. Gajland
        name: Phillip Gajland
      - ins: H. de Groote
        name: Hubert de Groote
      - ins: J. Janneck
        name: Jonas Janneck
      - ins: E. Kiltz
        name: Eike Kiltz
    date: 2026-03
    seriesinfo:
      "Cryptology ePrint Archive": "Paper 2024/1769"
    refcontent: "Full version of a paper in the proceedings of EUROCRYPT 2026"
    target: https://eprint.iacr.org/2024/1769

--- abstract

This document specifies JSON Object Signing and Encryption (JOSE) and CBOR Object Signing and Encryption (COSE) serializations for FFT (fast-Fourier transform) over NTRU-Lattice-Based Digital Signature Algorithm (FN-DSA), a Post-Quantum Cryptography (PQC) digital signature scheme that US NIST is standardizing as FIPS 206.

It does not define new cryptographic primitives; rather, it specifies how existing FN-DSA mechanisms are serialized for use in JOSE and COSE. This document registers signature algorithms for JOSE and COSE, specifically `FN-DSA-512` and `FN-DSA-1024`.

--- middle

# Introduction

This document specifies JSON Object Signing and Encryption (JOSE) and CBOR Object Signing and Encryption (COSE) serializations for FFT (fast-Fourier transform) over NTRU-Lattice-Based Digital Signature Algorithm (FN-DSA), a Post-Quantum Cryptography (PQC) digital signature scheme that US NIST is standardizing as FIPS 206 {{USNIST.FIPS.206}}. At the time of writing, FIPS 206 has not yet been published.

FN-DSA (formerly known as Falcon) is a lattice-based digital signature scheme.
It follows the hash-and-sign design introduced by Gentry, Peikert, and Vaikuntanathan {{GPV08}}, instantiated over NTRU lattices.
FN-DSA uses fast Fourier sampling techniques {{DP16}} to make signature generation compact and efficient.
The security of FN-DSA relies on the hardness of the NTRU-ISIS problem, an inhomogeneous variant of the Short Integer Solution problem over NTRU lattices {{FGGJK26}}.

FN-DSA offers:

- Post-quantum security under the assumption that NTRU-ISIS remains hard.
- Compactness in key and signature size.
- Efficient operations (roughly O(n log n)).
- A requirement for careful implementation to avoid side-channel leakage (notably Gaussian sampling must be constant-time where applicable).

The sizes of public key, private key, and signature for the parameter sets are the same as in the original Falcon specification. The signature size is that of the fixed-length (padded) signature encoding:

| Parameter Set | Signature size (bytes) | Public Key size (bytes) | Private Key size (bytes) |
|---------------|-------------------------|---------------------------|----------------------------|
| FN-DSA-512    | 666                     | 897                       | 1281                       |
| FN-DSA-1024   | 1280                    | 1793                      | 2305                       |
{: #key-sizes align="left" title="Key Sizes for FN-DSA"}

For a detailed comparison of FN-DSA with ML-DSA {{USNIST.FIPS.204}} and SLH-DSA {{USNIST.FIPS.205}} see {{Section 11.3 of I-D.draft-ietf-pquip-pqc-engineers}}.

This document defines how FN-DSA is used with JSON Object Signing and Encryption (JOSE) {{RFC7515}} and CBOR Object Signing and Encryption (COSE) {{RFC9052}} {{RFC9053}}.

# Terminology

{::boilerplate bcp14-tagged}

# The FN-DSA Algorithm Family

The FN-DSA Signature Scheme is parameterized to support different security levels.

This document introduces the registration of the following algorithms in {{-IANA.jose}}:

| Name       | alg | Description |
|-------------|------|-------------|
| FN-DSA-512  | FN-DSA-512     | FN-DSA with parameter set 512 |
| FN-DSA-1024  | FN-DSA-1024     | FN-DSA with parameter set 1024 |
{: #jose-algorithms align="left" title="JOSE Algorithms for FN-DSA"}

This document introduces the registration of the following algorithms in {{-IANA.cose}}:

| Name       | alg | Description |
|-------------|------|-------------|
| FN-DSA-512  | TBD1 (-59) | CBOR Object Signing Algorithm for FN-DSA-512 |
| FN-DSA-1024  | TBD2 (-60) | CBOR Object Signing Algorithm for FN-DSA-1024 |
{: #cose-algorithms align="left" title="COSE Algorithms for FN-DSA"}

FN-DSA signatures have a fixed size. The signature value carried in a JWS or in a COSE signature structure uses the fixed-length (padded) signature encoding and is always 666 bytes long for FN-DSA-512 and 1280 bytes long for FN-DSA-1024 (see {{key-sizes}}). The variable-length signature encoding of the original Falcon specification is not used.

# FN-DSA Keys

The FN-DSA Algorithm Family uses the Algorithm Key Pair (AKP) key type, as defined in Section 3 of {{-ML-DSA}}.

The specific algorithms for FN-DSA, FN-DSA-512 and FN-DSA-1024, are defined in this document and are used in the `alg` value of an AKP key representation to specify the corresponding algorithm.

The public key parameter (`pub` in a JWK, label -1 in a COSE_Key) contains the encoded FN-DSA public key and the private key parameter (`priv` in a JWK, label -2 in a COSE_Key) contains the encoded FN-DSA private key, as defined in {{USNIST.FIPS.206}}. Their sizes are listed in {{key-sizes}}.

This differs from the use of the AKP key type for ML-DSA in {{-ML-DSA}}, where the private key parameter carries the seed from which the private key is derived. For FN-DSA, the private key parameter is not a seed: it MUST contain the encoded private key. The expanded form of the private key that an implementation may compute for signing (for example, the FFT representation of the basis or the LDL tree) is out of scope for this document.

Thumbprints for FN-DSA keys are computed according to the process described in Section 6 of {{-ML-DSA}}.

# Security Considerations

The security considerations of {{RFC7515}}, {{RFC7517}} and {{RFC9053}} apply to this specification as well.

A detailed security analysis of FN-DSA is beyond the scope of this specification; see {{USNIST.FIPS.206}} for additional details.

## Pre-Hash and Hashing Considerations

FN-DSA, as specified in {{USNIST.FIPS.206}}, supports both pure and pre-hash
modes. This document specifies only the pure mode of FN-DSA for use with JOSE
and COSE.

This document does not define or register separate `HashFN-DSA` algorithm
identifiers for JOSE or COSE. Doing so would require distinct algorithm
registrations and would introduce additional implementation and interoperability
complexity. The algorithm identifiers defined in this document therefore refer
only to the pure FN-DSA variants.

For many COSE use cases, this restriction is acceptable because the
application can already structure the signed content in a way that limits the
amount of data processed directly by the signature algorithm. In particular,
applications that need to sign large payloads, detached content, or remotely
held content may use the COSE Hash Envelope mechanism
{{I-D.ietf-cose-hash-envelope}}.

Hash Envelope can provide operational properties similar to those sought from a
pre-hash signature mode, such as reduced data transfer to a signer, reduced
buffering requirements, and simplified remote-signing workflows. However, Hash
Envelope is not cryptographically identical to a standardized pre-hash variant
of FN-DSA. In Hash Envelope, a digest is carried and signed at the COSE layer,
whereas in a pre-hash signature algorithm the hashing step is part of the
algorithm definition itself.

Applications that use Hash Envelope together with FN-DSA need to ensure that
the digest is recomputed over the original content and compared with the signed
digest before treating the signature as valid for that content. Profiles that
rely on this construction SHOULD specify the permitted hash algorithms and the
verification procedure explicitly.

If future deployment experience shows clear demand for algorithm-level pre-hash
semantics in JOSE or COSE, separate registrations for HashFN-DSA could be
defined in a future specification.

## Validating Public Keys

Public keys SHOULD be validated before use (e.g., against encoding constraints).

When an AKP algorithm requires or encourages that a key be validated before being used, all algorithm-related key parameters MUST be validated. For FN-DSA public keys, this includes, at a minimum:

  *  Implementations MUST ensure that `alg` matches the intended algorithm variant.

  *  The key representation MUST be of the AKP key type and MUST contain the public key value (`pub` for JWK, label -1 for COSE_Key).

  *  The decoded public key value MUST have the expected length for the selected algorithm variant (see {{key-sizes}}).

Public keys that fail these checks MUST be rejected.

## Side-Channel Attacks

Implementers should follow best practices to mitigate timing, cache, and power side channels, such as:

- Using constant-time arithmetic
- Maintaining uniform memory access patterns
- Avoiding data-dependent branching or memory indexing

## Randomness Considerations

All required randomness (e.g. for signature generation) MUST be derived from a cryptographically secure, high-entropy source.

# IANA Considerations

## New COSE Algorithms

IANA is requested to add the following entries to the COSE Algorithms Registry.
The following completed registration templates are provided as described in {{RFC9053}} and {{RFC9054}}.

### FN-DSA-512

* Name: FN-DSA-512
* Value: TBD1 (requested assignment -59)
* Description: CBOR Object Signing Algorithm for FN-DSA-512
* Capabilities: `[kty]`
* Change Controller: IETF
* Reference: RFC XXXX
* Recommended: Yes

### FN-DSA-1024

* Name: FN-DSA-1024
* Value: TBD2 (requested assignment -60)
* Description: CBOR Object Signing Algorithm for FN-DSA-1024
* Capabilities: `[kty]`
* Change Controller: IETF
* Reference: RFC XXXX
* Recommended: Yes

## New JOSE Algorithms

IANA is requested to add the following entries to the JSON Web Signature and Encryption Algorithms Registry.
The following completed registration templates are provided as described in {{RFC7518}}.

### FN-DSA-512

* Algorithm Name: FN-DSA-512
* Algorithm Description: FN-DSA-512 as described in US NIST FIPS 206.
* Algorithm Usage Location(s): alg
* JOSE Implementation Requirements: Optional
* Change Controller: IETF
* Specification Document(s): RFC XXXX
* Algorithm Analysis Documents(s): {{USNIST.FIPS.206}}

### FN-DSA-1024

* Algorithm Name: FN-DSA-1024
* Algorithm Description: FN-DSA-1024 as described in US NIST FIPS 206.
* Algorithm Usage Location(s): alg
* JOSE Implementation Requirements: Optional
* Change Controller: IETF
* Specification Document(s): RFC XXXX
* Algorithm Analysis Documents(s): {{USNIST.FIPS.206}}

--- back

# Examples

At the time of writing, {{USNIST.FIPS.206}} had not been published. The examples in this appendix illustrate the JOSE and COSE serializations only; they are not FN-DSA test vectors. The COSE examples were generated with an implementation of the round 3 version of Falcon, using the fixed-length (padded) signature encoding, and are not expected to match the output of an implementation of {{USNIST.FIPS.206}}. The examples will be replaced once test vectors for {{USNIST.FIPS.206}} are available.

## JOSE

### Key Pair

~~~json
{
  "kty": "AKP",
  "alg": "FN-DSA-512",
  "pub": "V53SIdVF...uvw2nuCQ",
  "priv": "V53SIdVF...cDKLbsBY"
}
~~~
{: #FN-DSA-512-private-jwk title="Example FN-DSA-512 Private JSON Web Key"}

~~~json
{
  "kty": "AKP",
  "alg": "FN-DSA-512",
  "pub": "V53SIdVF...uvw2nuCQ"
}
~~~
{: #FN-DSA-512-public-jwk title="Example FN-DSA-512 Public JSON Web Key"}


### JSON Web Signature

~~~
{
  "kid": "clpwZ...RWYU9CUF",
  "alg": "FN-DSA-512",
  "typ": "JWT"
}
~~~
{: #FN-DSA-512-jose-jws title="Example FN-DSA-512 Decoded Protected Header for a JSON Web Signature"}

## COSE

### Key Pair

~~~~ cbor-diag
{
  / kty AKP        / 1: 7,
  / alg FN-DSA-512 / 3: -59,
  / kid            / 2: h'66616c636f6e2d6b6964',
  / public key     / -1:
h'09098e1e15e457c27018e854a4e4d53c9a4067ab03cb6a698d7667177a85905a
  d33dcd443799bd8ab6e20770c17840aede1ebecdc125beadaa7f22e880fc9a58
  0b61086997199774bacac649ed342d75355a23e44c48512500688b21684edf76
  ef4c7d78d024737fe100290ce8530fcb46a6546d295152df960438f71a139917
  fdf5296322a5bcdafd2a468c74470ee3589a9f9a2a5597436f50fb1a2a93e27c
  c4f1af290f38cc017461c85b8996d5977781ef37330f015cdd4e293b9a6995a4
  2d254bdbc71fdddebb0886d9148216b2b2e147a5e87e58275ec9a05d9b916aac
  c3069ace28c144ae4b529288eae34a2b4013e240c1866de591897e1d3e75e8ca
  997d612f329c260ace6d4d1e32e2cad0e41f0271af4532922a904622d2a255d7
  82b6225aa1249a4499b9f5a12ad219f90ed5a0d0d6110de9d417a5ba8e656524
  bc229827e0e8694fc96e8ad8aea052a32458790e53d041fb12dcc1c075e6dc36
  0aac84cc2f557ae9e0ab676c8c0620a383a12ec189cc2af5414828773881f5ad
  ef9c81ac5aa2492a26a7007a7b12adca1f3c7866735b0204885c38d3862a298d
  2f1777a961062eab1a9dd2d15a3970915849610ee5a1c1e7882a2c492d753d1e
  8569d883a0dbe3509a7dd142692fe143253932ec9357aa5c11fb0c07aab12cc6
  31c8e0b13655c26acfa65b4cc220eb4bcfab397434eb59402c227a6e7173ea00
  79485838d00d265f04de72a196af79bd281366dea227755d2a2c03c26f9ebac3
  ff4c3b490ce857bd1cffa2a9ef960def4f8179f75b6f2ad820b9a754cfdfa379
  5e4524c203710b099008c85e194131bba0d304c79005cb08f5c7dd188662488b
  cb02acfc1a5b554dd3bc36b2d176dd0bbe2678d37e065c52e279c58142959941
  f1a40f045c879843f2ab8087467c1745f1e2fc74ea31d710ccb19fcaa0644c8a
  e5bba4a3e024ae84809164eaab0ed536e2c2e5fa4511b000b42aff628e236d56
  e4b4c80b744892157cd567302cb049cde1087b38189aeacf397cf04fe6c70b3d
  5b1caf92bfe6097f88875abcebf45b1a30b3a58ce61e9c3abb528be07a94b7b6
  355afe6acdd39838079848b57d1984d0efb574bb62844a872f39d065e6ea2b84
  fe6d855dea568c5cfd45560c89389816a1b947419276ec21ee8a9e39ea95e725
  13b94b32a5c55e185b2eec1255671004b9825e7947de3756ad5515396cbc732d
  aa97a9e5bd525901fb3718d47a22060b80df8ca559a8368a92008269b69afc95
  e9',
  / private key    / -2:
h'59ebc07f0841ff04803c103078f061bdf0207cf7cec4ffbf80f4407e002f02f8
  0ffafc408310507e040ec30fef7bf3a0bd0c3ebc0401c1fbdf7b083fc0083f87
  f8303c0fc084f84045ec2086d031c3ffa08808af4000418cf3f1fef00ffaf830
  43f7fe83f8213bfc2f84fbb0fc1430fe0c7f01fc2f03e0613b00407fefbeb82b
  e0c1181fff03ff00105fbf1bff8407e08014117f00227b2bdf8307ef81241f43
  f030fdff813ae010faf880fe03febeff70bc23f138ffe14407e0840c0f41ffef
  bafbfffdf3f04504003a20bfc5f03f45084f3ffbc0fb180001ec6ffaf070051c
  30c50c313b145ebbffee3f281ffc0431be17d17ff05e43f86f8727903c17c07f
  084f7b180dfcf40efe000000ffdf462fffb913a0c80400c60820befc7ebb044f
  fc083f000bbfffec407cf3b1800fd000f000ff089e40104eb804514627cffee8
  5ec1fc5000fbe18208600807e1f8279005fff001ffff820c117d18004104203f
  140f06ec5d80083fc1079142ffff86103ec2efc03dec303c045f7fe44085f7f1
  85fbd10327d043f0203f1001befbb2020bcfbcfbe1080fcfc6f3e044e86f81fb
  ffc1039f7dff71bf0071c3fbb2fdffd17f0c3eff0fd0f6e830fcec0fc0104082
  f4224607df07084044ec00c1ffd183040040f84fff084fc2f83081ebe142f42e
  84040081f40f84044e000fd17ffbe0fb10507de3df03ebf0bd03cffcebf1000f
  d20117d23bffee05ec607c0041c00bafbcf400c3fbffba047001f7dec20bcf02
  f3ef7c17dffbf831befc02841430bd0060c200217d200001f46146f40f3ef8af
  7efc2f050fbff9f7d0fdf8004907af41fbf001f7b0c5001f02e440bf1811b603
  d07ff830c3c7cf460391bf14008107aec4040fbe03ff02100ec404403f0fbf40
  1821b8f410bf080005045f830040c0f410be03ef44d841c6e0100017ef3effbf
  c400413d13f2fb0c2000f80fbff840ffffdffe0bffbfd88f7c007e84e3c1c404
  407dfc10430fc1fefff048ffc141140f8603d1c7f0508107b0bcfbf00113cf41
  042ff818a00223be3ff05082ec1f3b080fc0041e7ffbf083e461ba179ebff81f
  3ddf0d0a14120ee7071fccf901e606e62effcf0b1e00f805190fe71a1600ddf3
  131503f00fe4f9eb2bfbe537020eef0e15fefa0f4015f9d8ebeedad402f1ede1
  180730020ae0f603ecf808dcf801ec0cc5c2f3f40cf0c9e9e31f24f201f6e5d3
  2310d90ae5edf9fe101fcce8bc20ca291d092fcb11e811c10801f41add41e932
  362af2d72aeaec0317020f120e18001c2be7010fecf9fac829f0e9170b42f315
  25ed29c22c14cb240aeded0ad8ffcdf0f7ef0be1f211f705e4d20ee51025f5eb
  0ddaf116f8eee31d26ac1c05bcc5e119dec9ddf9200121bf28182416341db313
  2ee6eaf90af3fedd08f90e25eb0dd90df0eb32dc08fe0a1ff90cf1fedc2ad31e
  31fa0f1a01ed071a08f8191a0de2d5edc114c309dd04e92b08cefc37f63dbb26
  30fcee2801f2d7dd07eadff1dd0af917e8f7ed060107f5b93fc2f7f406efe928
  ded9063329f6f7171ae31de6e31ae3050cdff5f3fdf30f39d3e2d12f33f5c32a
  1535f5401ef203f1fbb0fc1304e4e3ee01fee9fadbffc8dd1fe94106fa35f62a
  11e5f709ebda26fa1ecd43fce126df08d8150c06f7fd17f91bd20eda1d0cf208
  f4d40f2e01e6b822f202252303caf0e32cfa0fd9fdede3ff1bf6dbe810ea20eb
  0916ec1d111a0b0526db2a3a14e50012f3f1c72c140fff0625c71210fef91202
  f20efe2cf7fb0011f0cd03fb05ec0509dedee731dce12e2f25e50030f515fbd7
  d4'
}
~~~~
{: #FN-DSA-512-private-cose-key title="Example FN-DSA-512 Private COSE Key"}

~~~~ cbor-diag
{
  / kty AKP        / 1: 7,
  / alg FN-DSA-1024 / 3: -60,
  / kid            / 2: h'66616c636f6e313032342d6b6964',
  / public key     / -1:
h'0a81ad206a1c49a981cafbb70f15c6bec2b033e468488518b388088172142cf1
  5094e85dab1a8534d28c0e72fc7df5126b45536a9914729542837067586d408e
  56146ea99ceb5391421f6a3f198143dcbd18234f74bb0487c53e2a6530fce990
  a40fd42c7251c52f0ec34f5887e9799d0d76f0b978b109a6af287ff2ce20a7bf
  24d825a0dcae3566b163e5da8843b1b748360a405822c945811364021d757687
  2c75507200781ec2b992b1feaa6564c5a2647bb962c34e55c057a3c141ab7e78
  253a26ebba4fd8c81a2842f89fb1ce29f328769302f4c91ca02499b165478fac
  4262ae89747126904051aab678133e0d892ee77966cc2b655ee376e3437861bd
  345c14ec202d68004ae1bc86d8527a1b9f6457862d1465e3910d1cde3528e2ea
  4d211871bea7b79c0036e0accfe515d1afa5cee5d9b2ca52b839a63c48945a70
  078a8e2e6a80d910a326ad06e4dac7103a47d4c4b9331df9af98575a03876d45
  42e85372c5b45321ef75c682c26bedcce778d9181e257179435a9c801eb19bf6
  8bdfafe8a10b4d8faa9d3522388b6cad22d511c46490ff1d38bcaadd548b67a4
  f1b9f922c7852a137150cc8385e18fe18a02f8b8aae2f705236132d8d2d2098e
  b61032a5b7edd9583422c607eb21f3489cb1f91a5101575a849bd56d29628654
  d0268f451bfa73742952456c206c693a240051b19ed92892ad3bee0ad3d0c040
  11eeef769b85f09b6a6386bfe3c325ce0d1ba26eea3e9e9d42891a6ca2342da3
  5457632878c0c798175f4f366ec48a4ab3633ce1d6a2e81384c6db63d48fb736
  bcd037accbf758422cf43409b747a15e7baa8d8911f529e60345fd1452a2260b
  18f50e2513593c02134421e470cf58e875c48100bc2301569dd90b901eaf7e64
  b63b6be7b22a658e735c1bb380add1f0f1db136f899448cce33092b8d4f88390
  65710ac9231a0a2684f113c4ed15de0d7d3ee43d57a7b969cdc2394a0e99cd99
  f6cb62e66125a306c70c4d577d07cb7b6e3a666103767167fd3d9ad1a538ecf2
  766e99980a82af5e30c6916088d6109cd2c188e61094060a04d0ab841b6825d0
  a8c86109621fabb86d8731927d54fc51b5885d3457e602139fda423a9ed1c8bd
  69ccc5b3d7672514f557c7e884acd834d3b3198063e6d201ac90075e099841af
  eab96fd513e61481350a49bf86e6d20d7ccdf3511e437dbbad7884bb9a259c01
  335a580ec2bd618c4163975fab349a53db6160ab20e691324ac275b11c6302dd
  3977a9fc3a0f68a59cc6ff21b9c2dc7eb0600395e7689069978bdd2a0b3f760b
  07180f5a24004d382f91d9b32808a9d4d9038f89569be86df0926da176288d1a
  1a2e38681edeb217358be30fd15b48fa6c9bd6deb87aa40170d086256660e684
  64ed0575940f872cc5c2b2e8162afcd0e3bc1c9e6248c0f152093282459c0d55
  4624085d4882a4f2313ac7e8c8baae39e2dce589879d2d88921f7d092eb317b3
  53652c0a7d6a7ed97f3cc8ec766045e6bce4ebe409920d4ca48f4648e131b2f1
  ff0b374a5e6768cd494e1e5d86786896b1ae1e0e1000f05b51e51a9c4cf0b3a9
  bfb1da29377bab94b30db629730e2712b1d405c7dfa71e9a55880feb121c145a
  0a08d81954302c66dec1893342c0110dad1fb5296c54b0d84e29dce8c80e4751
  006174d3e256391b48efc59f42ed800d37a397024891c64a400f62fb38a60763
  a99ae5528e0b686403eaa33285ca14901f6e0957136c1b7d8d4531c986612eb2
  3d2a3a346b1b173cdfd4eacaf42e41bce8a3d805a2bc296674c9f66bc51e27f7
  53028a406633c529b476097046ccece6826ab491c6e5791ed2fb8a3355bc5951
  5be3b3169bb8f17e46fdcae765f6dc32e707b849b9b76ab4804690d2cb102086
  af1ded9820aacae86ff6e8306f630d951c31b9eb543a8fb46b85b7a0d26c5227
  8813da6563a58635e06926530885c53c2df9ba4223c7faec148e5e3f227ace46
  655e7025406f08ae98eea2b1d1aa80213b8370281c5474d386795bd78ef4f204
  aa8a736b1662a3f65cf4b47c3f203d698a47a82aea11ce04a6e223358f63c960
  ea4241f7a5c8631689654653912c7654473962d688469c97381526315203e0a0
  5d4c3e0ec3899a107f75a53ecb7654ac318c93dae4af082e79bcebcbd59b859c
  e9e31490f65b150ca1e8d39498a432f3e6954b0b6e41b150ddc532a86ddb5300
  5431905d05ea6324a976d0ba0846360b2e8e16811cbb7ebd19e08aa12e4c1480
  5a36853ea72db2e419681036feb1f6d76d35b69a236bfd0b069e561f26fd57e5
  b9eee1b6d44dac1eace4d20ed82c6c269663e544e61f119c8087aaf50ab9b546
  68274c64a1ebe1abc2273ce56e199dc615b3787f28e39e59a9a9fe9409da0620
  90dda41805628f6d73a9ff4dba77ca2ca9ee038041bd673274e93963b1cb87e7
  0ab593c899b1f14d862f7d95c1fc8bd91f60eef4c355fb070d45c77fe3051258
  572aab151f64be37ebf2605118b56a657281373b91faf14bd1a5ac7632e07a10
  74',
  / private key    / -2:
h'5a083c1ef43e374422e3fde78c3e0fe33005b088450781c07c1fefc05073c50f
  3dfdf7c0f82fcf83e307c221ffbc0f81de87dcd0bbd013a1e8882113ffe889ef
  8c5f077a31a86238c3e183bfff7bbf8801fffdd08426dfc82f73c20043f0f3dc
  e701cff3ff2780410ba207fe30043ee8cc10fc1de787f203dc1106000401ffc4
  00900017423203642081e10404f0060f047d40be20f79d1039e0f424f001d213
  fee97e41e03f1044637c25ef40100440f77f9f0c58077c5077e116c80f843e08
  c230f44117b80d93fd1ffbef7443f8c01f0c000fbe00042410be20ff7c0f881d
  8fc510be02043c197a22003de0fa20846009005f83bff9022100221ffc000f9e
  f6c3cf07e51ffa4f90be20c2008c9b0f05c003e4ffba5183c3ffbde1f85effcb
  e183e0e7cbfe046117bc018020e6fe6e77c4f87be0a3e100c201f05f17bfddfc
  a2efbe4d8fe6e081f0005e1079e007ff0fffd00020ff3a1f03e128c0110c0007
  c62f8fe220025ff4030939f10446f0bbd183df003fe00be1003da1fbff0fc3d0
  9840e885cf9c051fbddefc1f1f83c190a11781f07fc11845e16fe0e9500103a2
  f78231f847003980885cf07a208ba20f47dd879c077c4e885fe109f283a1113f
  d008c011c00fff81f8024f8fa01043f403df1f422f845d25fa5e83c2193e0f8c
  4210c5ff87c3073c011764f108008c3b183fe17ffb28fc63f45c00efde702110
  042f0023e8bc5f743e10820283e0e00040ffc1eff7ff883ee7401f8c63f74def
  efd9d83e0280000fc1bf8c40f08003803f3fb7f1701b28bdcf83e0d844119422
  17c1f20bfbdf040e8fe51fc00ef403097bd0003f08843d8822fff810e4c31805
  f103bffffc030ffd303c0177c3f03c2200bbe801df742007c9ee13bef133f007
  e5110035f3dee04bdf03bc0f8201f83d10c1e07041ff82110c2218443df8c120
  c3e2001feefa3efc3e28400eefbdff861000a5f1061090a4ff083f033e0f4010
  8ffe0e802fef420fbe1e804037f62f089eef85f0f0bdc005ce901f0fc22173e2
  f84a10f7de17c3e0883f0880201003f13fff915e1001d18c00e03fef0022f83c
  300cc20ffffef77df709f26ffc1fc5e00484004231840017fde0787c21bc0ff8
  220f0640003f0fc42190e7ef43f08f3f0fba7073c5003620845def444df3fd19
  43ff7b61f1401f6fe0080641fbe30749ef6ffdf801f013811fc2008bbd16c24e
  7c60e07e3f07df0efc208421f786230041093de0040300400ef804f1760f83ff
  d693bf0cbbf0385f043ff7c3f07be02906100805d045f02060ef81bf04c3f8fb
  ee8403c80020f002f785f104001f3e217bc7e005effb83f8442e78c22f041088
  9ff13a52803b07c03f7c1e0f7bff8c3d47c410803f017a4ef404e0fa20ff7de0
  80520360184bf47383f8b9d083fc0f3c0f87e0f87e0e78a200840ef881e14611
  7c20f97c3f801df7fe0b0042fffdc17bc0170232700308ba10fffff8c1f28bc3
  08c3ff0ba11900308f602840117ffc17f9eef46427c7b173fbf78de2007f1f40
  1e8c00f87bff005f174830ffffd0360f14c0e83e0f8363f680221f7c087de070
  5f107641f3bb18b2326f43f9be1ff81e1003e0081d107dfd07e0ff7e43902207
  f7d27fc1ef8620fbe3f878408bfe08002087b91ff2006bc3f876010bde10d5cf
  744127c64283a300847f07ddf0b410843c08be2117c4297bc0079ce849d18040
  00c61f83a0efbe4073c40078237be1e70c0d8bbe31ba41f460d97df003c400ba
  5f7bded804308ba0080410ffbe3f0a410001083a1ff7e4e6b41f087ee7bfc110
  3df4060ffd0fe1fa0dfe1903f3ff10f41c0cfa150304e10703dfebf7e4f0df00
  24f22f14341be3e4ea1a021b0cfefcf5fa03ebe123e711060e021eed0a1619e8
  e4e8111ce20738f8feea00e5fddfeb19f4d2fb23cf2afcfed8e8232310141112
  fdfcc8dbd8e51af737f0e10ce6ec47350d14ec0dd508e012f225ecf900f6e10b
  f31e08c5f3351e03190e02f4fbf7ef06ebf7e9c228e00f092c1a2421eef2e711
  1304fe2f1cf8ede128e8e7fb0f16e202f51b0516270148fcfcf729f9f122e8fc
  1f071ce6d92418210232f6f32c0816411ee8fbee21f30818ef0e1310d527dbe1
  dffc0bf0e624d51020cae8f107e7fee62c3cc5f7f8e3dbcddb2dfc1403160d46
  edf822212ff0d0dfd4d4eaf009f9e915d1f0f80f1d141b35da072bf2f9e80517
  0213e1eeb3f4e9ee19f0fd3124da31df02ffdfd1dcce06dff7080a04fdcfef0b
  28ef00e9f402f4cd0a0bfb0d26fef5f1e31d0401143ac9ec16e016051cf5f5fb
  dbe705051810ee2413000f131507ef01f50701ef3d1b0f0ff1ff0600e20d0b24
  09f309e3f9e9f41a11fbdae00fdfeae6e40bc6dde5e30517dce413daff491915
  150dffe5deebe1d108fbe9fdfef20fd1ed0339f51521fa03cb20022afc15ef14
  04e6f1f10401e533f5e921040d0223f3f5efe0061bd9f308e801f7fcfbec0106
  e5e1e232ee131709d40fe409d9dd1fda14081b040101fee40ef601dc21fc0ce5
  e2fc362c051bf1d018e7f40a0e1bf2000d1a02270403130300ed0019f1f1d927
  f3e1dfd9220deed8220ed9061a050bf3fa210cef20f2ede42506240d1dde031a
  180a12f7fa322807e91f0c06b4fe22dd09361dce010004f7031107cd1633e0e2
  fdfd030e10d53207f60e0bf6fde737ed0607ffdff9e0f605cd07ee2bfbe6edea
  ebef081311e52d0114edff1a182affe102ffe0f42800f01719f8d5f3eec7fa07
  0ef922eef1221e08fe1109efe80108d3c702d5eb12f6f007f825eae01b1310e7
  12e4eff3080603e1030fdfe2d5e00530f31af6000c1d0bfb061eed10ff01de0b
  0b220c27f0f0f5e923fc0eeff42417f524cf00e4d4f3dced06ef06feee280d2c
  fb1326fcde1021db09d710f518f9daefec07e1c734230f11fa2e11fcfff4d5f9
  ff2a10dde2e5eff0fcd509ede0e9ccdfe60306050df90ef6f9e311231d08ffd8
  f8e6f2fb03ee160cf80fae1714f9d630e812ff16f1f4e3f30ad0ef1dc50003d1
  e9f214db170a0ef9f6ee140d19fded02e505f209fcf9130710032eeddff73428
  00291106eef2f7390df00ed81ef3c6f407f335f8eef60d1dfb24f5d53806040d
  31251eec1e200ce0e1151edf10e9e425fd04efeff306dbf704121b05052818f0
  f4f309f7fd1303050bfdf61831ea0f34f731ee04ebe5effd091a310dddeb2518
  d7310ae80b0de601e7bcdce91f28faebcc0cdffae10816280ad9f3fcd51b01d2
  11'
}
~~~~
{: #FN-DSA-1024-private-cose-key title="Example FN-DSA-1024 Private COSE Key"}

~~~~ cbor-diag
{
  / kty AKP         / 1: 7,
  / alg FN-DSA-512  / 3: -59,
  / kid             / 2: h'66616c636f6e2d6b6964',
  / public key      / -1:
h'09098e1e15e457c27018e854a4e4d53c9a4067ab03cb6a698d7667177a85905a
  d33dcd443799bd8ab6e20770c17840aede1ebecdc125beadaa7f22e880fc9a58
  0b61086997199774bacac649ed342d75355a23e44c48512500688b21684edf76
  ef4c7d78d024737fe100290ce8530fcb46a6546d295152df960438f71a139917
  fdf5296322a5bcdafd2a468c74470ee3589a9f9a2a5597436f50fb1a2a93e27c
  c4f1af290f38cc017461c85b8996d5977781ef37330f015cdd4e293b9a6995a4
  2d254bdbc71fdddebb0886d9148216b2b2e147a5e87e58275ec9a05d9b916aac
  c3069ace28c144ae4b529288eae34a2b4013e240c1866de591897e1d3e75e8ca
  997d612f329c260ace6d4d1e32e2cad0e41f0271af4532922a904622d2a255d7
  82b6225aa1249a4499b9f5a12ad219f90ed5a0d0d6110de9d417a5ba8e656524
  bc229827e0e8694fc96e8ad8aea052a32458790e53d041fb12dcc1c075e6dc36
  0aac84cc2f557ae9e0ab676c8c0620a383a12ec189cc2af5414828773881f5ad
  ef9c81ac5aa2492a26a7007a7b12adca1f3c7866735b0204885c38d3862a298d
  2f1777a961062eab1a9dd2d15a3970915849610ee5a1c1e7882a2c492d753d1e
  8569d883a0dbe3509a7dd142692fe143253932ec9357aa5c11fb0c07aab12cc6
  31c8e0b13655c26acfa65b4cc220eb4bcfab397434eb59402c227a6e7173ea00
  79485838d00d265f04de72a196af79bd281366dea227755d2a2c03c26f9ebac3
  ff4c3b490ce857bd1cffa2a9ef960def4f8179f75b6f2ad820b9a754cfdfa379
  5e4524c203710b099008c85e194131bba0d304c79005cb08f5c7dd188662488b
  cb02acfc1a5b554dd3bc36b2d176dd0bbe2678d37e065c52e279c58142959941
  f1a40f045c879843f2ab8087467c1745f1e2fc74ea31d710ccb19fcaa0644c8a
  e5bba4a3e024ae84809164eaab0ed536e2c2e5fa4511b000b42aff628e236d56
  e4b4c80b744892157cd567302cb049cde1087b38189aeacf397cf04fe6c70b3d
  5b1caf92bfe6097f88875abcebf45b1a30b3a58ce61e9c3abb528be07a94b7b6
  355afe6acdd39838079848b57d1984d0efb574bb62844a872f39d065e6ea2b84
  fe6d855dea568c5cfd45560c89389816a1b947419276ec21ee8a9e39ea95e725
  13b94b32a5c55e185b2eec1255671004b9825e7947de3756ad5515396cbc732d
  aa97a9e5bd525901fb3718d47a22060b80df8ca559a8368a92008269b69afc95
  e9',
}
~~~~
{: #FN-DSA-512-public-cose-key title="Example FN-DSA-512 Public COSE Key"}

~~~~ cbor-diag
{
  / kty AKP         / 1: 7,
  / alg FN-DSA-1024 / 3: -60,
  / kid            / 2: h'66616c636f6e313032342d6b6964',
  / public key     / -1:
h'0a81ad206a1c49a981cafbb70f15c6bec2b033e468488518b388088172142cf1
  5094e85dab1a8534d28c0e72fc7df5126b45536a9914729542837067586d408e
  56146ea99ceb5391421f6a3f198143dcbd18234f74bb0487c53e2a6530fce990
  a40fd42c7251c52f0ec34f5887e9799d0d76f0b978b109a6af287ff2ce20a7bf
  24d825a0dcae3566b163e5da8843b1b748360a405822c945811364021d757687
  2c75507200781ec2b992b1feaa6564c5a2647bb962c34e55c057a3c141ab7e78
  253a26ebba4fd8c81a2842f89fb1ce29f328769302f4c91ca02499b165478fac
  4262ae89747126904051aab678133e0d892ee77966cc2b655ee376e3437861bd
  345c14ec202d68004ae1bc86d8527a1b9f6457862d1465e3910d1cde3528e2ea
  4d211871bea7b79c0036e0accfe515d1afa5cee5d9b2ca52b839a63c48945a70
  078a8e2e6a80d910a326ad06e4dac7103a47d4c4b9331df9af98575a03876d45
  42e85372c5b45321ef75c682c26bedcce778d9181e257179435a9c801eb19bf6
  8bdfafe8a10b4d8faa9d3522388b6cad22d511c46490ff1d38bcaadd548b67a4
  f1b9f922c7852a137150cc8385e18fe18a02f8b8aae2f705236132d8d2d2098e
  b61032a5b7edd9583422c607eb21f3489cb1f91a5101575a849bd56d29628654
  d0268f451bfa73742952456c206c693a240051b19ed92892ad3bee0ad3d0c040
  11eeef769b85f09b6a6386bfe3c325ce0d1ba26eea3e9e9d42891a6ca2342da3
  5457632878c0c798175f4f366ec48a4ab3633ce1d6a2e81384c6db63d48fb736
  bcd037accbf758422cf43409b747a15e7baa8d8911f529e60345fd1452a2260b
  18f50e2513593c02134421e470cf58e875c48100bc2301569dd90b901eaf7e64
  b63b6be7b22a658e735c1bb380add1f0f1db136f899448cce33092b8d4f88390
  65710ac9231a0a2684f113c4ed15de0d7d3ee43d57a7b969cdc2394a0e99cd99
  f6cb62e66125a306c70c4d577d07cb7b6e3a666103767167fd3d9ad1a538ecf2
  766e99980a82af5e30c6916088d6109cd2c188e61094060a04d0ab841b6825d0
  a8c86109621fabb86d8731927d54fc51b5885d3457e602139fda423a9ed1c8bd
  69ccc5b3d7672514f557c7e884acd834d3b3198063e6d201ac90075e099841af
  eab96fd513e61481350a49bf86e6d20d7ccdf3511e437dbbad7884bb9a259c01
  335a580ec2bd618c4163975fab349a53db6160ab20e691324ac275b11c6302dd
  3977a9fc3a0f68a59cc6ff21b9c2dc7eb0600395e7689069978bdd2a0b3f760b
  07180f5a24004d382f91d9b32808a9d4d9038f89569be86df0926da176288d1a
  1a2e38681edeb217358be30fd15b48fa6c9bd6deb87aa40170d086256660e684
  64ed0575940f872cc5c2b2e8162afcd0e3bc1c9e6248c0f152093282459c0d55
  4624085d4882a4f2313ac7e8c8baae39e2dce589879d2d88921f7d092eb317b3
  53652c0a7d6a7ed97f3cc8ec766045e6bce4ebe409920d4ca48f4648e131b2f1
  ff0b374a5e6768cd494e1e5d86786896b1ae1e0e1000f05b51e51a9c4cf0b3a9
  bfb1da29377bab94b30db629730e2712b1d405c7dfa71e9a55880feb121c145a
  0a08d81954302c66dec1893342c0110dad1fb5296c54b0d84e29dce8c80e4751
  006174d3e256391b48efc59f42ed800d37a397024891c64a400f62fb38a60763
  a99ae5528e0b686403eaa33285ca14901f6e0957136c1b7d8d4531c986612eb2
  3d2a3a346b1b173cdfd4eacaf42e41bce8a3d805a2bc296674c9f66bc51e27f7
  53028a406633c529b476097046ccece6826ab491c6e5791ed2fb8a3355bc5951
  5be3b3169bb8f17e46fdcae765f6dc32e707b849b9b76ab4804690d2cb102086
  af1ded9820aacae86ff6e8306f630d951c31b9eb543a8fb46b85b7a0d26c5227
  8813da6563a58635e06926530885c53c2df9ba4223c7faec148e5e3f227ace46
  655e7025406f08ae98eea2b1d1aa80213b8370281c5474d386795bd78ef4f204
  aa8a736b1662a3f65cf4b47c3f203d698a47a82aea11ce04a6e223358f63c960
  ea4241f7a5c8631689654653912c7654473962d688469c97381526315203e0a0
  5d4c3e0ec3899a107f75a53ecb7654ac318c93dae4af082e79bcebcbd59b859c
  e9e31490f65b150ca1e8d39498a432f3e6954b0b6e41b150ddc532a86ddb5300
  5431905d05ea6324a976d0ba0846360b2e8e16811cbb7ebd19e08aa12e4c1480
  5a36853ea72db2e419681036feb1f6d76d35b69a236bfd0b069e561f26fd57e5
  b9eee1b6d44dac1eace4d20ed82c6c269663e544e61f119c8087aaf50ab9b546
  68274c64a1ebe1abc2273ce56e199dc615b3787f28e39e59a9a9fe9409da0620
  90dda41805628f6d73a9ff4dba77ca2ca9ee038041bd673274e93963b1cb87e7
  0ab593c899b1f14d862f7d95c1fc8bd91f60eef4c355fb070d45c77fe3051258
  572aab151f64be37ebf2605118b56a657281373b91faf14bd1a5ac7632e07a10
  74'
}
~~~~
{: #FN-DSA-1024-public-cose-key title="Example FN-DSA-1024 Public COSE Key"}

### COSE Sign1

~~~~ cbor-diag
18([
  <<{
    / alg FN-DSA-512 / 1: -59,
  }>>,
  / unprotected / {},
  / payload / h'66616b65',
  / signature /
h'39b54040b62dc6ccaddfb5aaaf7ed2bc4f0a492743641dd990fd34469d14f6ae
  acfe4c1e8d3b2e860bcd22299ff1edaee6b12da4e25a92fe219548e9382e4c6e
  b88c077cf2c721391e8a81a0724b1c64c9b9adb5554f52da0a5d39e0ece01d76
  1376b8a1498ad7712449c76bea6ceb30c6916ec912d8027bfaa5e08daedae509
  47c9928fe6ddf055bd4e0d26dabe9facad72871339b1aaaa78e14d5bd886c277
  3ef3648c7412817e731a5b043d3ee7908d9a8e4c3bdab57995a8a96eb3bb1eb8
  a40692e09d1206c092c1b8ecdf961bd25453fccd2ed74de85e35a521daf115dd
  35f3ace334ce1eebf3ad6b102def0e4dc1d119691e6b7775a9f351e3c35a4873
  dba6a8e7c55b8bbb050188442475aa5b7c82f62db3b6d24e8bb2695043f43653
  3691b7aa668f2104922c4d46ff89d2ba11240d53709bc13193647d460e48dd92
  c55b130ba746f45e2643984cb5f833aecf7e0bda352130979247c23ef377eb0c
  f9fcd4feaab172e753bdfc9ab7f990a9ee179a4e71797798744e7785b9e5b43c
  cfa5bf603cf4ec2bd719a572532e9a2ff03e4ffe96ac8763650eda8cc4280a6e
  e8dfc6baa2aeeccd67d9488c910990a1b0dfe38d3ddc30f4487286ceed1ac904
  de6b514365f3bb8bfbaa8ff62cb1270530864a90ede739b36cccfe61b25de591
  e875396cecca5379625ff1eb50beb2f93c4e8569d499f691cab9ed5de9bc7e3d
  2f894ef96a615dccb7fc8454e275fb69973db5a63289aee305f4de26f0294409
  4b9291bdac48cea628aa3f2562d99aa479925bf910182665136d294b7c85b6da
  cdedf8a6e17d49b17975998d36e54ee76bca3f153e747de15bf13dcffd492027
  5ec7389a639dee1dbb55a7d445bc3893fe829518dc86b72c6c19a415c89a2e23
  46969c47ab10a4db24f0c3848000000000000000000000000000'
])
~~~~
{: #FN-DSA-512-cose-sign-1-diagnostic title="Example FN-DSA-512 COSE Sign1"}

~~~~ cbor-diag
18([
  <<{
    / alg FN-DSA-1024 / 1: -60,
  }>>,
  / unprotected / {},
  / payload / h'66616b65',
  / signature /
h'3a07afb34ca40ac1445ccf23d701006df9b984277bae8073286d3ecea6c3f5fa
  d9737533c012b7d9d85c884dd9f404fda02e1dc4ca515e7d2d196c66fb9c3dee
  3d08c1c0dae9af00803c533e8318f475793b3d3d694ad73165ee77b895b83bc4
  c548736fb086659eaab43f48e79d7aa6e262e31b87beab51fbf23f3e8c1dc455
  ac7adac23537a3db253fb63717c94b47dfd51e13b86be6b7dd2d7f8701def9b4
  d7be9718f030f8ac376eefaf46b296550bf72a5d25030cd1ec4f5e1735152525
  ffb49eaa99579fa3ca5d7df0e384d5c21d9438a84375a50af46b4ebc74569968
  260d7eebc02a39bda5ae671087e25d8a3dd90159b58622339a54cb1ee680eada
  db9854b6b9c46864a745dd953b3a0edfad01b9a7093ad983c41b1f551947432b
  56976f153cc971f8a48c68dd671b1c43f752747488b71bee24fcf013b306da2c
  ec291589bc6889d7332df976879b1ddb23e56a7dc924e966caa2acb47b2cf8e7
  706c741f0a97765253574f517348cb2fb09e691ba4615991b627892af11b0ddf
  a98143f8b612bcd4d5f95421e1d4c713886fc59390146f7642776b53196cd309
  896df9ca912f77c78e059cc733340a4625bb4f50a87e8b14abde2a3feb919bc8
  a6d79d9239164c750ae95c92498217344df52b5b0e7428263727a5223b375d83
  7362d08132fea4983a1a6b16e3942b4bc6fa747aff7c59d996483491ac6c25bd
  f3326ea6573eb262fdebdf65da16a235082678151754a6d3b352ebe12aad27f0
  999668814a99f3557d232e439c7062b699542e9284203c03facd224b723a5c70
  9687fbfce93b6f7ed616d8deaf13c73546354c4482b48b4b72194ccdbdcf8d75
  76ce4de7eb7dc347e810064e56fd13f7fb66ba345a84db15c4a3c20c2782cd9f
  d6a5e703234288e67de77376c1387f4095e709c24937e2c96297d92edc9f79a2
  2a2deaa7458e9357fa5e879006e5e2463b2885c9f8eea31f1a0c1de38c73e129
  56dafb87755d89ce8e2272a90971f9fbe4179e94adce2f194e7ec1cad6287124
  161192327e19d35515c57065af9dcf6942e221695c29af95a7087bb59322683d
  4110200e3a5cfb3b512e0f6eac883cecf2ebaa6160283b15f61dd65318d8693c
  ba8e3356b5f3d29a5cb53058fddf5a05c6adf165d98c8cf094354d706b95a4f0
  7f758c6b10ea40b5ec9f4a93397e3cf09e9fdb66de1652b6d99f2f549acd55a3
  bed1e7c19ae2a95cac2b14c42edafe19c31b63e79bc0ecd1662193d326cbe9d1
  c9f4d85619db7c341d8eaeb3f9d58d3a6d6d2b18486426725098c9909f4d43d4
  e6b429e99b608f0210f4b9f139653c959206f14caad79f8b0e97e7eb9eea14b7
  f08fc19b3e713e4a9ea14d599a5830ec495ad2d04152672b798a7db5488f59ab
  8cd7f00d997ed2a4d13d7d7e65d8b95af2b11e8753276acbe360f689e4c6df2a
  c3c5944b995d66a193e382de494306dd55e2ee2cc9b346a0c685d843e1507555
  87ca319a36ba20ac74588212ddd6d3a49e86dfeb50468359e68e43c6697525b4
  76113ce8c5760b87a8d2b1caee29a25f74acc431962c34380e48951847810c13
  bd0378cf12cffdc1818df0b1fda75129b0da85e30383913a652b06e62abb2621
  ba8ca0e6164a9f25aeb4f167eca7f3f7f1122aacd9bd218efe8968343ab71cbe
  e17e483b5cd715e9bdb6c8cf2ed12aa99e5466069f3721e97523dd675260bbb4
  4812147e1f2f9c25aea85567ff86cadf769515bfd3a46e7e6a0eb0841ec9e617
  b95ad6dcd166d5cb7517bba28d04bee37e70aa8e5abb15521000000000000000'
])
~~~~
{: #FN-DSA-1024-cose-sign-1-diagnostic title="Example FN-DSA-1024 COSE Sign1"}


# Acknowledgments
{:numbered="false"}

We would like to especially thank David Balenson for careful review of approaches taken in this document. We would also like to thank Michael B. Jones for guidance in authoring. We thank Kris Kwiatkowski for the detailed review of this document and the suggestions for improving it. We also thank Scott Fluhrer, Russ Housley, Ilari Liusvaara, John Preuß Mattsson, Brendan Moran, and Michael Richardson for their review comments and feedback on the mailing list.
