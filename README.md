# Rouiada Abbas

**Founder & CEO of [HemmaBo](https://www.hemmabo.com/host) · Author and lead maintainer of the [Vacation Rental Protocol](https://vacationrentalprotocol.com)**

[![AI Lounge · Rouiada Abbas](assets/profile/ai-lounge.svg)](https://ai.lounge.ai/@hemmabo-se) [![HemmaBo · For hosts](assets/profile/hemmabo.svg)](https://www.hemmabo.com/host) [![ChatGPT · Try HemmaBo](assets/profile/chatgpt.svg)](https://chatgpt.com/plugins/plugin_asdk_app_69fccc58e3088191a22cffe6fd5ad075)

> “Where can six of us stay in Skåne, and what would we pay in total?”

I host Villa Åkerlyckan in southern Sweden. In this demo, the guest gives the HemmaBo app in ChatGPT a region, dates and a guest count. The app finds my villa without being told its name.

I built [HemmaBo](https://www.hemmabo.com/host) to run my booking site, manage my calendar and answer guests. Guests book directly on my site. Hosts pay a monthly subscription and 0% booking commission to HemmaBo.

[![A guest asks about Skåne, the assistant checks an offer and the guest can continue to Villa Åkerlyckan’s site.](https://raw.githubusercontent.com/HemmaBo-se/hemmabo-mcp-server/7d143da26e1507724641797bc8c1c2234bdb9658/assets/readme/verified-stay-flow.jpg)](https://www.hemmabo.com/hemmabo-in-chatgpt.mp4)

[Watch the demo](https://www.hemmabo.com/hemmabo-in-chatgpt.mp4) · Villa Åkerlyckan, 4–5 November 2026. Price shown for those dates only.

## Open source and the VRP specification

I wrote the [Vacation Rental Protocol (VRP)](https://github.com/vacationrentalprotocol/vrp-spec) so a guest’s assistant can check that the dates, guest count, total, terms and booking link came from the host’s website and haven’t changed.

| Project | Where to start | License |
| --- | --- | --- |
| [HemmaBo MCP server](https://github.com/HemmaBo-se/hemmabo-mcp-server) | Connect an AI assistant to search for stays and check offers. | [![Code · Apache 2.0](assets/profile/apache.svg)](https://github.com/HemmaBo-se/hemmabo-mcp-server/blob/main/LICENSE) |
| [VRP specification](https://github.com/vacationrentalprotocol/vrp-spec) | See exactly what a host signs and how to verify it. | [![Spec · CC0 1.0](assets/profile/cc0.svg)](https://github.com/vacationrentalprotocol/vrp-spec/blob/main/LICENSE) |
| [VRP verifier](https://github.com/vacationrentalprotocol/vrp-verify#try-it-in-one-minute) | Run five offline examples, including an expired offer and a changed signature. | [![Code · Apache 2.0](assets/profile/apache.svg)](https://github.com/vacationrentalprotocol/vrp-verify/blob/main/LICENSE) |

You can implement VRP without a HemmaBo account. [See other implementations](https://github.com/vacationrentalprotocol/vrp-spec/blob/main/IMPLEMENTATIONS.md) or [meet the maintainers](https://github.com/vacationrentalprotocol/vrp-spec/blob/main/MAINTAINERS.md).

## Standards and contributions

[IETF](https://datatracker.ietf.org/doc/draft-abbas-vrp-offer-verification/00/) · My individual Internet-Draft is a work in progress.  [IANA](https://www.iana.org/assignments/well-known-uris/well-known-uris.xhtml) · `vacation-rental.json` is provisional.

[W3C Community Group](https://www.w3.org/groups/cg/agent-conformance/participants/) · Agent conformance.  [A-Comm](https://github.com/A-Comm-Tech/a-comm-evidence-protocol/blob/main/COMMENT-ROUND.md) · My proposals on lodging and merchant identity.

[AI Lounge](https://ai.lounge.ai/@hemmabo-se)  ·  [LinkedIn](https://www.linkedin.com/in/rouiada-abbas-77681ab/)  ·  [HemmaBo](https://www.hemmabo.com/host)  ·  [Vacation Rental Protocol](https://vacationrentalprotocol.com)
