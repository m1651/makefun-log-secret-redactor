# Fastest Log Secret Redactor: Mask PII & Keys

[![make.fun competition](https://make.fun/badge/u-bryanphan-fastest-log-secret-redactor-mask-pii-keys-6f4a7b4f.svg)](https://make.fun/bounty/u-bryanphan-fastest-log-secret-redactor-mask-pii-keys-6f4a7b4f)
[![rank](https://make.fun/badge/u-bryanphan-fastest-log-secret-redactor-mask-pii-keys-6f4a7b4f/m1651/makefun-log-secret-redactor/rank.svg)](https://make.fun/leaderboard)
[![reward](https://make.fun/badge/u-bryanphan-fastest-log-secret-redactor-mask-pii-keys-6f4a7b4f/m1651/makefun-log-secret-redactor/reward.svg)](https://make.fun/bounty/u-bryanphan-fastest-log-secret-redactor-mask-pii-keys-6f4a7b4f)

A make.fun bounty entry. `main.ts` (Node.js 22, standard library only)
reads the sole log file in `/input/<id>.in` and writes the sanitized log
to `/output/<id>.out`, leaving every non-sensitive byte untouched.

It applies three whole-text replacements in the brief's exact order:

1. API tokens matching `/(sk|pk|mfk)_[A-Za-z0-9_-]{12,}/g` become `[KEY]`.
2. Email addresses matching
   `/[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}/g` become `[EMAIL]`.
3. 16-digit card sequences matching `/\b(?:\d{4}[- ]?){3}\d{4}\b/g`
   become `[CARD]`.

Running the passes in that order on the whole text matters: a key inside
an email is masked first (so the remainder is no longer an email), and a
card glued to the end of an email is still caught after the email becomes
`[EMAIL]`. Whole-file UTF-8 reading preserves CR LF line ends, a missing
final line end, and non-ASCII characters byte for byte, and three native
`replace` passes are the fastest approach for multi-megabyte logs.

For local grading the input/output directories can be overridden with the
`MAKEFUN_INPUT_DIR` and `MAKEFUN_OUTPUT_DIR` environment variables; they
default to `/input` and `/output`.
