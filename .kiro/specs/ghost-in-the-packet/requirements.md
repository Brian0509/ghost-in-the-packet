# Ghost in the Packet requirements

## Goal

Teach players to choose the mechanism that addresses the bottleneck or risk at a particular point in a phone-to-website connection. Situations should feel like real service design decisions, rather than vocabulary questions.

## Current game loop

1. A run selects three security situations from five, plus two performance situations, then orders them along the phone-to-website route.
2. An English field guide introduces the connection path and mechanisms before play.
3. The main layout is an illustrated network world with a mobile phone, small cell, 5G core, ISP router, DNS resolver, edge server, and data center. On desktop, the map and a scrollable mission console sit side by side; on narrow screens, the map stays visible while the player scrolls through the console. Launching the packet reveals two trace clues and moves it along the mapped path to the faulty equipment, where it stops. The player clicks that equipment; an incorrect location gives feedback and may be retried.
4. A fixed toolbox offers five security mechanisms (SUCI, 5G AKA, DNSSEC, HTTPS/TLS, MFA) and two performance mechanisms (small cells, CDN/edge). Each card shows a short explanation and the layer it serves before play, and a reference shortcut opens the cards without leaving the map. The order varies by case, so option length and position do not reveal the answer.
5. An incorrect mechanism leaves the packet stopped, explains why that mechanism does not address the issue, and disables only that attempted mechanism. The player can keep trying until the right repair is deployed.
6. The correct mechanism moves the packet to its destination, labels the applied mechanism beside the affected map node, and enables the next incident. The end screen reports the number of deployments per incident and total attempts. A seed link reproduces the same situations.

## Content constraints

- The player is a network/service designer. SUCI and 5G AKA are not user-controlled phone switches.
- SUCI concerns subscriber identity privacy in supported 5G standalone registration.
- 5G AKA addresses mobile network authentication, not website login.
- DNSSEC validates signed DNS data origin and integrity; it does not provide confidentiality.
- HTTPS/TLS authenticates the website and protects browser-to-server transport; it does not prove that a website's business claims are honest.
- MFA reduces reliance on one password; it is not a complete defense against phishing.
- Small cells address local access capacity in a crowded venue; they require operator deployment.
- CDN/edge delivery can reduce distance to cacheable content; it does not fix all dynamic requests or radio congestion.
- All packet traces and indicators are illustrative, not live measurements.
- DNS lookup is a branch query from the ISP router, not an inline hop on every web data packet.

## Acceptance criteria

- Five rounds per run: three security, two performance.
- Every round requires inspecting two trace clues and locating the fault before the fixed toolbox becomes available.
- A wrong deployment does not advance the round or reveal the correct answer; the player can try another tool until the packet moves again.
- A correct deployment visibly moves the packet to the destination and unlocks the next incident.
- The world map shows the mechanism labels gained during a run; on a narrow screen it can be explored by horizontal scrolling.
- Players can read the map and incident/tool explanations in one viewport on desktop; each tool has a visible meaning before the player can deploy it.
- A copied seed URL reproduces the same scenario selection and order.
- The game works with keyboard and pointer and remains readable at 360 px width.
- All visible copy is in English.
- The game explicitly says it does not capture live traffic.

## Remaining work

- Browser playtest on desktop and mobile widths.
- Verify each case's technical copy against primary sources.
- Continue substantive iteration in Kiro and record exactly how it contributed to this redesigned version.
- Prepare public repository, license, hosted demo, and submission video before entering Kiroween.

