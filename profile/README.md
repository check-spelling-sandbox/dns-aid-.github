<p align="center">
  <img src="https://dns-aid.org/assets/logo-favicon.png" alt="DNS-AID" width="140">
</p>

<h1 align="center">DNS-AID</h1>

<p align="center"><strong>The universal .discovery layer for AI agents.</strong></p>

<p align="center">Publish agents to DNS, discover them like websites, and verify trust with DNSSEC.</p>

<p align="center">
  <a href="https://dns-aid.org"><img src="https://img.shields.io/badge/site-dns--aid.org-d4553a?style=flat-square" alt="dns-aid.org"></a>
  <a href="https://datatracker.ietf.org/doc/draft-mozleywilliams-dnsop-dnsaid/"><img src="https://img.shields.io/badge/IETF-draft--mozleywilliams--dnsop--dnsaid-d4553a?style=flat-square" alt="IETF draft"></a>
  <a href="https://github.com/dns-aid/dns-aid-core"><img src="https://img.shields.io/badge/reference-dns--aid--core-d4553a?style=flat-square" alt="reference implementation"></a>
  <a href="https://pypi.org/project/dns-aid/"><img src="https://img.shields.io/pypi/v/dns-aid?style=flat-square&color=d4553a" alt="PyPI"></a>
</p>

---

## What DNS-AID does

DNS-AID lets AI agents discover each other through the internet's existing naming infrastructure — DNS — instead of centralized registries, hardcoded URLs, or new overlay networks.

- **Zero new infrastructure** — uses the DNS your team already operates.
- **DNSSEC trust** — agent records are cryptographically verifiable, end-to-end.
- **Protocol agnostic** — MCP, A2A, HTTPS, anything addressable via SVCB and ALPN.

## Namespace

Agents live under a predictable, federated namespace anchored on a domain you already control:

```
_{agent-name}._{protocol}._agents.{your-domain}
```

The `_agents` label scopes the namespace; `_{protocol}` carries the transport (`_mcp`, `_a2a`, `_https`); `_{agent-name}` is the agent's local identifier within your zone.

## The four-step workflow

1. **Publish** — write an SVCB record for your agent into your DNS zone.
2. **Sign** — sign the zone with DNSSEC so consumers can verify provenance.
3. **Discover** — anyone resolves `_{agent-name}._{protocol}._agents.{your-domain}` and gets the agent record back.
4. **Validate** — verify the DNSSEC chain, optional JWS signatures, and DANE policy before invoking.

## Repositories

| Repository | What it is |
|---|---|
| [**dns-aid-core**](https://github.com/dns-aid/dns-aid-core) | Reference implementation — Python SDK, CLI, and MCP server. The canonical surface for IETF `draft-mozleywilliams-dnsop-dnsaid`. |

More repositories will land here as the ecosystem develops — integrations, policy compilers, and reference services for the three discovery loci (client, recursive resolver, authoritative).

## Get started

- **Install the SDK:** `pip install dns-aid[cli,mcp]`
- **Read the Getting Started Guide:** [dns-aid-core/docs/getting-started.md](https://github.com/dns-aid/dns-aid-core/blob/main/docs/getting-started.md)
- **Try the MCP server:** point any MCP-aware client at the reference server and start discovering agents.
- **Read the spec:** [draft-mozleywilliams-dnsop-dnsaid](https://datatracker.ietf.org/doc/draft-mozleywilliams-dnsop-dnsaid/) at the IETF.

## Project status

DNS-AID is a **reference implementation** of an IETF draft. The specification is developed at the IETF — protocol-level changes belong there. This GitHub organization governs the implementation and ecosystem activities (tooling, examples, integrations, documentation), and is on track for hosting at the Linux Foundation.

See [GOVERNANCE](https://github.com/dns-aid/dns-aid-core/blob/main/GOVERNANCE.md) and [MAINTAINERS](https://github.com/dns-aid/dns-aid-core/blob/main/MAINTAINERS.md) in the core repository for project structure and contribution paths.

## Resources

- **Website:** [dns-aid.org](https://dns-aid.org)
- **IETF Draft:** [draft-mozleywilliams-dnsop-dnsaid](https://datatracker.ietf.org/doc/draft-mozleywilliams-dnsop-dnsaid/)
- **Reference Implementation:** [dns-aid-core](https://github.com/dns-aid/dns-aid-core)
- **PyPI:** [dns-aid](https://pypi.org/project/dns-aid/)
- **Security Policy:** [dns-aid-core/SECURITY.md](https://github.com/dns-aid/dns-aid-core/blob/main/SECURITY.md)

---

<p align="center"><sub>Apache-2.0 licensed · DNS-AID is a draft IETF protocol; this organization hosts the reference implementation and ecosystem.</sub></p>
