# postfiat-validator-toolkit

**A curated set of open-source tools for Post Fiat validator and node operators.**

Running a Post Fiat validator and adjacent infrastructure surfaces a handful of
recurring needs: checking where a wallet stands in the network, locking down the
ports Docker quietly exposes, and understanding node performance on connected
networks. This is an index of small, focused, independently-usable tools built
from real operating experience — each lives in its own repository with its own
README and license.

Nothing here requires an API key or exposes any secret. Everything reads public
data or applies generic, reviewable configuration.

---

## Tools

### [pft-rank](https://github.com/walkonwayvs/pft-rank)
A command-line leaderboard rank checker. Walks the full Post Fiat ledger via the
public `ledger_data` RPC and reports any wallet's balance, overall rank, and
earner rank (excluding system/validator wallets), plus the top holders and the
rank neighborhood around a target wallet. Read-only, no secrets.

### [pft-validator-hardening](https://github.com/walkonwayvs/pft-validator-hardening)
Firewall hardening for a Dockerized Post Fiat validator. Closes the admin RPC
port (5005) that Docker can publish *past* `ufw` by writing its own iptables
rules below the firewall, and rate-limits the public peer port. Includes the
iptables script and a systemd unit that reapplies the rules on every boot.

---

## About

These tools were built by an active Post Fiat validator and node operator and
published as reusable artifacts. Each repository is self-contained — clone the
one you need. Issues and improvements welcome on the individual repositories.

## License

MIT (each linked repository carries its own MIT license).
