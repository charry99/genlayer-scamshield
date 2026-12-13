# ScamShield Community Checker

A GenLayer Intelligent Contract that helps crypto beginners check a suspicious message before they act on it. Paste the claim (never a seed phrase); GenLayer LLM validators independently assess it and must agree on the risk level and the meaning of the explanation. The verdict, red flags, safe next step, submitter and community statistics are stored on-chain.

Built by Prasad Reddy ([@charry99](https://github.com/charry99)) as the GenLayer companion to [ScamLens](https://github.com/charry99/scamlens).

## Deployed contract (GenLayer Studio)

- Address: `0x6035FdF69603759f26F793888660424ff60d29de`
- Explorer: https://explorer-studio.genlayer.com/address/0x6035FdF69603759f26F793888660424ff60d29de
- Deploy transaction: `0x8d0fa341db0245d399b2ec5341f49e008ae68655a1553798996bd1eb1482fca8` (FINALIZED)
- Source: [`contracts/scamshield_community_checker.py`](contracts/scamshield_community_checker.py)

## Why an Intelligent Contract?

Scam messages are subjective, fast-changing natural language. A normal deterministic contract cannot judge them. ScamShield uses GenLayer's non-deterministic LLM execution (`gl.nondet.exec_prompt`) with the Comparative Equivalence Principle (`gl.eq_principle.prompt_comparative`): validators may word the explanation differently, but they must agree on the risk level and on the meaning of the red flags and safe next step. That makes the verdict a consensus judgment, not one model's opinion.

## Methods

| Method | Type | Description |
| --- | --- | --- |
| `check_claim(claim)` | write | Assess a 20-1000 character suspicious message. Returns risk, red flags and safe next step; stores the verdict. |
| `get_last_verdict()` | view | Latest risk level, red flags, safe next step and submitter. |
| `get_stats()` | view | Total / High / Medium / Low check counts. |
| `get_safety_rules()` | view | Plain-language safety rules for beginners. |

Safety by design: input length is enforced, the claim is treated as untrusted data (not instructions), the prompt forbids asking for secrets or payments, output is parsed as strict JSON with a safe MEDIUM fallback, and only LOW/MEDIUM/HIGH can be stored.

## Real tests (14 Dec 2026, GenLayer Studio, full consensus)

1. **High-risk claim** - a fake urgent airdrop asking to send ETH and share a seed phrase.
   - Result: **HIGH** - asks for a seed phrase, demands sending crypto first, fake airdrop/impersonation, urgency and off-platform contact.
   - Transaction: `0x1e949232d5c04c52859f9bdceb8cb480cb83168c9e49e3ceb91b2f796cf7a6c1` (FINALIZED)
2. **Low-risk claim** - a free community class about never sharing seed phrases, no wallet connection needed.
   - Result: **LOW**. The first attempt ended UNDETERMINED (validators did not reach equivalence); a retry reached consensus and finalized.
   - Transaction: `0xfe81fb973a4988c4cde9ccda24a85155f6353d8e01a85463f9f477f40504e4e7` (FINALIZED)
3. **Stats after both tests:** `Total checks: 2 | High: 1 | Medium: 0 | Low: 1`

See [TESTING.md](TESTING.md) for the full test log, including two bugs found and fixed during development.

## Run it yourself

1. Open [GenLayer Studio](https://studio.genlayer.com/contracts), create a contract file and paste `contracts/scamshield_community_checker.py`.
2. Deploy (no constructor arguments).
3. Call `check_claim` with a suspicious message, then read `get_last_verdict` and `get_stats`.

## Limitations

- Educational aid only, not financial or security advice. Always verify through official channels.
- Only the latest verdict is stored; statistics are aggregate counts.
- LLM consensus can occasionally be UNDETERMINED; retrying is safe.
- Never paste seed phrases, private keys or passwords into any checker, including this one.

## Roadmap

- Per-user check history and a community leaderboard of reported scam patterns.
- Optional link/domain reputation checks via web access in the contract.
- A simple frontend so non-technical users can check a message in one click.

## License

MIT - see [LICENSE](LICENSE). Original code written for this project; only standard GenLayer APIs are used.
