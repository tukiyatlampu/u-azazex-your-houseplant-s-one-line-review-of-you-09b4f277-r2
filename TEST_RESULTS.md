# Test Results

Verified locally on 2026-12-08 with Node.js v24.22.1 (standard library only, no dependencies).

| Check | Result |
| --- | --- |
| `node main.ts` exit code | 0 |
| stdout byte-identical to `entry.txt` (`cmp`) | identical |
| `entry.txt` size | 194 bytes / 192 characters (cap 199) |
| Trailing newline in `entry.txt` / stdout | none |
| `MAKEFUN_OUTPUT_DIR` run exit code | 0 |
| Output-dir `entry.txt` byte-identical (`cmp`) | identical, mode 644, 194 bytes |
| `.makefun/owner.json` size | 58 bytes (space after colon, trailing newline) |
| Live make.fun badges in `README.md` | 3 |
| File modes in package | 644 |

All checks pass.
