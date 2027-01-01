# Awesome-Voice-Call-Integrity-Trust

# Top Voice Call Integrity & Trust Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on STIR/SHAKEN Authentication, Branded Caller ID (BCID), Robocall Mitigation, Caller Reputation & Anti-Spoofing*  
**Last updated: January 2027**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Voice Call Integrity & Trust**. These tools authenticate caller identity using cryptographic protocols (STIR/SHAKEN, RFC 8224/8225), display verified Rich Call Data (RCD) / Branded Caller ID, monitor phone number reputation, and block robocalls, CLI spoofing, and voice fraud across carrier, enterprise, and mobile networks.

**Examples** include Twilio Voice Integrity, Hiya, First Orion, Numeracle, TransUnion, TNS, Bandwidth, Vonage, Sinch, and Telnyx (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for STIR/SHAKEN signing/verification, SIP anti-spoofing, SIP risk scoring, self-hosted call screening, and privacy-first mobile spam blocking — ideal for telecom engineers, VoIP architects, compliance teams, and security researchers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Twilio Voice Integrity](https://twilio.com)**  
  Cloud communications trust suite offering STIR/SHAKEN call signing, Branded Calling with Rich Call Data (RCD), and automated carrier reputation remediation.

- **[Hiya](https://www.hiya.com/)**  
  Voice performance and security platform providing Hiya Connect Branded Call, AI-powered scam/spam detection, and global carrier reputation management.

- **[First Orion](https://firstorion.com)**  
  Enterprise call protection and Branded Communication (INFORM & ENGAGE) provider delivering verified caller logos, call reasons, and real-time scam blocking.

- **[Numeracle](https://numeracle.com)**  
  Entity identity and caller ID reputation management platform specializing in Know Your Customer (KYC) vetting, number registration, and spam label remediation.

- **[TransUnion TruContact](https://transunion.com)**  
  Telecom identity and fraud prevention suite combining STIR/SHAKEN certificate management, Branded Call Display (BCD), and spoofed-call detection.

- **[TNS (Transaction Network Services)](https://tnsi.com)**  
  Carrier-grade call authentication, enterprise branded calling, and robocall analytics platform backed by global telecom signaling intelligence.

- **[Bandwidth](https://bandwidth.com)**  
  CPaaS and carrier network provider offering native STIR/SHAKEN attestation, Rich Call Data (RCD) delivery, and toll-free/local number reputation monitoring.

- **[Vonage](https://vonage.com)**  
  Enterprise communications platform supporting STIR/SHAKEN authentication, Number Insight reputation APIs, and verified business caller identity.

- **[Sinch](https://sinch.com)**  
  Global cloud communications provider offering Branded Calling, STIR/SHAKEN compliance, and voice fraud prevention across carrier-grade voice networks.

- **[Telnyx](https://telnyx.com)**  
  Developer-focused communications platform providing A/B/C STIR/SHAKEN attestation, custom STI certificate hosting, and number reputation management.

- **[TransNexus](https://transnexus.com)**  
  Telecom fraud prevention and STIR/SHAKEN software vendor offering ClearIP and NexOSS for out-of-band SHAKEN, robocall mitigation, and toll-fraud blocking.

- **[YouMail Protective Services](https://youmail.com)**  
  Robocall mitigation and brand protection intelligence platform tracking scam campaigns, imposter spoofing, and enterprise phone number reputation.

## Open-Source GitHub Projects

- **[secsipidx (asipto)](https://github.com/asipto/secsipidx)**  
  Complete IETF STIR/SHAKEN (RFC 8224, RFC 8588) CLI tool, REST API server, Go package, and C library (`libsecsipid`) for signing and verifying SIP Identity headers.

- **[libstirshaken (SignalWire)](https://github.com/signalwire/libstirshaken)**  
  Open-source C library implementing STIR/SHAKEN Authentication Service (STI-AS), Verification Service (STI-VS), and Certificate Authority (STI-CA) workflows.

- **[Kamailio (`secsipid` & `stirshaken` modules)](https://github.com)**  
  Carrier-grade open-source SIP server with built-in STIR/SHAKEN attestation/verification, pike flood protection, and dynamic anti-spoofing routing.

- **[OpenSIPS (`stir_shaken` module)](https://github.com/OpenSIPS/opensips)**  
  High-performance open-source SIP proxy supporting full STIR/SHAKEN Authentication and Verification services, certificate caching, and fraud detection.

- **[FreeSWITCH (`mod_stir_shaken`)](https://github.com)**  
  Scalable open-source telephony platform featuring native STIR/SHAKEN signing and verification support for SIP trunks and enterprise PBXs.

- **[Asterisk (`res_stir_shaken`)](https://github.com)**  
  Foundational open-source PBX and telephony engine with built-in STIR/SHAKEN configuration, PASSporT token signing, and incoming call verification.

- **[Falcon (CallerAPI)](https://github.com)**  
  Open-source SIP risk engine written in Go that sits alongside your switch to verify STIR/SHAKEN signers, score every `INVITE`, and block robocalls/fraud with zero added latency.

- **[stirshaken-gate](https://github.com)**  
  Open-source compliance and validation gate that checks FCC Robocall Mitigation Database (RMD) filings and RFC 8225 PASSporT JWS attestations prior to call routing.

- **[stirshaken-identity-decoder](https://github.com/absginc/stirshaken-identity-decoder)**  
  Open-source web utility for decoding SIP `Identity` headers, validating PASSporT JWT signatures, and inspecting `x5u` X.509 certificate chains.

- **[stirshaken-scenarios](https://github.com/agranig/stirshaken-scenarios)**  
  Open-source SIPp XML test suite designed for automated functional and regression testing of STIR/SHAKEN authentication and verification services.

- **[tcs-apis (Neustar)](https://github.com/neustar/tcs-apis)**  
  Open-source OpenAPI Specification (OAS) reference implementation for STIR/SHAKEN Authentication Service (AS) and Verification Service (VS) interfaces.

- **[callscreen (salishforge)](https://github.com)**  
  Self-hosted open-source AI call screening and anti-fraud gateway for SIP/landlines that intercepts scam calls, verifies callers, and blocks robocalls.

- **[CallAttendant](https://github.com)**  
  Python-based automated call screener and robocall blocker that filters incoming landline calls against community blacklists and custom trust rules.

- **[CallShield](https://github.com/SysAdminDoc/CallShield)**  
  Open-source Android spam call and text blocker combining STIR/SHAKEN inspection, on-device ML scoring, and a GitHub-hosted community spam database.

- **[SpamBlocker (aj3423)](https://github.com/aj3423/SpamBlocker)**  
  Privacy-focused open-source Android `CallScreeningService` filter supporting regex rules, STIR/SHAKEN verification checks, and local AI training.

- **[Corta-Spam](https://github.com/cpinan/Corta-Spam)**  
  Zero-tracking, offline-first Kotlin Multiplatform call blocker that screens incoming calls against local rules and bundled spam lists before the phone rings.

- **[OpenCallShield](https://github.com)**  
  MIT-licensed Android call screening app featuring a local Room rule engine and synchronization with a collaborative open-source spam database.

- **[Hushield](https://github.com)**  
  Community-driven, privacy-preserving spam call and SMS filter for iOS using Apple App Attest keys instead of user PII or accounts.

- **[Secure-Dialer](https://github.com)**  
  100% offline, zero-permission FOSS Android dialer with built-in offline spam call blocking and encrypted local contact storage.

### Additional Strong Open-Source Options

- **[voip-callerid-spoofing-lab](https://github.com)** for hands-on defensive testing of CLI spoofing, SIP/TLS, and STIR/SHAKEN controls on Asterisk.
- **[AI-Number-Blocklist](https://github.com)** for importing 44,000+ E.164 robocaller numbers into office PBXs and SIP filters.
- **[STIR_SHAKEN_Certificates](https://github.com/wspr-ncsu/STIR_SHAKEN_Certificates)** for academic research datasets of STI-CA certificate chains and signing authorities.
- **[Fail2Ban + Sngrep + Wireshark](https://github.com)** for detecting SIP brute-force/toll-fraud anomalies and inspecting `Identity` headers in PCAPs.
- **[libphonenumber (Google)](https://github.com)** for validating E.164 numbering plans, carrier metadata, and caller ID formatting.

**Frameworks for building custom systems**: Combine **Kamailio** or **OpenSIPS** with **secsipidx** (or **libstirshaken**) and **Falcon** to build a compliant, carrier-grade STIR/SHAKEN signing, verification, and anti-robocall gateway.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
