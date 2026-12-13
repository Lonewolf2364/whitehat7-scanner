# WhiteHat-7 Scanner

A browser-based static scanner for Solidity smart contracts. Paste source code or load a `.sol` file and it flags common vulnerabilities and malicious patterns, with severity, line numbers and suggested fixes. Everything runs locally in your browser. No code is uploaded anywhere.

Part of the WhiteHat-7 DeFi security research project.

## What it detects

**Bugs**
- Reentrancy (state changes after an external call)
- Missing access control, including unprotected `initialize`
- `tx.origin` authorization
- `delegatecall` to external code
- Reachable `selfdestruct`
- Unchecked low-level call results
- Solidity below 0.8 without SafeMath
- Weak randomness, timestamp dependence
- Spot-price oracles and Chainlink feeds without staleness checks
- `ecrecover` without validation
- Unbounded loops, floating pragma, inline assembly

**Malware and rug-pull patterns**
- Owner-controlled minting
- Blacklists and bot-blocking controls
- Fee or tax setters with no cap
- Trading toggles and adjustable max-wallet limits
- Full-balance sweeps to a privileged account
- Balance seizure for arbitrary accounts
- Hardcoded privileged addresses (backdoors)
- Raw `sstore` writes, opaque hex payloads, upgradeable logic

## Usage

1. Open `index.html` in any modern browser, or use the hosted version if GitHub Pages is enabled.
2. Paste a contract, or click **Load .sol file**.
3. Click **Scan contract**.
4. Filter by severity or category, and use **Copy report** to export the findings as Markdown.

Two built-in samples (a vulnerable vault and a rug-pull token) let you check the scanner works.

## Hosting on GitHub Pages

Settings, then Pages, then deploy from the `main` branch and the root folder. The scanner is a single static file, so no build step is needed.

## Limitations

This is pattern-based static analysis. It is fast and useful for triage, but:

- It produces false positives and false negatives.
- It does not understand business logic, economic exploits or cross-contract interactions.
- It scans one file at a time and cannot follow imports or inherited code.
- A clean result does not mean a contract is safe.

Always verify findings by hand and get a professional audit before deploying funds.

## Roadmap

- [ ] More bug classes from real bounty work
- [ ] Deeper ERC-20 honeypot checks
- [ ] Multi-file and import support
- [ ] Solana (Rust) program checks
- [ ] AI-assisted triage of findings

## Contributing

Issues and pull requests are welcome, especially new detection rules and false-positive reports. When reporting a false positive, include the smallest contract snippet that triggers it.

## Disclaimer

This tool is provided for educational and defensive security purposes. It comes with no warranty, and the authors are not liable for losses resulting from its use or from relying on its output.

## License

Source-available for non-commercial use (personal, educational and research). Commercial use, including paid audits, paid services and resale, requires a separate written license. See [LICENSE](LICENSE) for the full terms, and contact the repository owner for commercial licensing.
