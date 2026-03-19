# Testing

wolfCOSE includes comprehensive testing infrastructure for unit tests, algorithm coverage, code coverage, and failure injection testing.

## Running Tests

### Basic Unit Tests

```bash
make test
```

This runs the full test suite including:
- CBOR encoding/decoding tests (RFC 8949 Appendix A vectors)
- COSE Sign1/Encrypt0/Mac0 tests
- COSE Sign/Encrypt/Mac multi-party tests
- Interoperability tests with COSE Working Group vectors

### CLI Tool Tests

```bash
make tool-test
```

Round-trip self-tests for all 17 supported CLI algorithms. Each algorithm is tested with key generation, operation, and verification.

### Comprehensive Algorithm Tests

```bash
make comprehensive
```

Runs ~240 algorithm combination tests covering:
- All signature algorithms with various payloads
- All encryption algorithms with various key sizes
- All MAC algorithms
- Multi-signer and multi-recipient combinations
- Error handling and edge cases

### Scenario Examples

```bash
make scenarios
```

Runs real-world scenario examples:
- Firmware signing with ML-DSA
- Multi-party approval workflows
- IoT fleet configuration
- Sensor attestation
- Group broadcast MAC

---

## Code Coverage

### Running Coverage

```bash
make coverage
```

This compiles with gcov instrumentation and runs tests, producing coverage reports.

### Coverage Targets

| Component | Target |
|-----------|--------|
| `wolfcose.c` | 90% minimum |
| `wolfcose_cbor.c` | 95% minimum |

### Coverage with Failure Injection

```bash
make coverage-force-failure
```

This enables additional coverage by testing error paths that normally require wolfCrypt internal failures.

---

## Force Failure Testing

wolfCOSE includes a failure injection system for testing error paths that are difficult to reach through normal testing.

### What is Force Failure?

The `WOLFCOSE_FORCE_FAILURE` build flag enables controlled injection of failures at specific points in the code. This allows testing of:

- Crypto operation failures (signature, encryption, decryption, MAC)
- Key operation failures
- Memory/buffer errors
- Internal state errors

### How It Works

The system is defined in `tests/force_failure.h` and `tests/force_failure.c`:

```c
/* In tests/force_failure.h */

/* Failure injection points */
typedef enum {
    WOLFCOSE_FAIL_NONE = 0,
    WOLFCOSE_FAIL_SIGN,
    WOLFCOSE_FAIL_VERIFY,
    WOLFCOSE_FAIL_ENCRYPT,
    WOLFCOSE_FAIL_DECRYPT,
    WOLFCOSE_FAIL_MAC_CREATE,
    WOLFCOSE_FAIL_MAC_VERIFY,
    /* ... more injection points */
} WOLFCOSE_FAIL_POINT;

/* Set the next failure point */
void wolfCose_SetFailPoint(WOLFCOSE_FAIL_POINT point);

/* Check if we should fail at this point */
int wolfCose_ShouldFail(WOLFCOSE_FAIL_POINT point);
```

### Using Force Failure in Tests

```c
#include "force_failure.h"

void test_sign_failure(void)
{
    /* Setup key and buffers... */

    /* Inject failure on next sign operation */
    wolfCose_SetFailPoint(WOLFCOSE_FAIL_SIGN);

    /* This should now return an error */
    int ret = wc_CoseSign1_Sign(&key, alg, ...);

    /* Verify we got the expected error */
    assert(ret == WOLFCOSE_E_CRYPTO);

    /* Clear the failure point */
    wolfCose_SetFailPoint(WOLFCOSE_FAIL_NONE);
}
```

### Production Builds

The force failure system compiles out completely in production builds. When `WOLFCOSE_FORCE_FAILURE` is not defined:

- All failure injection code is excluded
- `wolfCose_ShouldFail()` always returns 0
- No runtime overhead

---

## CI Pipeline

wolfCOSE runs the following CI checks on every push and pull request:

### Build and Test Matrix

| Environment | Compilers |
|-------------|-----------|
| Ubuntu (latest + 22.04) | GCC 10, 11, 12, 13, 14 |
| Ubuntu (latest + 22.04) | Clang 14, 15, 16, 17, 18 |
| macOS | Xcode default |

### Test Stages

1. **Build**: Compile library and tests
2. **Unit Tests**: Run CBOR and COSE test suites
3. **Comprehensive Tests**: ~240 algorithm combination tests
4. **Scenario Examples**: Real-world workflow tests
5. **Tool Tests**: CLI round-trip tests (17 algorithms)

### Static Analysis

| Tool | Purpose |
|------|---------|
| cppcheck | Static code analysis |
| Clang Static Analyzer | Data flow analysis |
| GCC `-fanalyzer` | GCC's built-in analyzer |

### Coverity Scan

Nightly defect analysis via [Coverity Scan](https://scan.coverity.com/projects/wolfcose).

[![Coverity Scan Build Status](https://scan.coverity.com/projects/32918/badge.svg)](https://scan.coverity.com/projects/wolfcose)

---

## Test File Structure

```
tests/
  test_cbor.c        # CBOR vectors (RFC 8949 Appendix A) + round-trip
  test_cose.c        # COSE Sign1/Encrypt0/Mac0/Sign/Encrypt/Mac tests
  test_interop.c     # Interoperability tests with RFC vectors
  test_main.c        # Test harness (CI exit codes)
  force_failure.c    # Failure injection implementation
  force_failure.h    # Failure injection API
  vectors/           # Test vectors from COSE Working Group
```

### Test Categories in test_cose.c

| Category | Description |
|----------|-------------|
| Sign1 Tests | Single-signer signature creation and verification |
| Encrypt0 Tests | Symmetric encryption and decryption |
| Mac0 Tests | Symmetric MAC creation and verification |
| Sign Tests | Multi-signer messages |
| Encrypt Tests | Multi-recipient encryption |
| Mac Tests | Multi-recipient MAC |
| Key Tests | COSE_Key encoding and decoding |
| Error Tests | Invalid inputs, tampered messages |
| Detached Payload Tests | Messages with external payloads |
| External AAD Tests | Additional authenticated data |

---

## Writing Tests

### Test Function Pattern

```c
static int test_example(void)
{
    int ret = 0;
    /* Setup */
    ecc_key key;
    uint8_t buf[256];

    wc_ecc_init(&key);

    /* Test operation */
    ret = wc_CoseSign1_Sign(...);
    if (ret != WOLFCOSE_SUCCESS) {
        printf("FAIL: sign returned %d\n", ret);
        goto cleanup;
    }

    /* Verify result */
    ret = wc_CoseSign1_Verify(...);
    if (ret != WOLFCOSE_SUCCESS) {
        printf("FAIL: verify returned %d\n", ret);
        goto cleanup;
    }

    printf("PASS: example test\n");
    ret = 0;

cleanup:
    wc_ecc_free(&key);
    return ret;
}
```

### Adding Tests to Suite

In `test_cose.c`:

```c
int run_cose_tests(void)
{
    int ret = 0;

    /* Existing tests... */

    ret = test_example();
    if (ret != 0) return ret;

    return 0;
}
```

---

## Test Vectors

The `tests/vectors/` directory contains test vectors from:
- COSE Working Group examples
- RFC 9052 examples
- Custom edge case vectors

Vector format is typically CBOR diagnostic notation or hex dumps with expected outputs.

---

## See Also

- [[Getting Started]]: Build instructions
- [[Macros]]: Test configuration macros
- [[Project Structure]]: Source file layout
