# Hi, I'm Tobi (NaKip) 👋

GenLayer Intelligent Contracts (Python, GenVM) with lightweight web frontends. Built and tested on GenLayer Studio: validator consensus on web data, quote-backed verdicts, and read-back verification of every write. Each repo's README documents behavior, edge cases and known limits.


**Building on:** [GenLayer](https://www.genlayer.com)

---

## What I build

My contracts use validator consensus (equivalence principle) on non-deterministic inputs such as live web pages and LLM judgments. State is written only when validators agree, and outputs are constrained: quotes must appear in the source page, rules come from fixed tables, and every write is verified by a read-back.

| Project | What it does | Code |
|---|---|---|
| **LicenseScout** | Paste a GitHub repo. Validators read its license and must agree on it (MIT, Apache-2.0, BSD, GPL). The quote has to appear on the page. | [contract](https://github.com/Obitotobi1/licensescout) · [app](https://github.com/Obitotobi1/licensescout-app) · [live](https://obitotobi1.github.io/licensescout-app/) |
| **TriageDesk** | A public inbox: validators sort each ticket into BUG, FEATURE, QUESTION or SPAM. | [contract](https://github.com/Obitotobi1/triagedesk) · [app](https://github.com/Obitotobi1/triagedesk-app) |
| **NumberFeed** | A tiny oracle: validators read a number from a web page and must agree within 1%. Alerts on big changes. | [contract](https://github.com/Obitotobi1/numberfeed) · [app](https://github.com/Obitotobi1/numberfeed-app) |
| **DisputeCourt** | Open a dispute, get a validator-consensus verdict, appeal once, and build an on-chain win/loss record. | [contract](https://github.com/Obitotobi1/dispute-judge) · [app](https://github.com/Obitotobi1/dispute-court-app) |
| **QuorumVote** | Polls where validators grade each answer against a rubric. Only passing answers count. | [contract](https://github.com/Obitotobi1/quorumvote) · [app](https://github.com/Obitotobi1/quorumvote-app) |
| **CallBook** | A public track record for predictions, with fixed hit and miss conditions, settled by validators with a quote from the page. | [contract](https://github.com/Obitotobi1/callbook-contract) · [app](https://github.com/Obitotobi1/callbook) |
| **PageWatch** | Watch a key sentence on a public page. Validators confirm it, anyone can re-check, and the history is on-chain. | [contract](https://github.com/Obitotobi1/pagewatch-contract) · [app](https://github.com/Obitotobi1/pagewatch) |
| **PledgeBoard** | Public pledges with deadlines, confirmed only when the evidence page proves it. | [contract](https://github.com/Obitotobi1/pledgeboard-contract) · [app](https://github.com/Obitotobi1/pledgeboard) |
| **ProofLink** | Prove a wallet controls a public web page: validators fetch the page and agree that a wallet-bound code is on it. | [contract](https://github.com/Obitotobi1/prooflink-contract) · [app](https://github.com/Obitotobi1/prooflink) |
| **SourceCheck** | Check whether a web page really supports a claim. Validators read the live page and agree on a verdict, with a quote. | [contract](https://github.com/Obitotobi1/sourcecheck-contract) · [repo](https://github.com/Obitotobi1/sourcecheck) |
| **Bounty Board** | Pays out GitHub issue bounties after validators check the merged pull request. | [repo](https://github.com/Obitotobi1/bounty-board) |
| **Parametric Payout** | Web-verified parametric payouts, using a tolerance-based validator equivalence rule. | [repo](https://github.com/Obitotobi1/GenLayer-Parametric-Payout) |
| **Work Verifier** | Evaluates a written submission against a fixed checklist: APPROVED, REJECTED or NEEDS_REVIEW. | [repo](https://github.com/Obitotobi1/GenLayer-Work-Verifier) |

## How I build

- **The model can't invent facts.** A quote must appear on the page, or the answer is `UNKNOWN`.
- **Fixed rules live in code, not in the prompt.** For example, what a license allows comes from a table in the contract.
- **Every write is checked by reading it back.** A receipt alone is never treated as success.
- **Honest write-ups.** Each README says what the project does and what it does not do.

## Tools

`Python` · `GenVM / Intelligent Contracts` · `GenLayer Studio` · `genlayer-js` · `HTML + JavaScript` · `MetaMask` · `GitHub Pages`

---

The pinned repos below are the best place to start.
