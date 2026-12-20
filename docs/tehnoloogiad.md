# Tehnoloogiad

[← Tagasi avalehele](../README.md)

Kutselabor on ehitatud peamiselt **avatud lähtekoodiga** tarkvarale. Allolev pilt näitab kihte alt üles: riistvara,
virtualiseerimine, salvestus, portaal ja kasutaja.

```mermaid
flowchart BT
    HW["🔩 Riistvara<br/>Supermicro, HPE, Minisforum"]
    PVE["⚙️ Proxmox VE 9<br/>KVM/QEMU virtuaalmasinad + LXC konteinerid"]
    SDN["🌐 Proxmox SDN<br/>VXLAN privaatvõrgud"]
    CEPH["🟣 Ceph<br/>hajutatud NVMe salvestus"]
    NAS["💾 TrueNAS / ZFS<br/>NFS salvestus"]
    PORTAL["🖥️ TechnoTLN portaal<br/>FastAPI + React + PostgreSQL"]
    EDGE["☁️ Cloudflare<br/>tunnel, TLS, WAF"]
    USER["👩‍🎓 Kasutaja brauseris"]

    HW --> PVE
    PVE --> SDN
    PVE --> CEPH
    PVE --> NAS
    SDN --> PORTAL
    CEPH --> PORTAL
    PORTAL --> EDGE --> USER

    classDef hw fill:#e5e7eb,stroke:#374151,color:#111827
    classDef virt fill:#bbf7d0,stroke:#15803d,color:#1f2937
    classDef store fill:#e9d5ff,stroke:#7e22ce,color:#1f2937
    classDef app fill:#c7d2fe,stroke:#4338ca,color:#1f2937
    classDef edge fill:#fed7aa,stroke:#c2410c,color:#1f2937
    classDef user fill:#fde68a,stroke:#b45309,color:#1f2937
    class HW hw
    class PVE,SDN virt
    class CEPH,NAS store
    class PORTAL app
    class EDGE edge
    class USER user
```

## Virtualiseerimine

| Tehnoloogia | Milleks |
|---|---|
| [Proxmox VE](https://www.proxmox.com/en/proxmox-virtual-environment) | Virtualiseerimisplatvorm kõigis serverites, ühendatud üheks klastriks |
| KVM / QEMU | Täisväärtuslikud virtuaalmasinad (Linux, Windows, ruuterid, tulemüürid) |
| LXC | Kerged Linuxi konteinerid, mis käivituvad sekunditega |
| Proxmox SDN (VXLAN) | Õpilaste privaatvõrgud, mis töötavad üle kogu klastri |
| Proxmox HA ja live migration | Olulised teenused käivituvad rikke korral teises sõlmes; hoolduse ajaks liiguvad masinad töö käigus teise sõlme |

## Salvestus

| Tehnoloogia | Milleks |
|---|---|
| [Ceph](https://ceph.io/) | Hajutatud plokksalvestus NVMe ketastel, kolm koopiat eri korpustes |
| [TrueNAS](https://www.truenas.com/) (ZFS) | Suur võrgusalvestus (NFS) suurtele ketastele, varukoopiatele ja ISO-failidele |
| Proxmox varundus | Regulaarsed masinate ja teenuste varukoopiad |

## TechnoTLN portaal

Portaal on labori enda arendatud veebirakendus. Selle kohta on eraldi peatükk: [TechnoTLN portaal](portaal.md).

| Kiht | Tehnoloogia |
|---|---|
| Backend | Python, [FastAPI](https://fastapi.tiangolo.com/), taustatööline (worker) Proxmoxi tööde jaoks |
| Frontend | [React](https://react.dev/) + TypeScript (Vite), installitav veebirakendus (PWA), eesti, inglise ja vene keel |
| Andmebaas | [PostgreSQL](https://www.postgresql.org/) (ka reaalajas teavitused: `LISTEN/NOTIFY` + Server-Sent Events) |
| Konsool brauseris | noVNC (graafiline ekraan) ja xterm.js (tekstikonsool) |
| Käitamine | Docker Compose, Caddy, üks või kaks portaali VM-i (kõrgkäideldavus) |
| Avaldamine | Cloudflare Tunnel: portaalil ei ole otse internetti avatud porte |
| Sisselogimine | Microsoft Entra ID (OIDC, kooli konto ja MFA); soovi korral külaliskontod parooli ja TOTP-ga |
| Automatiseerimine | REST API, isiklikud API tokenid, käsurea tööriist `klab`, Terraform |
| Testid ja CI | pytest, Ruff, ESLint, Playwright, GitHub Actions |

## Monitooring ja haldus

```mermaid
flowchart LR
    SRC["Serverid, kommutaatorid,<br/>salvestus, portaal"]
    PROM["Prometheus<br/>mõõdikud"]
    LOKI["Loki<br/>logid"]
    ZBX["Zabbix<br/>seadmete seire"]
    AM["Alertmanager"]
    GRAF["📊 Grafana<br/>töölauad"]
    TEAMS["🔔 Teavitused<br/>meeskonnale"]
    STATUS["🟢 Keskkonna olek<br/>portaalis kõigile näha"]

    SRC --> PROM & LOKI & ZBX
    PROM --> AM --> TEAMS
    PROM & LOKI & ZBX --> GRAF
    PROM --> STATUS

    classDef src fill:#e5e7eb,stroke:#374151,color:#111827
    classDef col fill:#fed7aa,stroke:#c2410c,color:#1f2937
    classDef out fill:#bbf7d0,stroke:#15803d,color:#1f2937
    class SRC src
    class PROM,LOKI,ZBX,AM col
    class GRAF,TEAMS,STATUS out
```

| Tehnoloogia | Milleks |
|---|---|
| Prometheus + Alertmanager | Mõõdikud (CPU, mälu, kettad, temperatuur, võrk) ja häired |
| Grafana | Töölauad ja graafikud |
| Loki | Keskne logide kogumine |
| Zabbix, Observium | Võrguseadmete ja serverite seire |
| rConfig | Võrguseadmete konfiguratsiooni varundus |
| Wiki.js | Avalikud kasutusjuhendid ([wiki.technolabor.ee](https://wiki.technolabor.ee)) |

## Arendusviis

- Kogu infrastruktuuri ja portaali dokumentatsioon ning konfiguratsioon on **Git-is** (infrastructure as code põhimõte).
- Iga muudatus läbib **pull request**'i ja automaatsed testid (CI) enne, kui see jõuab kasutajateni.
