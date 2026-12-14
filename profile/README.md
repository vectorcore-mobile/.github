<div align="center">

# VectorCore Mobile

**An open-source mobile core written in Go: EPC, 5GC, IMS, VoWiFi, messaging, location and public warning.**

Built from 3GPP specs for private networks, labs and operators who want to own their core.

[![Repos](https://img.shields.io/badge/repositories-22-blue)](https://github.com/orgs/vectorcore-mobile/repositories)
[![Language](https://img.shields.io/badge/language-Go-00ADD8?logo=go&logoColor=white)](https://github.com/orgs/vectorcore-mobile/repositories?language=go)
[![License](https://img.shields.io/badge/license-Apache--2.0-green)](#license)
![4G](https://img.shields.io/badge/4G-LTE%20%2F%20EPC-informational)
![5G](https://img.shields.io/badge/5G-5GC-informational)
![IMS](https://img.shields.io/badge/IMS-VoLTE%20%2F%20VoWiFi-informational)

</div>

---

## 🗺️ How it fits together

```mermaid
flowchart LR
    UE([UE]) --> RAN[eNB / gNB]
    UE -. Wi-Fi .-> EPDG[ePDG]
    UE -. trusted Wi-Fi .-> TWAG[TWAG]

    RAN --> MME[MME]
    RAN --> SGW[SGW]
    SGW --> UPF[SMF / UPF<br/>PGW-C / PGW-U]
    EPDG --> UPF
    TWAG --> UPF

    MME --- DRA{{DRA}}
    EPDG --- AAA[AAA]
    AAA --- DRA
    DRA --- HSS[(HSS / UDM / UDR<br/>PCRF / PCF / EIR)]

    UPF --> IMS[IMS Core<br/>P/I/S-CSCF · IBCF · BGCF]
    IMS --- TAS[TAS]
    IMS --- SMSC[SMSC / IP-SM-GW]
    IMS --- MCX[MCPTT AS]
    SMSC --- MMSC[MMSC]
    SMSC --- SMPP[SMPP Router]

    MME --- ESMLC[E-SMLC]
    ESMLC --- GMLC[GMLC]
    EAG[CAP Alert Gateway] --> CBC[CBC / CBE] --> MME
```

---

## 📦 Projects

### Packet core: EPC / 5GC
| Repo | What it is | |
|---|---|---|
| [**vectorcore-hss**](https://github.com/vectorcore-mobile/vectorcore-hss) | HSS, HLR, EIR, UDM, UDR, PCRF and PCF for 2G/3G/4G/5G and IMS | ![stars](https://img.shields.io/github/stars/vectorcore-mobile/vectorcore-hss?style=flat-square&label=%E2%98%85) |
| [**vectorcore-mme**](https://github.com/vectorcore-mobile/vectorcore-mme) | LTE Mobility Management Entity | ![stars](https://img.shields.io/github/stars/vectorcore-mobile/vectorcore-mme?style=flat-square&label=%E2%98%85) |
| [**vectorcore-sgw**](https://github.com/vectorcore-mobile/vectorcore-sgw) | LTE Serving Gateway with eBPF dataplane | ![stars](https://img.shields.io/github/stars/vectorcore-mobile/vectorcore-sgw?style=flat-square&label=%E2%98%85) |
| [**vectorcore-UPF**](https://github.com/vectorcore-mobile/vectorcore-UPF) | Converged SMF/UPF (PGW-C / PGW-U for 4G) | ![stars](https://img.shields.io/github/stars/vectorcore-mobile/vectorcore-UPF?style=flat-square&label=%E2%98%85) |
| [**vectorcore-dra**](https://github.com/vectorcore-mobile/vectorcore-dra) | Diameter Routing Agent | ![stars](https://img.shields.io/github/stars/vectorcore-mobile/vectorcore-dra?style=flat-square&label=%E2%98%85) |
| [**EIR-TAC-DB**](https://github.com/vectorcore-mobile/EIR-TAC-DB) | Type Allocation Code database for the HSS's EIR | |

### IMS and voice
| Repo | What it is | |
|---|---|---|
| [**vectorcore-IMS**](https://github.com/vectorcore-mobile/vectorcore-IMS) | IMS core (CSCFs, IBCF, BGCF) for VoLTE / VoNR / VoWiFi | ![stars](https://img.shields.io/github/stars/vectorcore-mobile/vectorcore-IMS?style=flat-square&label=%E2%98%85) |
| [**vectorcore-TAS**](https://github.com/vectorcore-mobile/vectorcore-TAS) | Telephony Application Server | ![stars](https://img.shields.io/github/stars/vectorcore-mobile/vectorcore-TAS?style=flat-square&label=%E2%98%85) |
| [**vectorcore-mcx**](https://github.com/vectorcore-mobile/vectorcore-mcx) | 3GPP Rel-13 MCPTT IMS application server | ![stars](https://img.shields.io/github/stars/vectorcore-mobile/vectorcore-mcx?style=flat-square&label=%E2%98%85) |
| [**vectorcore-xcap-Asterisk**](https://github.com/vectorcore-mobile/vectorcore-xcap-Asterisk) | XCAP for Asterisk | |

### Wi-Fi calling and non-3GPP access
| Repo | What it is | |
|---|---|---|
| [**vectorcore-ePDG**](https://github.com/vectorcore-mobile/vectorcore-ePDG) | Full ePDG for VoWiFi with a BPF GTP-U dataplane | ![stars](https://img.shields.io/github/stars/vectorcore-mobile/vectorcore-ePDG?style=flat-square&label=%E2%98%85) |
| [**vectorcore-aaa**](https://github.com/vectorcore-mobile/vectorcore-aaa) | 3GPP AAA server (Erlang) | ![stars](https://img.shields.io/github/stars/vectorcore-mobile/vectorcore-aaa?style=flat-square&label=%E2%98%85) |
| [**vectorcore-twag**](https://github.com/vectorcore-mobile/vectorcore-twag) | Trusted WLAN Access Gateway | |

### Messaging
| Repo | What it is | |
|---|---|---|
| [**vectorcore-smsc**](https://github.com/vectorcore-mobile/vectorcore-smsc) | Multi-interface SMSC / IP-SM-GW: SIP, SMPP, SIP SIMPLE, SGd/S6c | ![stars](https://img.shields.io/github/stars/vectorcore-mobile/vectorcore-smsc?style=flat-square&label=%E2%98%85) |
| [**vectorcore-mmsc**](https://github.com/vectorcore-mobile/vectorcore-mmsc) | Multimedia Messaging Service Center | ![stars](https://img.shields.io/github/stars/vectorcore-mobile/vectorcore-mmsc?style=flat-square&label=%E2%98%85) |
| [**vectorcore-smpp_router**](https://github.com/vectorcore-mobile/vectorcore-smpp_router) | SMPP router for SMS between networks | |

### Location services
| Repo | What it is | |
|---|---|---|
| [**vectorcore-GMLC**](https://github.com/vectorcore-mobile/vectorcore-GMLC) | Gateway Mobile Location Center | |
| [**vectorcore-eSMLC**](https://github.com/vectorcore-mobile/vectorcore-eSMLC) | Enhanced Serving Mobile Location Centre | |
| [**vectorcore-LCS-web**](https://github.com/vectorcore-mobile/vectorcore-LCS-web) | Web LCS client for the GMLC | |
| [**vectorcore-LCS-win**](https://github.com/vectorcore-mobile/vectorcore-LCS-win) | Windows LCS client for the GMLC | |

### Public warning
| Repo | What it is | |
|---|---|---|
| [**vectorcore-CBC**](https://github.com/vectorcore-mobile/vectorcore-CBC) | Cell Broadcast Centre / Entity | |
| [**vectorcore-eag**](https://github.com/vectorcore-mobile/vectorcore-eag) | CAP Emergency Alert Gateway | |

---

## 🤝 Contributing

Issues and pull requests are welcome on any repo. 3GPP specs are the reference for behaviour, so please cite the TS and clause when reporting a protocol bug.

## License

Most projects are **Apache-2.0**. `vectorcore-aaa` is **AGPL-3.0**. Check each repo's `LICENSE` file.
