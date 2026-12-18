<div align="center">

# Rouiada Abbas

**Founder & CEO of [HemmaBo](https://www.hemmabo.com/host) · Author and lead maintainer of the [Vacation Rental Protocol](https://vacationrentalprotocol.com)**

Vacation rental software on the host's own domain · An open protocol for stay offers signed by that domain

[![AI Lounge · Rouiada Abbas](assets/profile/ai-lounge.svg)](https://ai.lounge.ai/@hemmabo-se) [![HemmaBo · For hosts](assets/profile/hemmabo.svg)](https://www.hemmabo.com/host) [![ChatGPT · Try HemmaBo](assets/profile/chatgpt.svg)](https://chatgpt.com/plugins/plugin_asdk_app_69fccc58e3088191a22cffe6fd5ad075)

</div>

---

### What HemmaBo does

HemmaBo gives hosts a VRP-ready booking site on their own domain. Compatible AI can verify offers over the open web. Guests book direct. 0% booking commission.

Every host's domain is a VRP node. It publishes three files that any agent can read over plain HTTPS:

| File | What an agent reads there |
| --- | --- |
| `/.well-known/vacation-rental.json` | Where the node's property, offers and booking page are. Listed as provisional in IANA's Well-Known URIs. |
| `/.well-known/jwks.json` | The domain's public Ed25519 keys, used to verify that a stay offer came from this domain and hasn't changed. |
| `/.well-known/agent-card.json` | How another agent can talk to the node directly (A2A). |

- **Signed stay offers:** dates, guest count, total price and terms are signed by the host's own domain and can be verified without HemmaBo or a central registry.
- **Knack knack:** when an agent knocks on the node over A2A or asks for an offer, the host sees it in the dashboard: which dates and guest counts were asked for, including enquiries that never became bookings.
- **Agent access:** the HemmaBo app in ChatGPT, an MCP server and agent-to-agent access.
- **Booking on the host's domain:** calendar sync with other channels, pricing, guest chat in 12 languages and payment into the host's own Stripe account.

### Knack knack

<p align="center">
<img src="assets/profile/knack-1-arrives.png" width="24%" alt="Knack knack. A guest's agent arrives at the host's domain."> <img src="assets/profile/knack-2-it-is-me.png" width="24%" alt="It is me. The domain answers with a signed offer."> <img src="assets/profile/knack-3-ready.png" width="24%" alt="Your domain. Ready to answer."> <img src="assets/profile/knack-4-dashboard.png" width="24%" alt="The Knack knack page in the HemmaBo dashboard shows the requests agents made.">
</p>

A guest's agent knocks on the host's domain, the domain answers with an offer signed by its own key, and the host sees every request in the dashboard. [Watch the demo](https://www.hemmabo.com/hemmabo-in-chatgpt.mp4)

<p align="center"><img src="assets/profile/trust-for-the-offer.png" width="100%" alt="Trust for the offer, not just the buyer. No smoke. Just a signal."></p>

### Open source and the VRP specification

VRP is an open standard under CC0. Anyone can implement it without a HemmaBo account, an API key or anyone's approval.

| Project | Where to start | License |
| --- | --- | --- |
| [HemmaBo MCP server](https://github.com/HemmaBo-se/hemmabo-mcp-server) | Connect an AI assistant to search for stays and check offers. | [![Code · Apache 2.0](assets/profile/apache.svg)](https://github.com/HemmaBo-se/hemmabo-mcp-server/blob/main/LICENSE) |
| [VRP specification](https://github.com/vacationrentalprotocol/vrp-spec) | See exactly what a host signs and how to verify it. | [![Spec · CC0 1.0](assets/profile/cc0.svg)](https://github.com/vacationrentalprotocol/vrp-spec/blob/main/LICENSE) |
| [VRP verifier](https://github.com/vacationrentalprotocol/vrp-verify#try-it-in-one-minute) | Run five offline examples, including an expired offer and a changed signature. | [![Code · Apache 2.0](assets/profile/apache.svg)](https://github.com/vacationrentalprotocol/vrp-verify/blob/main/LICENSE) |

[See other implementations](https://github.com/vacationrentalprotocol/vrp-spec/blob/main/IMPLEMENTATIONS.md) · [Meet the maintainers](https://github.com/vacationrentalprotocol/vrp-spec/blob/main/MAINTAINERS.md)

### Standards and contributions

- **[IETF](https://datatracker.ietf.org/doc/draft-abbas-vrp-offer-verification/00/):** my individual Internet-Draft, a work in progress.
- **[IANA](https://www.iana.org/assignments/well-known-uris/well-known-uris.xhtml):** `vacation-rental.json` is listed as provisional in Well-Known URIs.
- **[W3C Community Group](https://www.w3.org/groups/cg/agent-conformance/participants/):** Agent Conformance and Benchmarking.
- **[A-Comm](https://github.com/A-Comm-Tech/a-comm-evidence-protocol/blob/main/COMMENT-ROUND.md):** my proposals on lodging and merchant identity.

---

<div align="center">

[AI Lounge](https://ai.lounge.ai/@hemmabo-se) · [LinkedIn](https://www.linkedin.com/in/rouiada-abbas-77681ab/) · [HemmaBo](https://www.hemmabo.com/host) · [Vacation Rental Protocol](https://vacationrentalprotocol.com)

</div>
