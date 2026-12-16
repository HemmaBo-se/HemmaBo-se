# Rouiada Abbas

**Founder & CEO of [HemmaBo](https://www.hemmabo.com/host) · Author and lead maintainer of the [Vacation Rental Protocol](https://vacationrentalprotocol.com)**

I host a holiday home in southern Sweden. When I think about how people will find it, I start with a question a guest might ask before they know my name or the name of the house.

> Can four of us stay in Skåne for the weekend with our dog? What would we pay in total, and how late could we cancel?

I want the host’s own website to be able to answer that question, and the guest’s AI assistant to be able to check who issued the offer.

## What I build

[**HemmaBo**](https://www.hemmabo.com/host) gives hosts a booking website on their own domain and one place to manage prices, calendars, channels and guest messages. Guests can use the HemmaBo app in ChatGPT to find stays and check offers, then book directly with the host. HemmaBo charges hosts 0% booking commission.

I wrote the [**Vacation Rental Protocol (VRP)**](https://github.com/vacationrentalprotocol/vrp-spec) so other booking systems can do this too. A host signs the dates, guest count, total price, terms and booking link together. An agent can verify the signature using the Ed25519 public key published on the host’s domain. Verification requires no HemmaBo account, API key or central trust registry.

HemmaBo is a commercial reference implementation. Independent developers have also built a signing node and a verifier.

[Explore implementations](https://github.com/vacationrentalprotocol/vrp-spec/blob/main/IMPLEMENTATIONS.md) · [Try the verifier](https://github.com/vacationrentalprotocol/vrp-verify) · [Explore HemmaBo’s MCP server](https://github.com/HemmaBo-se/hemmabo-mcp-server)

## Standards and open collaboration

- **IETF** · I submitted [draft-abbas-vrp-offer-verification-00](https://datatracker.ietf.org/doc/draft-abbas-vrp-offer-verification/00/) as an individual Internet-Draft on 15 November 2026.
- **IANA** · The [Well-Known URIs registry](https://www.iana.org/assignments/well-known-uris) lists `vacation-rental.json` as provisionally registered on 19 August 2026.
- **W3C Community Groups** · I contributed to the Agent Conformance and Benchmarking group’s draft paper on the v0.1 reporting format and to discussions on agent discovery in the AI Agent Protocol group.
- **A-Comm Evidence Protocol** · I contributed work on merchant authenticity, lodging and compact signed verification summaries. The [editors’ decision record](https://github.com/A-Comm-Tech/a-comm-evidence-protocol/blob/main/COMMENT-ROUND.md) tracks each proposal.

I edit the VRP specification and maintain it with two colleagues. Our [review process](https://github.com/vacationrentalprotocol/vrp-spec/blob/main/MAINTAINERS.md) is public.

[LinkedIn](https://www.linkedin.com/in/rouiada-abbas-77681ab/) · [HemmaBo](https://www.hemmabo.com/) · [Vacation Rental Protocol](https://vacationrentalprotocol.com)
