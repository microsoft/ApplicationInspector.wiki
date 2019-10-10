## Rule Organization

This document describes the general way that rule identifiers are organized.

### Prefixes

Each AppInspector rule must have a unique identifier. Technically, this is opaque (just a string),
and isn't limited by size or structure. However, for readability and consistency, we'll use the following
scheme.

All built-in AppInspector rules start with `AI`. Currently, the next digit is `0` for all rules, but we
reserve digits 0-4 for built-in rules. If you write your own, please either choose a different first digit
(`AI512345`) or a different prefix altogether (`FOO123456`).

### Identifier Stability

This is important. Do not rely on build-in AppInspector rules having a stable identifier. If we move or
modify a rule, we may change the identifier at any time. Instead, use the tags associated with a rule as
something that we will try to keep stable.

(While AppInspector is in Public Preview, please do not rely on *anything* remaining stable.)

### Organization

AppInspector rules are organized by topic are first (cryptography, data, operating system integration), and
then by sub-area. In some cases, it makes sense to organize by programming language, but we'd prefer to keep
that to a minimum.

* Metrics (AI010000)
 * Logging Calls (AI010100)
 * Classes (AI010200)
 
* Security Features
 * Authentication (AI021000)
 * Authorization (AI021200)
 
* Control Flow
 * Dynamic Execution
 * Process
* Cryptography (AI050000)
 * External Libraries (AI051000)
 * Hash Algorithms (AI052000)
 * Algorithm Implementation (AI053000)
 * Encoding (AI054000)
 * Crypto Currency (AI054500)
 * Randomness (AI055000)
 * Encryption (AI555500)
 * Key Derivation (AI056000)
 * Protocol (AI057000)