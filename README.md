# Ghost in the Packet

An English-language interactive educational prototype for the Kiroween 2026 Costume Contest category. A single illustrated network world shows a phone, small cell, 5G core, ISP router, DNS resolver, edge server, and data center, with nearby home and enterprise users. The map and mission console now share one workspace, so players can read an incident and its mechanism reference while watching the path. All seven tool cards explain their scope and purpose before selection. Players launch a packet, reveal trace clues, click the faulty equipment, and deploy a mechanism. Successful mechanisms appear on the map at the affected segment. The packet stays stopped after a failed repair; players retry until it reaches the destination. Each run includes three security incidents selected from five, plus two performance incidents.

## Run locally

Open `index.html` in a browser. The app has no build step and captures no live network traffic. Google Fonts is optional; the app remains usable offline with fallback fonts.

Public demo: https://ghost-in-the-packet-2026.brian0972938994.chatgpt.site

## Current state

This is a concept prototype. The first version was created with Codex; the challenge mode and specification were then developed in a Kiro IDE session. The current network-world redesign was implemented locally and needs further substantive Kiro iteration before a contest submission. Desktop and mobile layouts have had local browser checks; broader browser testing, a public GitHub repository, a public YouTube upload of the locally recorded demo, and a verified Kiro usage write-up are still needed. The public demo is deployed and the repository includes an MIT license.

The results screen can copy a demo URL with `?seed=N` to repeat the same set and order of incidents. A new run creates a new seed. Results show deployments used for each repair. The five security tools are SUCI, 5G AKA, DNSSEC, HTTPS/TLS, and MFA. The two performance tools are small cells and CDN/edge delivery. The web data path crosses the ISP, edge server, and data center; DNS is drawn as a separate query branch from the ISP router and rejoins the route after lookup. The trace is illustrative, not measured traffic.

## Content notes

The 5G sequence is simplified for beginners. The player acts as a service/network designer, not as a phone user toggling carrier mechanisms. SUCI protects the subscriber-specific portion of the permanent identifier in supported 5G standalone deployments; it does not authenticate websites. DNSSEC validates signed DNS data but does not encrypt DNS queries. HTTPS website authentication is a separate layer. Concert congestion and distant content sources are different performance bottlenecks.

Sources: [GSMA 5G Security Guide](https://www.gsma.com/solutions-and-impact/technologies/security/gsma_resources/5g-security-guide-version-3-0/), [GSMA concert congestion case](https://www.gsma.com/get-involved/gsma-foundry/gsma_resources/5g-first-class-experience-at-concert-scenarios/), [IETF DNSSEC RFC 4033](https://datatracker.ietf.org/doc/html/rfc4033), [Cloudflare CDN performance explanation](https://www.cloudflare.com/learning/cdn/cdn-performance/), [Kiroween 2026 official rules](https://kiroween.devpost.com/rules).

