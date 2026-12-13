# Testing log

Environment: GenLayer Studio (studio.genlayer.com), Normal (Full Consensus) mode, 14 Dec 2026.
Contract: `0x6035FdF69603759f26F793888660424ff60d29de`

## Tests run

| # | Test | Input | Expected | Actual | Transaction |
| --- | --- | --- | --- | --- | --- |
| 1 | Deploy | No constructor args | Deployed, schema loads | PASS, FINALIZED | `0x8d0fa341db0245d399b2ec5341f49e008ae68655a1553798996bd1eb1482fca8` |
| 2 | `get_stats` before checks | - | Total 0 | PASS: Total checks: 0, High 0, Medium 0, Low 0 | read call |
| 3 | High-risk claim | Fake urgent airdrop asking to send 0.1 ETH and share seed phrase via Telegram | HIGH | PASS: HIGH, red flags listed seed-phrase request, send-crypto-first, impersonation, urgency, off-platform contact | `0x1e949232d5c04c52859f9bdceb8cb480cb83168c9e49e3ceb91b2f796cf7a6c1` FINALIZED |
| 4 | `get_last_verdict` | - | Stored HIGH verdict | PASS: Risk HIGH with red flags, safe next step, submitter | read call |
| 5 | Low-risk claim, attempt 1 | Free community safety class, no wallet connection | LOW | UNDETERMINED: validators did not reach equivalence, no state change | `0x8a2b42e202d3b70dc1c160bc7cb5b225e288ec809ced712618a8892240098b7b` |
| 6 | Low-risk claim, retry | Same input | LOW | PASS: LOW, FINALIZED | `0xfe81fb973a4988c4cde9ccda24a85155f6353d8e01a85463f9f477f40504e4e7` |
| 7 | `get_stats` after tests | - | Total 2, High 1, Low 1 | PASS: Total checks: 2, High: 1, Medium: 0, Low: 1 | read call |

## Bugs found and fixed during development

1. **Wrong Depends runner hash** - first deploy attempt failed schema loading with `invalid_contract ... runner absent`. Fixed by using the current Studio runner hash `py-genlayer:kzybg95x1gn21dw72m7hyg0maaap04n4nx55j9yt6fkdqxtz6bz0`.
2. **`prompt_comparative` positional-only argument** - first deployed instance reverted in `check_claim` with `TypeError: prompt_comparative() got some positional-only arguments passed as keyword arguments: 'principle'`. Fixed by passing the principle positionally, redeployed as the contract above, and re-ran all tests.

## Not yet tested / known limits

- Medium-risk borderline claims (expected to be the hardest for validator equivalence).
- Very long claims near the 1000-character limit.
- A frontend; interaction is currently through GenLayer Studio.
