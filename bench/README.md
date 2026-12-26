# Public crypto benchmarks

Build the release consumer from the repository root. Each invocation takes one
workload name and a positive operation count.

```sh
hirsel build bench --release -o /tmp/public-crypto
/tmp/public-crypto ed25519 10000
/tmp/public-crypto zip215 5000
/tmp/public-crypto x25519 25000
```

Each run checks one warmup before measuring the loop with a monotonic clock.
The JSON line gives the workload, measured operations, bytes per operation,
warmup count and elapsed nanoseconds. Throughput is `operations * 1e9 / elapsed_ns`.
For cycles per byte divide cycles by `operations * bytes_per_op`. Process-wide
counters also include launch, setup, warmup and output.

* `ed25519` calls core `ed25519.verify` on [RFC 8032 §7.1](https://www.rfc-editor.org/rfc/rfc8032#section-7.1)
  TEST SHA(abc). The 64-byte message is the fixture itself, verified with plain
  Ed25519. The denominator excludes the key and signature.
* `zip215` calls this package's `ed25519_zip215.verify` on the same conforming
  input. ZIP-215 has distinct acceptance rules. Keep this result separate from
  standard Ed25519 comparisons.
* `x25519` calls core `secret.agree_with` using [RFC 7748 §6.1](https://www.rfc-editor.org/rfc/rfc7748#section-6.1).
  The denominator is Bob's 32-byte public input. The public test tape supplies
  Alice's fixture once. Setup checks her public key and compares HMAC-SHA-256
  over Bob's public key under the protected result and the RFC answer.
  Each timed call borrows Alice's key and drops its protected result. The
  deterministic tape is for these public test fixtures only.

Run the known answers, including RFC 8032 TEST 2, with

```sh
hirsel test bench --all --exact local/public_crypto_bench@1/tests/rfc_vectors
```
