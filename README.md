# On composites signatures
This repository provides discusses specific aspects of composite signatures. For now, there is just one topic.

## Strongly unforgeable signatures do not lead to unique X.509 certificates

Here we provide counter evidence to the claim that the use of signature schemes that fulfill Strong Unforgeability under Chosen Message Attack (SUF-CMA) lead to X.509 certificates that are unique, i.e., even their signature cannot be modified.
This argument has been used [3] to show that the lack of SUF-CMA in the composite signature scheme defined in draft-ietf-lamps-pq-composite-sigs [1] is a "real-world weakness".

In particular we show that even in a certificate signed with ML-DSA, which achieves SUF-CMA, the signature can be modified while retaining its verifiability with OpenSSL.

The sample file `mldsa.der` is the original certificate. The sample file `mldsa.modified.der` has an extraneous zero octet in the length encoding of the signature. The `dumpasn1` tool detects this:

```
    <03 83 00 0C EE 00 0A C4 03 D3 21 1D 13 E6 7C E5 F8 A2 97 28 A8 C7 52 A5>
1577 3310:   BIT STRING
         :     0A C4 03 D3 21 1D 13 E6 7C E5 F8 A2 97 28 A8 C7
         :     52 A5 9D 2C 30 BD 29 A1 94 35 50 75 AD 84 1A C7
         :     89 B1 DB 82 EC 5F 2B 9C A1 8E 6F 84 1C 25 79 98
         :     AE 97 B4 80 E7 86 C4 35 A1 64 39 6D 10 E7 59 AD
         :     83 F9 9A D3 12 F5 3E 52 74 05 89 B0 20 17 DB 6C
         :     8C BA 6A 78 9A 8D C1 69 15 B0 7A C4 2C 47 EE B3
         :     C1 28 A3 74 97 5C 11 D0 77 89 20 4D 46 FD A8 99
         :     3A A2 B6 6D 46 90 5E 46 44 9E A2 DA 0C 12 77 AF
         :             [ Another 3181 bytes skipped ]
         :     Error: Length '83 00 0C EE' has non-canonical encoding.
         :   }
```

However, both sample certificates can be verified with OpenSSL [2] against the issuer certificate:

```
$ openssl verify -CAfile dsa-ca.crt.pem mldsa.modified.der
mldsa.modified.der: OK
```

This shows that achieving unique binary encodings of signatures requires far more than SUF-CMA signature schemes. Besides a superfluous length octet, other subtle modifications are conceivable, such as playing with the number of unused bits in the bit string, or the encoding of NULL parameters in the algorithm identifier (instead of their absence) preceding the signature.

In the context of Bitcoin, for which malleable signatures lead to a critical vulnerability, the first attempt to solve the problem was [BIP 62](https://en.bitcoin.it/wiki/BIP_0062), which tries to achieve unique binary encoding of the signature. It explicitly addresses strict DER encoding as a necessity. However, the long term solution was to remove the reliance on SUF-CMA and unique signature encodings in [BIP 141](https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki). BIP 141 solves the problem in a robust way by separating out the signature from the transaction data.

---

[1] https://datatracker.ietf.org/doc/draft-ietf-lamps-pq-composite-sigs/
[2] We used OpenSSL 3.5.6 7 Apr 2026 (Library: OpenSSL 3.5.6 7 Apr 2026) on Debian 13
[3] https://mailarchive.ietf.org/arch/msg/tls/Wo9h9hhKZyqxkjYLDhjFpqvBaoU/
