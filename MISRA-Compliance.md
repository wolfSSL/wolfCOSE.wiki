# MISRA C Compliance (WIP)

wolfCOSE strives for MISRA C compliance and is checked in CI on every pull request. The project is not yet fully MISRA C:2023 compliant since there is no checker for 2023 that is publicly availible yet. We do fully test and support the 2012 Misra-C standard. Full MISRA C:2023 verification requires commercial tooling (like LDRA, Polyspace, Cppcheck Premium). The current free tooling provides around 80% coverage across syntax, essential type, and data-flow rules.

## Coverage

### MISRA C:2012

Verified via cppcheck's MISRA addon (`--addon=misra`) with all wolfCOSE algorithm and feature macros defined. Covers ~65-75% of decidable MISRA C:2023 rules including:

- Syntax rules (comments, declarations, expressions)
- Control flow rules (goto, switch, loops)
- Declaration and type rules
- Pointer and array rules

**Workflow**: `.github/workflows/misra-2012.yml`

All wolfCOSE and wolfSSL feature macros are explicitly defined so cppcheck checks the full code path rather than enumerating wolfSSL's hundreds of platform `#ifdef` configurations. See [[Macros]] for the complete list.

### MISRA C:2023

MISRA C:2023 is essentially MISRA C:2012 plus Amendments 1-4. Since free tooling does not directly support MISRA C:2023, compliance is approximated using two approaches:

**Strict Compiler Warnings** 17 MISRA-adjacent GCC flags beyond the project's standard `-Wall -Wextra -Wpedantic -Wshadow -Wconversion`:

| Flag | MISRA Rule | Purpose |
|------|-----------|---------|
| `-Wcast-qual` | Rule 11.8 | Const qualifier preservation |
| `-Wstrict-prototypes` | Rule 8.2 | Function declaration completeness |
| `-Wmissing-prototypes` | Rule 8.2 | Missing function prototypes |
| `-Wold-style-definition` | Rule 8.2 | Old-style function definitions |
| `-Wdeclaration-after-statement` | Rule 8.x | C90-style declaration ordering |
| `-Wundef` | Rule 20.9 | Undefined macro in `#if` |
| `-Wfloat-equal` | Rule 13.4 | Float equality comparison |
| `-Wpointer-arith` | Rule 18.x | Pointer arithmetic safety |
| `-Wredundant-decls` | Rule 8.x | Redundant declarations |
| `-Wnested-externs` | Rule 8.x | Nested extern declarations |
| `-Wformat=2` | Rule 21.6 | Format string safety |
| `-Wformat-security` | Rule 21.6 | Format string security |
| `-Wlogical-op` | Rule 12.x | Logical vs bitwise operators |
| `-Wjump-misses-init` | Rule 15.1 | Goto skipping initialization |
| `-Wdouble-promotion` | Rule 10.x | Implicit float-to-double |
| `-Wnull-dereference` | Safety | Null pointer dereference |
| `-Wsign-conversion` | Rule 10.x | Signed/unsigned conversion |

**clang-tidy Checks** covers standard library safety (Amendment 3), deep data-flow analysis, and CERT C rules that map to MISRA 2023 logic:

| Check Category | Coverage |
|---------------|----------|
| `bugprone-*` | Unsafe patterns (buffer overflows, integer overflows, suspicious constructs) |
| `cert-*` | CERT C rules mapping to MISRA 2023 logic |
| `clang-analyzer-*` | Inter-procedural data-flow analysis, pointer tracking |
| `misc-*` | Miscellaneous safety checks (excluding `misc-include-cleaner`) |

**Workflow**: `.github/workflows/misra-2023.yml`

## Coverage Summary

| Area | cppcheck (2012) | Compiler Flags + clang-tidy (2023) | Commercial Tools |
|------|----------------|-----------------------------------|-----------------|
| Syntax Rules | High (~90%) | High (~95%) | 100% |
| Essential Types | Medium (~50%) | High (~80%) | 100% |
| Data Flow | Low (~30%) | Medium (~50%) | 100% |
| Std Lib Safety | Low (~20%) | Medium (~60%) | 100% |

## Known Deviations in wolfCOSE

wolfCOSE has the following documented MISRA deviations:

| Rule | Location | Justification |
|------|----------|---------------|
| Rule 11.8 | `src/wolfcose.c` | Zero-copy CBOR decoder requires casting away `const` for `ctx.buf`. The decoder provably never modifies the input buffer. |

Rule 15.1 (goto) is fully compliant now. All goto statements have been removed.
Rule 17.2 (no recursion) is fully compliant, the CBOR decoder uses iterative traversal with a bounded stack.

## See Also

- [[Macros]]: Configuration macros including all MISRA-related defines
- [[Testing]]: CI pipeline and test infrastructure
