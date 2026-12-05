# Hi, I'm Tobi (NaKip) 👋

I build small, working **GenLayer Intelligent Contracts** and the web apps around them. Each project is deployed, tested with real transactions on GenLayer Studio, and written up with its limits stated plainly.

**Building on:** [GenLayer](https://www.genlayer.com)

---

## What I build

I like contracts where several validators read something from the web and have to **agree** before anything is saved, with safety checks so the model can't just make things up.

| Project | What it does | Code |
|---|---|---|
| **LicenseScout** | Paste a GitHub repo. Validators read its license and must agree on it (MIT, Apache-2.0, BSD, GPL). The quote has to appear on the page. | [contract](https://github.com/Obitotobi1/licensescout) · [app](https://github.com/Obitotobi1/licensescout-app) · [live](https://obitotobi1.github.io/licensescout-app/) |
| **TriageDesk** | A public inbox: validators sort each ticket into BUG, FEATURE, QUESTION or SPAM. | [contract](https://github.com/Obitotobi1/triagedesk) · [app](https://github.com/Obitotobi1/triagedesk-app) |
| **NumberFeed** | Register a web page, and validators read a number from it and must agree within 1%. Alerts on big changes. | [app](https://github.com/Obitotobi1/numberfeed-app) |
| **PledgeBoard** | Public pledges with deadlines, confirmed only when the evidence page proves it. | [repo](https://github.com/Obitotobi1/pledgeboard) |
| **Work Verifier** | Live-tested in GenLayer Studio: APPROVED, REJECTED and NEEDS_REVIEW. | [repo](https://github.com/Obitotobi1/GenLayer-Work-Verifier) |

## How I build

- **The model can't invent facts.** A quote must appear on the page, or the answer is `UNKNOWN`.
- **Fixed rules live in code, not in the prompt.** For example, what a license allows comes from a table in the contract.
- **Every write is checked by reading it back.** A receipt alone is never treated as success.
- **Honest write-ups.** Each README says what the project does and what it does not do.

## Tools

`Python` · `GenVM / Intelligent Contracts` · `GenLayer Studio` · `genlayer-js` · `HTML + JavaScript` · `MetaMask` · `GitHub Pages`

---

The pinned repos below are the best place to start.
