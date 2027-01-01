![Awesome Voice Call Integrity & Trust Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# Awesome Voice Call Integrity & Trust

## 🛡️ Top STIR/SHAKEN, Branded Caller ID & Robocall Mitigation Ecosystem

**Curated List of Enterprise SaaS Platforms & Open-Source GitHub Projects**  
*Focused on STIR/SHAKEN Call Authentication (RFC 8224/8225), Branded Caller ID (BCID / Rich Call Data), Robocall Mitigation, Caller Reputation Management & Anti-Spoofing*  
**Last updated: January 2027**

This repository tracks leading **SaaS platforms** and **open-source projects** for **Voice Call Integrity & Trust**. These solutions authenticate caller identity using cryptographic protocols (STIR/SHAKEN, PASSporT), display verified Rich Call Data (RCD) / Branded Caller ID, monitor phone number reputation, and block robocalls, CLI spoofing, and voice fraud across carrier, enterprise, and mobile networks.



**Examples** include Twilio Voice Integrity, Hiya, First Orion, Numeracle, TransUnion, TNS, Bandwidth, Vonage, Sinch, and Telnyx (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for STIR/SHAKEN signing/verification, SIP anti-spoofing, SIP risk scoring, self-hosted call screening, and privacy-first mobile spam blocking — ideal for telecom engineers, VoIP architects, compliance teams, and security researchers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global voice call integrity, STIR/SHAKEN, and robocall mitigation market is estimated at **$4.5B–$6B+ annually**, driven by regulatory mandates (FCC TRACED Act, CRTC) and enterprise demand for Branded Caller ID. The market is **moderately fragmented**, with large CPaaS/telecom incumbents (Twilio, TransUnion, Sinch, Vonage) dominating carrier-scale attestation while specialized identity and reputation vendors (Hiya, First Orion, Numeracle, TransNexus) compete on analytics, KYC vetting, and branded call delivery.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Twilio Voice Integrity](https://twilio.com)** | Cloud communications trust suite offering STIR/SHAKEN call signing, Branded Calling with Rich Call Data (RCD), and automated carrier reputation remediation. | `$0.0085/min` | `$15.50` free trial credit, no CC required | `$4.4B rev` |
| **[TransUnion TruContact](https://transunion.com)** | Telecom identity and fraud prevention suite combining STIR/SHAKEN certificate management, Branded Call Display (BCD), and spoofed-call detection. | `$500/mo` | 30-day enterprise PoC trial | `$4.1B rev` |
| **[Sinch](https://sinch.com)** | Global cloud communications provider offering Branded Calling, STIR/SHAKEN compliance, and voice fraud prevention across carrier-grade voice networks. | `$0.009/min` | Free developer account with `$25` trial credit | `$2.8B rev` |
| **[Vonage](https://vonage.com)** | Enterprise communications platform supporting STIR/SHAKEN authentication, Number Insight reputation APIs, and verified business caller identity. | `$0.013/min` | `€2` free developer trial credit, no CC required | `$1.5B est. rev` |
| **[TNS (Transaction Network Services)](https://tnsi.com)** | Carrier-grade call authentication, enterprise branded calling, and robocall analytics platform backed by global telecom signaling intelligence. | `$500/mo` | 30-day carrier/enterprise evaluation trial | `$800M est. rev` |
| **[Bandwidth](https://bandwidth.com)** | CPaaS and carrier network provider offering native STIR/SHAKEN attestation, Rich Call Data (RCD) delivery, and toll-free/local number reputation monitoring. | `$0.01/min` | Free developer sandbox with `$100` trial credit | `$700M rev` |
| **[First Orion](https://firstorion.com)** | Enterprise call protection and Branded Communication (INFORM & ENGAGE) provider delivering verified caller logos, call reasons, and real-time scam blocking. | `$250/mo` | 30-day pilot trial for qualified business numbers | `$150M est. rev` |
| **[Telnyx](https://telnyx.com)** | Developer-focused communications platform providing A/B/C STIR/SHAKEN attestation, custom STI certificate hosting, and number reputation management. | `$0.005/min` | `$10` free developer credit, no CC required | `$120M est. rev` |
| **[Hiya](https://www.hiya.com/)** | Voice performance and security platform providing Hiya Connect Branded Call, AI-powered scam/spam detection, and global carrier reputation management. | `$10/mo` | Free basic spam alerts; 14-day enterprise trial | `$100M est. rev` |
| **[Numeracle](https://numeracle.com)** | Entity identity and caller ID reputation management platform specializing in Know Your Customer (KYC) vetting, number registration, and spam label remediation. | `$99/mo` | Free caller ID reputation check; 14-day trial | `$25M est. rev` |
| **[YouMail Protective Services](https://youmail.com)** | Robocall mitigation and brand protection intelligence platform tracking scam campaigns, imposter spoofing, and enterprise phone number reputation. | `$11.99/mo` | Free consumer call blocking; 14-day business trial | `$20M est. rev` |
| **[TransNexus](https://transnexus.com)** | Telecom fraud prevention and STIR/SHAKEN software vendor offering ClearIP and NexOSS for out-of-band SHAKEN, robocall mitigation, and toll-fraud blocking. | `$150/mo` | 30-day free ClearIP evaluation | `$15M est. rev` |



## 🛠️ Open-Source GitHub Projects

- **[libphonenumber (Google)](https://github.com/google/libphonenumber)** [![GitHub stars](https://img.shields.io/github/stars/google/libphonenumber?style=social&color=white)](https://github.com/google/libphonenumber/stargazers)  
  Google's common Java, C++, and JavaScript library for parsing, formatting, and validating international phone numbers, E.164 numbering plans, and carrier metadata.

- **[FreeSWITCH (`mod_stir_shaken`)](https://github.com/signalwire/freeswitch)** [![GitHub stars](https://img.shields.io/github/stars/signalwire/freeswitch?style=social&color=white)](https://github.com/signalwire/freeswitch/stargazers)  
  Scalable open-source telephony platform featuring native STIR/SHAKEN signing and verification support for SIP trunks and enterprise PBXs.

- **[Asterisk (`res_stir_shaken`)](https://github.com/asterisk/asterisk)** [![GitHub stars](https://img.shields.io/github/stars/asterisk/asterisk?style=social&color=white)](https://github.com/asterisk/asterisk/stargazers)  
  Foundational open-source PBX and telephony engine with built-in STIR/SHAKEN configuration, PASSporT token signing, and incoming call verification.

- **[Kamailio (`secsipid` & `stirshaken` modules)](https://github.com/kamailio/kamailio)** [![GitHub stars](https://img.shields.io/github/stars/kamailio/kamailio?style=social&color=white)](https://github.com/kamailio/kamailio/stargazers)  
  Carrier-grade open-source SIP server with built-in STIR/SHAKEN attestation/verification, pike flood protection, and dynamic anti-spoofing routing.

- **[OpenSIPS (`stir_shaken` module)](https://github.com/OpenSIPS/opensips)** [![GitHub stars](https://img.shields.io/github/stars/OpenSIPS/opensips?style=social&color=white)](https://github.com/OpenSIPS/opensips/stargazers)  
  High-performance open-source SIP proxy supporting full STIR/SHAKEN Authentication and Verification services, certificate caching, and fraud detection.

- **[SpamBlocker (aj3423)](https://github.com/aj3423/SpamBlocker)** [![GitHub stars](https://img.shields.io/github/stars/aj3423/SpamBlocker?style=social&color=white)](https://github.com/aj3423/SpamBlocker/stargazers)  
  Privacy-focused open-source Android `CallScreeningService` filter supporting regex rules, STIR/SHAKEN verification checks, and local AI training.

- **[secsipidx (asipto)](https://github.com/asipto/secsipidx)** [![GitHub stars](https://img.shields.io/github/stars/asipto/secsipidx?style=social&color=white)](https://github.com/asipto/secsipidx/stargazers)  
  Complete IETF STIR/SHAKEN (RFC 8224, RFC 8588) CLI tool, REST API server, Go package, and C library (`libsecsipid`) for signing and verifying SIP Identity headers.

- **[libstirshaken (SignalWire)](https://github.com/signalwire/libstirshaken)** [![GitHub stars](https://img.shields.io/github/stars/signalwire/libstirshaken?style=social&color=white)](https://github.com/signalwire/libstirshaken/stargazers)  
  Open-source C library implementing STIR/SHAKEN Authentication Service (STI-AS), Verification Service (STI-VS), and Certificate Authority (STI-CA) workflows.

- **[Corta-Spam](https://github.com/cpinan/Corta-Spam)** [![GitHub stars](https://img.shields.io/github/stars/cpinan/Corta-Spam?style=social&color=white)](https://github.com/cpinan/Corta-Spam/stargazers)  
  Zero-tracking, offline-first Kotlin Multiplatform call blocker that screens incoming calls against local rules and bundled spam lists before the phone rings.

- **[CallShield](https://github.com/SysAdminDoc/CallShield)** [![GitHub stars](https://img.shields.io/github/stars/SysAdminDoc/CallShield?style=social&color=white)](https://github.com/SysAdminDoc/CallShield/stargazers)  
  Open-source Android spam call and text blocker combining STIR/SHAKEN inspection, on-device ML scoring, and a GitHub-hosted community spam database.

- **[STIR_SHAKEN_Certificates](https://github.com/wspr-ncsu/STIR_SHAKEN_Certificates)** [![GitHub stars](https://img.shields.io/github/stars/wspr-ncsu/STIR_SHAKEN_Certificates?style=social&color=white)](https://github.com/wspr-ncsu/STIR_SHAKEN_Certificates/stargazers)  
  Academic research datasets of STI-CA certificate chains, signing authorities, and STIR/SHAKEN ecosystem measurements.

- **[stirshaken-identity-decoder](https://github.com/absginc/stirshaken-identity-decoder)** [![GitHub stars](https://img.shields.io/github/stars/absginc/stirshaken-identity-decoder?style=social&color=white)](https://github.com/absginc/stirshaken-identity-decoder/stargazers)  
  Open-source web utility for decoding SIP `Identity` headers, validating PASSporT JWT signatures, and inspecting `x5u` X.509 certificate chains.

- **[stirshaken-scenarios](https://github.com/agranig/stirshaken-scenarios)** [![GitHub stars](https://img.shields.io/github/stars/agranig/stirshaken-scenarios?style=social&color=white)](https://github.com/agranig/stirshaken-scenarios/stargazers)  
  Open-source SIPp XML test suite designed for automated functional and regression testing of STIR/SHAKEN authentication and verification services.

- **[tcs-apis (Neustar)](https://github.com/neustar/tcs-apis)** [![GitHub stars](https://img.shields.io/github/stars/neustar/tcs-apis?style=social&color=white)](https://github.com/neustar/tcs-apis/stargazers)  
  Open-source OpenAPI Specification (OAS) reference implementation for STIR/SHAKEN Authentication Service (AS) and Verification Service (VS) interfaces.



**Frameworks for building custom systems**: Combine **Kamailio** or **OpenSIPS** with **secsipidx** (or **libstirshaken**) and **Falcon** to build a compliant, carrier-grade STIR/SHAKEN signing, verification, and anti-robocall gateway.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Voice-Call-Integrity-Trust&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Voice-Call-Integrity-Trust&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Voice Call Integrity & Trust**! If you found this curated list helpful, please **star**, **fork**, and **share** this repository with your team and community.

☕ **Buy me a coffee / Sponsor:** [https://github.com/sponsors/ishandutta2007](https://github.com/sponsors/ishandutta2007)
