# Wycheproof

C2SP/wycheproof cb2308fa39a7451e03405ef4796d62dc9924d82d, testvectors_v1/ed25519_test.json, Apache-2.0 (tests/LICENSE-WYCHEPROOF). Adapted to Hirsel tuples in tcId order. ZIP-215 accepts the 29 acceptable cases under the cofactored verification rule (21 mixed-order keys and 8 small-order keys). The other 117 valid and 64 invalid signatures retain the upstream verdict.

tcId 151 is invalid under RFC 8032 §5.1.3. The law also checks that strict verdict. ZIP-215 explicitly permits noncanonical point encodings, including the sign alias in this case.
