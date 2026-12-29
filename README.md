# Kutselabor: kuidas labor on tehniliselt üles ehitatud

Tere tulemast! See repo on **avalik ülevaade** Kutselaborist: millist riistvara kasutame, millised tehnoloogiad
on kasutusel ja kuidas õpilased ning õpetajad laborit **TechnoTLN pilveportaali** kaudu kasutavad.

Dokumentatsioon on mõeldud **õpetajatele, õpilastele ja huvilistele**, kes tahavad aru saada, mida labor võimaldab
ja kuidas see "kapoti all" töötab.

> [!NOTE]
> See on teadlikult **üldine ülevaade**. Siin ei ole IP-aadresse, seadmete nimesid, paroole, tulemüüri reegleid
> ega muud infot, mis aitaks laborit rünnata. Täpne tehniline dokumentatsioon on labori meeskonna sisemistes repodes.

## Labor ühe pildiga

```mermaid
flowchart LR
    U["👩‍🎓 Õpilased ja õpetajad<br/>brauser, SSH, VS Code"]
    CF["☁️ Cloudflare<br/>tunnel, TLS, WAF"]
    ID["🔐 Microsoft Entra ID<br/>kooli konto + MFA"]
    P["🖥️ TechnoTLN portaal<br/>technolabor.ee"]
    PVE["⚙️ Proxmox VE klaster<br/>26+ füüsilist serverit"]
    ST[("💾 Salvestus<br/>Ceph NVMe + TrueNAS")]
    VM["🧪 Õpilaste masinad<br/>VM-id, konteinerid, võrgud"]

    U -->|HTTPS| CF --> P
    U -.->|sisselogimine| ID -.-> P
    P -->|Proxmox API| PVE
    PVE --> VM
    PVE <--> ST

    classDef user fill:#fde68a,stroke:#b45309,color:#1f2937
    classDef edge fill:#fed7aa,stroke:#c2410c,color:#1f2937
    classDef id fill:#bfdbfe,stroke:#1d4ed8,color:#1f2937
    classDef portal fill:#c7d2fe,stroke:#4338ca,color:#1f2937
    classDef infra fill:#bbf7d0,stroke:#15803d,color:#1f2937
    classDef store fill:#e9d5ff,stroke:#7e22ce,color:#1f2937
    classDef vm fill:#fbcfe8,stroke:#be185d,color:#1f2937
    class U user
    class CF edge
    class ID id
    class P portal
    class PVE infra
    class ST store
    class VM vm
```

## Labor numbrites

| | |
|---|---|
| 🖥️ Füüsilisi servereid virtualiseerimiseks | **26+** (Proxmox VE klaster) |
| 🧠 Protsessorituumi | **~560** füüsilist tuuma, **~1100** lõime (threads) |
| 🧮 Mälu (RAM) | **~4,3 TB** |
| ⚡ Kiire NVMe salvestus (Ceph) | **72** NVMe ketast, **~21 TB** kasutatavat mahtu (3 koopiat) |
| 💾 Lisasalvestus (NAS) | **~17 TiB** (SSD + HDD) |
| 🌐 Võrk | 10/25 Gbit/s serverite vahel, 40G tuumikus |
| 📦 Valmis mallid | **18** operatsioonisüsteemi ja võrguseadet (Linux, Windows, ruuterid, tulemüürid) |

## Sisukord

Kogu info on sellel ühel lehel:

| Peatükk | Millest räägib |
|---|---|
| [Riistvara](#riistvara) | Serverid, salvestus, võrguseadmed ja mida see õppetöö jaoks tähendab |
| [Tehnoloogiad](#tehnoloogiad) | Tarkvara virn (stack): Proxmox, Ceph, TrueNAS, portaal, monitooring |
| [Võrk](#võrk) | Kuidas võrk on loogiliselt jaotatud ja kuidas õpilaste võrgud on eraldatud |
| [TechnoTLN portaal](#technotln-portaal) | Mida portaal õpilasele, õpetajale ja administraatorile võimaldab |
| [Mallid](#mallid) | Millised operatsioonisüsteemid ja seadmed on ühe klikiga saadaval |
| [Turvalisus ja privaatsus](#turvalisus-ja-privaatsus) | Põhimõtted, kuidas labor kaitseb kasutajaid ja ennast |
| [KKK](#korduma-kippuvad-küsimused) | Korduma kippuvad küsimused õpetajatelt ja huvilistelt |
| [Kasulikud lingid](#kasulikud-lingid) | Portaal ja kasutusjuhendid |

## Kellele see labor on?

```mermaid
mindmap
  root((Kutselabor))
    Õpilased
      Oma virtuaalmasinad
      Privaatvõrgud
      Laborid ja automaatkontrollid
      Iseõppe rada
    Õpetajad
      Rühmad ja laborid
      Eksamirežiim
      Juhendamine ja konsooli vaatamine
      Tulemuste koondtabel
    Huvilised ja külalised
      Kutsega külaliskonto
      Töötoad ja CTF võistlused
    Administraatorid
      Klastri monitooring
      Kasutajad ja kvoodid
      Auditilogi
```

---

## Riistvara

Labor koosneb neljast serveriperest, eraldi salvestusserverist ja kiirest võrgust. Kõik virtualiseerimisserverid
on ühes **Proxmox VE klastris**, nii et õpilase masin võib käivituda ükskõik millises sõlmes (node) ja vajadusel
liikuda teise.

```mermaid
flowchart TB
    subgraph NET["🌐 Võrk"]
        FW["Juniper tulemüür / ruuter"]
        CORE["HPE 10/25/40G tuumkommutaatorid<br/>kahest seadmest koosnev stack"]
        OOB["Eraldi haldusvõrgu kommutaator<br/>(serverite kaughaldus)"]
    end

    subgraph CL["⚙️ Proxmox VE klaster"]
        CEPH["🟣 6× Ceph sõlm<br/>Supermicro BigTwin<br/>arvutus + NVMe salvestus"]
        CMP["🟢 4× Compute sõlm<br/>Supermicro BigTwin"]
        FCMP["🟡 8× Fast compute<br/>Minisforum MS-01<br/>kõrge taktsagedus"]
        BLD["🔵 8+ Blade serverit<br/>HPE BL460c Gen9<br/>palju mälu"]
    end

    NAS["💾 TrueNAS salvestusserver<br/>HPE ProLiant DL380"]

    FW === CORE
    CORE === CEPH & CMP & FCMP & BLD & NAS
    CORE --- OOB

    classDef net fill:#fed7aa,stroke:#c2410c,color:#1f2937
    classDef ceph fill:#e9d5ff,stroke:#7e22ce,color:#1f2937
    classDef cmp fill:#bbf7d0,stroke:#15803d,color:#1f2937
    classDef fcmp fill:#fef08a,stroke:#a16207,color:#1f2937
    classDef bld fill:#bfdbfe,stroke:#1d4ed8,color:#1f2937
    classDef nas fill:#fbcfe8,stroke:#be185d,color:#1f2937
    class FW,CORE,OOB net
    class CEPH ceph
    class CMP cmp
    class FCMP fcmp
    class BLD bld
    class NAS nas
```

### Serverid

| Grupp | Mudel | Kogus | CPU (sõlme kohta) | RAM (sõlme kohta) | Roll |
|---|---|---|---|---|---|
| 🟣 **Ceph** | Supermicro BigTwin (2 sõlme 2U korpuses) | 6 | 2× Intel Xeon Silver 4314, 32 tuuma / 64 lõime | 128 GB DDR4 | Arvutus **ja** jagatud NVMe salvestus (12 NVMe ketast sõlmes) |
| 🟢 **Compute** | Supermicro BigTwin (4 sõlme 2U korpuses) | 4 | 2× Intel Xeon Silver 4310, 24 tuuma / 48 lõime | 128 GB DDR4 | Üldine arvutusvõimsus |
| 🟡 **Fast compute** | Minisforum MS-01 | 8 | Intel Core i9-13900H, 6 P-tuuma / 12 lõime | 96 GB DDR5 | Kõrge taktsagedusega CPU, töölauad ja kiiret ühte lõime vajavad ülesanded |
| 🔵 **Blade** | HPE BL460c Gen9 | 8+ | 2× Intel Xeon E5-2697 v3, 28 tuuma / 56 lõime | 256–512 GB DDR4 | Lisavõimsus koormuse tippudeks (overflow); mälumahukad ülesanded |

> [!TIP]
> Portaal paigutab uued masinad automaatselt kõige sobivamasse sõlme. Blade-serverid on **reserv**: neid kasutatakse siis,
> kui muud sõlmed on hõivatud, ja muul ajal võivad nad energia säästmiseks olla ootel (standby).

#### Kuidas arvutusvõimsus jaguneb

```mermaid
pie showData
    title Füüsilised CPU tuumad serverigruppide kaupa
    "Blade (HPE BL460c)" : 224
    "Ceph (BigTwin)" : 192
    "Compute (BigTwin)" : 96
    "Fast compute (MS-01)" : 48
```

```mermaid
pie showData
    title Mälu (GB) serverigruppide kaupa
    "Blade (HPE BL460c)" : 2304
    "Ceph (BigTwin)" : 768
    "Fast compute (MS-01)" : 768
    "Compute (BigTwin)" : 512
```

### Salvestus

Laboril on kaks salvestuskihti.

```mermaid
flowchart LR
    VM["🧪 Õpilase masin"]
    subgraph FAST["⚡ Ceph (klastri sees)"]
        direction TB
        C1["72× Samsung PM9A3<br/>U.2 NVMe SSD"]
        C2["Iga andmeplokk 3 koopias,<br/>koopiad eri korpustes"]
    end
    subgraph NASG["💾 TrueNAS (eraldi server)"]
        direction TB
        N1["SSD pool: kiired kettad"]
        N2["HDD pool + SSD log:<br/>suured kettad, varukoopiad, ISO-d"]
    end
    VM -->|"vaikimisi ketas"| FAST
    VM -.->|"suured kettad"| NASG
    FAST -.->|"varukoopiad"| NASG

    classDef vm fill:#fbcfe8,stroke:#be185d,color:#1f2937
    class VM vm
    style FAST fill:#ede9fe,stroke:#7e22ce
    style NASG fill:#ecfeff,stroke:#0e7490
```

| | Ceph | TrueNAS |
|---|---|---|
| Tüüp | Hajutatud plokksalvestus (RBD) klastri sees | Võrgusalvestus (NFS) eraldi serveris |
| Kettad | 72× 960 GB NVMe | 18× 2 TB SAS HDD + 6× 1,6 TB SAS SSD |
| Toorruum | ~63 TiB | |
| Kasutatav maht | **~21 TB** (3 koopiat) | **~17 TiB** (ZFS peegeldused) |
| Tugevus | Väga kiire, ühe serveri või terve korpuse rike ei too kaasa andmekadu | Suur maht, odavam ruum, varukoopiad |

Ceph hoiab igast andmeplokist kolme koopiat ja paigutab need **eri füüsilistesse korpustesse**. Kui üks server või isegi
terve kahe-sõlmeline korpus rikki läheb, töötavad õpilaste masinad edasi.

### Võrguriistvara

| Seade | Mis see on |
|---|---|
| Juniper SRX tulemüür | Ruuter ja tulemüür: eraldab võrgud, teeb NAT-i ja hoiab õpilaste masinaid kooli võrgust lahus |
| 2× HPE FlexFabric 5710 | Tuumkommutaatorid ühe loogilise seadmena (IRF stack): 10G SFP+ ja 40G QSFP+ pordid |
| Haldusvõrgu kommutaator | Eraldi 1G võrk serverite kaughaldusele (BMC, Intel AMT, iLO) |

Serverid on ühendatud **10G või 25G** linkidega, enamik kahe lingiga korraga (LACP), et ühe kaabli või pordi rike ei katkestaks
ühendust. Ceph sõlmedel on lisaks omavaheline otseühendus salvestusliikluse jaoks.

### Kaughaldus (out-of-band)

Igal serveril on eraldi halduskontroller (Supermicro BMC, HPE iLO või Intel AMT). Selle kaudu saab serverit sisse ja välja
lülitada, näha selle ekraani ning paigaldada operatsioonisüsteemi ka siis, kui server ise ei tööta. Haldusvõrk on
täiesti eraldi ja sellele ei pääse ligi õpilaste võrkudest ega internetist.

### Mida see õppetöö jaoks tähendab?

- 🧑‍🤝‍🧑 **Terve klass korraga:** iga õpilane saab mitu oma virtuaalmasinat ja need töötavad üheaegselt.
- 🪟 **Ka rasked süsteemid:** Windows Server, Windows 11, ja graafilised Linuxi töölauad.
- 🌐 **Päris võrgulaborid:** virtuaalsed ruuterid ja tulemüürid (VyOS, OPNsense, MikroTik, OpenWrt) oma privaatvõrkudes.
- 🛡️ **Töökindlus:** üksiku serveri rike ei peata tundi; masinad saab teise sõlme taaskäivitada.

<p align="right"><a href="#sisukord">↑ Sisukorda</a></p>

---

## Tehnoloogiad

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

### Virtualiseerimine

| Tehnoloogia | Milleks |
|---|---|
| [Proxmox VE](https://www.proxmox.com/en/proxmox-virtual-environment) | Virtualiseerimisplatvorm kõigis serverites, ühendatud üheks klastriks |
| KVM / QEMU | Täisväärtuslikud virtuaalmasinad (Linux, Windows, ruuterid, tulemüürid) |
| LXC | Kerged Linuxi konteinerid, mis käivituvad sekunditega |
| Proxmox SDN (VXLAN) | Õpilaste privaatvõrgud, mis töötavad üle kogu klastri |
| Proxmox HA ja live migration | Olulised teenused käivituvad rikke korral teises sõlmes; hoolduse ajaks liiguvad masinad töö käigus teise sõlme |

### Salvestustarkvara

| Tehnoloogia | Milleks |
|---|---|
| [Ceph](https://ceph.io/) | Hajutatud plokksalvestus NVMe ketastel, kolm koopiat eri korpustes |
| [TrueNAS](https://www.truenas.com/) (ZFS) | Suur võrgusalvestus (NFS) suurtele ketastele, varukoopiatele ja ISO-failidele |
| Proxmox varundus | Regulaarsed masinate ja teenuste varukoopiad |

### Portaali tehnoloogiad

Portaal on labori enda arendatud veebirakendus. Selle kohta on eraldi peatükk allpool: [TechnoTLN portaal](#technotln-portaal).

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

### Monitooring ja haldus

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

### Arendusviis

- Kogu infrastruktuuri ja portaali dokumentatsioon ning konfiguratsioon on **Git-is** (infrastructure as code põhimõte).
- Iga muudatus läbib **pull request**'i ja automaatsed testid (CI) enne, kui see jõuab kasutajateni.

<p align="right"><a href="#sisukord">↑ Sisukorda</a></p>

---

## Võrk

Labori võrk on jaotatud **eraldi tsoonideks**. Põhimõte on lihtne: **kõik, mida pole otseselt lubatud, on keelatud**.
Õpilaste masinaid käsitletakse alati kui ebausaldusväärseid, nii et need ei pääse ligi labori enda infrastruktuurile.

> [!NOTE]
> Siin on kirjeldatud ainult loogiline ülesehitus. Aadressid, VLAN-id ja tulemüüri reeglid on sisemises dokumentatsioonis.

### Tsoonid

```mermaid
flowchart TB
    INET(("🌍 Internet"))
    FW{{"🧱 Tulemüür<br/>kõik, mis pole lubatud, on keelatud"}}

    subgraph Z1["🟠 Avaldamine"]
        CF["Cloudflare Tunnel"]
    end
    subgraph Z2["🔵 Teenused"]
        P["Portaal"]
        W["Wiki ja muud teenused"]
    end
    subgraph Z3["🟢 Virtualiseerimine"]
        PVE["Proxmox klaster"]
    end
    subgraph Z4["⚫ Haldus"]
        MGMT["Serverite kaughaldus,<br/>seire"]
    end
    subgraph Z5["🔴 Õpilased (ebausaldusväärne)"]
        S["Õpilaste masinad"]
    end

    INET <--> FW
    FW <--> CF
    CF -->|"ainult HTTPS"| P
    P -->|"ainult Proxmox API"| PVE
    P -->|"SSH ja eelvaade"| S
    S -->|"ainult internet"| FW
    S -. "❌ keelatud" .-x P
    S -. "❌ keelatud" .-x PVE
    S -. "❌ keelatud" .-x MGMT

    style Z1 fill:#ffedd5,stroke:#c2410c
    style Z2 fill:#dbeafe,stroke:#1d4ed8
    style Z3 fill:#dcfce7,stroke:#15803d
    style Z4 fill:#e5e7eb,stroke:#374151
    style Z5 fill:#fee2e2,stroke:#b91c1c
    classDef fw fill:#fde68a,stroke:#b45309,color:#1f2937
    class FW fw
```

| Tsoon | Mis seal on | Kuhu tohib |
|---|---|---|
| 🟠 Avaldamine | Cloudflare'i tunneli ühendus | Ainult portaali HTTPS-ile ja Cloudflare'ile |
| 🔵 Teenused | Portaal, wiki, väikesed abiteenused | Igal teenusel oma väike võrk; ainult vajalikud ühendused |
| 🟢 Virtualiseerimine | Proxmoxi sõlmede haldus | Ainult administraatorid ja portaal (API kaudu) |
| ⚫ Haldus | Serverite kaughaldus ja seire | Ainult administraatorid, eraldi füüsiline kommutaator |
| 🔴 Õpilased | Õpilaste masinate internetiühendus | Ainult internet; mitte ükski sisemine tsoon |

### Õpilase masina võrgud

Igal õpilase masinal on kaks liiki võrgukaarte:

1. **Internetiühendus (`net0`).** Kõigil masinatel on ühine välja-ühendus läbi tulemüüri. Portaal annab aadressi ise
   ja seob selle masinaga, nii et masin ei saa teise masina aadressi "laenata".
2. **Privaatvõrgud (`net1`–`net4`).** Õpilane loob portaalis endale võrgu (näiteks "minu labor") ja ühendab sinna oma
   masinad. See on nagu eraldi kommutaator, millel pole internetti, DHCP-d ega ruuterit. Kui õpilane tahab, teeb ta
   ühest masinast ise ruuteri või tulemüüri.

```mermaid
flowchart LR
    INET(("🌍 Internet"))
    FW{{"🧱 Tulemüür"}}
    UP["Internetiühendus<br/>(net0)"]

    subgraph LAB["🔒 Õpilase privaatvõrk: 'minu labor'"]
        R["🛜 VyOS ruuter<br/>net0 + net1"]
        A["🐧 Ubuntu server<br/>net1"]
        B["🪟 Windows 11<br/>net1"]
    end

    INET <--> FW <--> UP
    UP --- R
    R ---|net1| A
    R ---|net1| B

    classDef fw fill:#fde68a,stroke:#b45309,color:#1f2937
    classDef r fill:#fed7aa,stroke:#c2410c,color:#1f2937
    classDef m fill:#bfdbfe,stroke:#1d4ed8,color:#1f2937
    class FW fw
    class R r
    class A,B m
    style LAB fill:#f0fdf4,stroke:#15803d
```

#### Miks VXLAN?

Õpilase kaks masinat võivad töötada eri füüsilistes serverites. Selleks, et nad oleksid ikkagi "samas kommutaatoris",
pakib Proxmox privaatvõrgu liikluse **VXLAN** tunnelisse ja saadab selle üle serveritevahelise võrgu.
VXLAN-i ID on 24-bitine, nii et privaatvõrke võib olla **tuhandeid** ja füüsilistes kommutaatorites ei pea selle jaoks midagi muutma.

```mermaid
flowchart LR
    subgraph N1["Server 1"]
        A["Masin A"]
    end
    subgraph N2["Server 2"]
        B["Masin B"]
    end
    A -- "net1" --> T1(["VXLAN"])
    T1 == "tunnel üle serveritevahelise võrgu" ==> T2(["VXLAN"])
    T2 -- "net1" --> B

    classDef m fill:#bfdbfe,stroke:#1d4ed8,color:#1f2937
    classDef t fill:#e9d5ff,stroke:#7e22ce,color:#1f2937
    class A,B m
    class T1,T2 t
```

### Kuidas õpilane oma masinale ligi pääseb?

| Viis | Kuidas töötab |
|---|---|
| 🖥️ Konsool brauseris | Graafiline (noVNC) või tekstikonsool (xterm.js) otse portaalis; masinal ei pea olema avatud porte |
| 🔑 SSH lüüs | Üks ühine SSH-aadress; portaal suunab ühenduse õige masinani õpilase SSH võtme järgi |
| 💻 VS Code | Nupp "Ava VS Code'is" ja valmis SSH config |
| 🌐 Veebi eelvaade | Masinas töötav veebiteenus on nähtav eraldi alamdomeenis (`*.technolabor.eu`) |
| 🌍 Avalik IPv6 (valikuline) | Õpetaja kinnitusel saab masin avaliku IPv6 aadressi ainult lubatud portidele, ajaliselt piiratud |

Kõik need töötavad **ilma VPN-ita** ja ilma, et õpilase masin oleks otse internetist kättesaadav.

### Õpilaste omavaheline eraldatus

- Tulemüür lubab õpilaste tsoonist väljuda ainult internetti.
- Portaal haldab iga masina tulemüüri: masin saab kasutada ainult talle antud aadressi.
- Õpetaja saab vajadusel masina internetiühenduse sulgeda (näiteks eksami ajaks).
- Ühe masina ühenduste arv on piiratud, nii et üks masin ei saa kogu võrku umbe ajada.

<p align="right"><a href="#sisukord">↑ Sisukorda</a></p>

---

## TechnoTLN portaal

**TechnoTLN portaal** ([technolabor.ee](https://technolabor.ee)) on labori enda arendatud veebikeskkond, kus õpilased ja
õpetajad loovad virtuaalmasinaid, konteinereid ja privaatvõrke kooli Proxmox klastrisse. Kõik käib brauseris:
mingit tarkvara ei pea oma arvutisse paigaldama. Portaal töötab ka telefonis ja on kasutatav **eesti, inglise ja vene** keeles.

Kasutusjuhendid on wikis: [wiki.technolabor.ee](https://wiki.technolabor.ee).

### Rollid

```mermaid
flowchart LR
    subgraph R1["👩‍🎓 Õpilane / külaline"]
        a1["Oma masinad ja võrgud"]
        a2["Laborid ja kontrollid"]
        a3["Snapshotid, mallid"]
    end
    subgraph R2["🧑‍🏫 Õpetaja"]
        b1["Rühmad ja laborid"]
        b2["Eksamirežiim"]
        b3["Juhendamine ja taotlused"]
    end
    subgraph R3["🛠️ Administraator"]
        c1["Kasutajad, kvoodid, külalised"]
        c2["Mallid, keskkonna olek"]
        c3["Auditilogi"]
    end
    R1 -->|"abi, taotlused"| R2
    R2 -->|"kvoodid, mallid"| R3

    style R1 fill:#fef3c7,stroke:#b45309
    style R2 fill:#dbeafe,stroke:#1d4ed8
    style R3 fill:#ede9fe,stroke:#7e22ce
```

Rollid ja õpperühmad tulevad otse **kooli Microsoft Entra ID** kontolt: õpilane logib sisse oma kooli kontoga ja näeb kohe
oma rühma laboreid. Väljastpoolt kooli tulijatele (töötoad, külalisõpetajad) saab administraator luua **kutsega
külaliskonto**, millel on parool, kaheastmeline kinnitus (TOTP) ja kehtivusaeg.

### Mida õpilane saab teha?

| | Võimalus |
|---|---|
| 🧪 | Luua virtuaalmasina või LXC konteineri valmis mallist mõne klikiga ([mallid](#mallid)) |
| 🌐 | Luua privaatvõrke ja ühendada masinaid nendega; näha **võrguskeemi** |
| 🖥️ | Kasutada konsooli brauseris, SSH lüüsi, "Ava VS Code'is" ja veebi eelvaadet |
| 📸 | Teha **snapshote**, pöörduda tagasi algseisu ("kuldne pilt"), mida õpetaja on märkinud |
| 🔧 | Muuta masina suurust, kloonida, paigaldada uuesti, teha masinast oma mall |
| 📁 | Saata väikeseid faile masinasse ja alla laadida, kasutada oma ISO-faile |
| 📊 | Näha masina kasutusgraafikuid (CPU, mälu, võrk, ketas) ja süsteemilogi |
| ⏰ | Seada masinale ajakava (automaatne käivitus ja seiskamine) |
| ✅ | Lahendada laboreid ja vajutada **"Kontrolli minu tööd"** (automaatkontrollid) |
| ✋ | Tõsta "kätt": abijärjekord õpetajale või abiõpetajale |
| 🏆 | Iseõppe rada, oskuste märgid ja läbimise tunnistus; CTF võistlused edetabeliga |
| 🔑 | Isiklikud API tokenid, käsurea tööriist `klab` ja Terraform |

### Mida õpetaja saab teha?

| | Võimalus |
|---|---|
| 👥 | Hallata oma rühmi; käivitada, seisata või taaskäivitada rühma kõik masinad korraga |
| 📚 | Koostada **labor** (masinad + võrgud + juhend) ja käivitada see tervele rühmale ühe nupuga |
| ✅ | Lisada laboritele **automaatkontrolle** ja vaadata tulemuste koondtabelit (CSV eksport) |
| 📝 | **Eksamirežiim**: ajapiirang, internet kinni, ainult labori masinad; lõpus automaatne snapshot |
| 👀 | Vaadata õpilase konsooli (vaikimisi ainult vaatamiseks), vaadata portaali õpilasena, võtta sessioon üle |
| 📨 | Kinnitada taotlusi (masina eluea pikendus, "alati sees" masin, avalik IPv6) ja seada rühma kvoote |
| 💿 | Jagada ISO-faile ja malle oma rühmale |
| 💬 | Rühma vestlus, tagasiside ja teated |

### Kuidas masin sünnib?

```mermaid
sequenceDiagram
    autonumber
    actor S as 👩‍🎓 Õpilane
    participant P as 🖥️ Portaal
    participant W as ⚙️ Taustatööline
    participant X as 🟢 Proxmox klaster

    S->>P: "Uus masin": mall, suurus, võrgud
    P->>P: Kontrollib õigusi ja kvooti
    P->>W: Lisab töö järjekorda
    P-->>S: Masin "loomisel"
    W->>X: Kloonib malli, valib sobiva sõlme
    W->>X: Seab võrgu, tulemüüri ja kasutaja
    X-->>W: Masin valmis ja käivitatud
    W-->>P: Olek uuendatud
    P-->>S: 🔔 Teavitus: masin on valmis
    S->>P: Avab konsooli või SSH
```

### Masina elutsükkel

Igal masinal on **kehtivusaeg**. Nii ei jää klastrisse unustatud masinaid, mis raiskaksid ressursse.

```mermaid
stateDiagram-v2
    direction LR
    state "Loomisel" as loomisel
    state "Töötab" as tootab
    state "Seisatud" as seisatud
    state "Aegumas" as aegumas
    state "Kustutatud" as kustutatud
    [*] --> loomisel
    loomisel --> tootab
    tootab --> seisatud: seiska / ajakava / jõude
    seisatud --> tootab: käivita
    tootab --> aegumas: kehtivusaeg lõpeb
    aegumas --> tootab: pikendus kinnitatud
    aegumas --> kustutatud: aeg täis
    seisatud --> kustutatud: õpilane kustutab
    kustutatud --> [*]

    classDef ok fill:#bbf7d0,stroke:#15803d,color:#1f2937
    classDef warn fill:#fef08a,stroke:#a16207,color:#1f2937
    classDef bad fill:#fecaca,stroke:#b91c1c,color:#1f2937
    classDef new fill:#bfdbfe,stroke:#1d4ed8,color:#1f2937
    classDef off fill:#e5e7eb,stroke:#374151,color:#1f2937
    class tootab ok
    class aegumas warn
    class kustutatud bad
    class loomisel new
    class seisatud off
```

- Enne aegumist tuleb teavitus (ka brauseri teavitusena) ja nupp **"Taotle pikendust"**.
- Õpetaja saab pikendusi kinnitada ükshaaval, mitu korraga või automaatselt.
- Pikalt jõude seisva masina saab portaal automaatselt seisata (kui see on sisse lülitatud).

### Portaali arhitektuur

```mermaid
flowchart LR
    B["🌐 Brauser"]
    CF["☁️ Cloudflare"]
    subgraph PV["Portaali VM-id (1–2 tk)"]
        CAD["Caddy"]
        API["FastAPI backend"]
        CON["Konsooliteenus"]
        WRK["Taustatööline"]
    end
    DB[("🐘 PostgreSQL")]
    ENTRA["🔐 Entra ID"]
    PVE["🟢 Proxmox API"]

    B --> CF --> CAD
    CAD --> API & CON
    API <--> DB
    WRK <--> DB
    API -.-> ENTRA
    WRK --> PVE
    CON --> PVE

    classDef ext fill:#fed7aa,stroke:#c2410c,color:#1f2937
    classDef app fill:#c7d2fe,stroke:#4338ca,color:#1f2937
    classDef db fill:#e9d5ff,stroke:#7e22ce,color:#1f2937
    classDef pve fill:#bbf7d0,stroke:#15803d,color:#1f2937
    class B,CF,ENTRA ext
    class CAD,API,CON,WRK app
    class DB db
    class PVE pve
```

- **Backend** (FastAPI) teenindab kasutajaliidest ja REST API-t.
- **Taustatööline** teeb kõik aeganõudvad Proxmoxi tööd (kloonimine, käivitus, kustutamine), jälgib aegumisi ja
  sünkroniseerib Entra rühmi. Kahe VM-i puhul valitakse juht PostgreSQL-i luku abil, nii et tööd ei tehta topelt.
- **Konsooliteenus** vahendab brauseri konsooli ühendusi Proxmoxi.
- Portaal kasutab Proxmoxi poole **piiratud õigustega** API kasutajat, mis näeb ainult portaali enda masinaid.
- Igal õhtul tehakse krüpteeritud varukoopia; olekut näeb kasutaja lehel **Keskkonna olek**.

### Pildid

Portaali ekraanipilte ja samm-sammulisi juhendeid leiad wikist: [wiki.technolabor.ee](https://wiki.technolabor.ee).

<p align="right"><a href="#sisukord">↑ Sisukorda</a></p>

---

## Mallid

Mall (template) on valmis seadistatud operatsioonisüsteem, millest portaal teeb õpilasele uue masina mõne sekundi
või minutiga. Linuxi mallides seab portaal **cloud-init**'iga kohe valmis kasutaja, algparooli ja õpilase SSH võtmed.

```mermaid
mindmap
  root((Mallid))
    🐧 Linuxi serverid
      Ubuntu 24.04
      Ubuntu 26.04
      Debian 13
      Rocky Linux 10
      Debian 13 LXC konteiner
    🖥️ Töölauad
      Ubuntu 26.04 XFCE
      Ubuntu 26.04 GNOME
    🛡️ Turvalisus
      Kali Linux töölaud
      Kali Linux tekst
    🛜 Võrguseadmed
      VyOS
      OPNsense
      MikroTik CHR
      OpenWrt
      FRR ruuter
    🪟 Windows
      Windows Server 2025
      Windows Server 2025 Core
      Windows 11 Enterprise
    💿 Muu
      Tühi VM oma ISO-ga
```

### Kõik mallid

| Mall | Tüüp | Max vCPU | Max RAM | Max ketas | Sobib näiteks |
|---|---|---|---|---|---|
| Ubuntu 24.04 server | VM | 4 | 8 GB | 60 GB | Linuxi administreerimine, veebiserverid |
| Ubuntu 26.04 server | VM | 4 | 8 GB | 60 GB | Uusim Ubuntu LTS |
| Debian 13 VM | VM | 4 | 8 GB | 60 GB | Serverid, teenused |
| Rocky Linux 10 | VM | 4 | 8 GB | 60 GB | RHEL-pere Linux |
| Debian 13 konteiner (LXC) | LXC | 2 | 4 GB | 30 GB | Kiire ja kerge keskkond, käivitub sekunditega |
| Ubuntu 26.04 töölaud (XFCE) | VM | 4 | 8 GB | 60 GB | Kerge graafiline töölaud |
| Ubuntu 26.04 töölaud (GNOME) | VM | 4 | 8 GB | 60 GB | Täisväärtuslik töölaud |
| Kali Linux (töölaud) | VM | 4 | 8 GB | 80 GB | Küberturbe õpe |
| Kali Linux (tekst) | VM | 4 | 8 GB | 60 GB | Küberturbe õpe ilma graafikata |
| VyOS ruuter | VM | 2 | 2 GB | 10 GB | Marsruutimine, VPN, tulemüür |
| OPNsense tulemüür | VM | 2 | 4 GB | 20 GB | Tulemüüri ja võrguturbe õpe |
| MikroTik CHR (RouterOS 7) | VM | 2 | 1 GB | 4 GB | MikroTik / MTCNA tüüpi harjutused |
| OpenWrt ruuter | VM | 2 | 1 GB | 4 GB | Koduruuteri tüüpi võrgud |
| FRR ruuter (Debian 13) | VM | 2 | 2 GB | 20 GB | OSPF, BGP ja muud dünaamilised protokollid |
| Tühi VM (oma ISO) | VM | 4 | 8 GB | 60 GB | Oma operatsioonisüsteemi paigaldamine |
| Windows Server 2025 | VM | 4 | 8 GB | 100 GB | Active Directory, DNS, DHCP, GPO |
| Windows Server 2025 Core | VM | 4 | 8 GB | 80 GB | Windows Server ilma graafikata, PowerShell |
| Windows 11 Enterprise | VM | 4 | 8 GB | 100 GB | Tööjaamad, domeeniga liitmine |

> [!NOTE]
> Piirangud on ühe masina kohta. Kui palju masinaid õpilane korraga omada võib, määrab tema rühma **kvoot**.
> Mallide nimekiri ja piirangud võivad aja jooksul muutuda; kehtiv nimekiri on alati portaalis.

### Oma mallid

- **Õpetaja** saab teha oma masinast **rühma malli**: näiteks eelseadistatud labori lähtemasina, mille iga õpilane saab endale.
- **Õpilane** saab teha oma masinast **isikliku malli**.
- Õpetaja saab jagada rühmaga **ISO-faile** ning ISO-t saab laadida ka otse URL-ist.

<p align="right"><a href="#sisukord">↑ Sisukorda</a></p>

---

## Turvalisus ja privaatsus

Labor on ehitatud nii, et õpilased saaksid **vabalt katsetada**, sh küberturbe harjutusi teha, ilma et see ohustaks
kooli võrku, teisi õpilasi või laborit ennast. Siin on kirjas põhimõtted; tehnilised üksikasjad on teadlikult välja jäetud.

```mermaid
flowchart TB
    subgraph L1["1️⃣ Identiteet"]
        I1["Kooli Entra ID konto"]
        I2["MFA / TOTP"]
        I3["Rollid ja rühmad"]
    end
    subgraph L2["2️⃣ Avaldamine"]
        E1["Cloudflare tunnel ja WAF"]
        E2["Avatud sissetulevaid porte pole"]
    end
    subgraph L3["3️⃣ Võrk"]
        N1["Tsoonid ja vaikimisi keeld"]
        N2["Õpilased eraldi tsoonis"]
        N3["Masina tulemüür ja IP/MAC filter"]
    end
    subgraph L4["4️⃣ Klaster"]
        K1["Portaali piiratud API õigused"]
        K2["Ressursipiirangud"]
        K3["Turvauuendused"]
    end
    subgraph L5["5️⃣ Jälgimine"]
        M1["Auditilogi"]
        M2["Monitooring ja häired"]
        M3["Krüpteeritud varukoopiad"]
    end
    L1 --> L2 --> L3 --> L4 --> L5

    style L1 fill:#dbeafe,stroke:#1d4ed8
    style L2 fill:#ffedd5,stroke:#c2410c
    style L3 fill:#fee2e2,stroke:#b91c1c
    style L4 fill:#dcfce7,stroke:#15803d
    style L5 fill:#ede9fe,stroke:#7e22ce
```

### Põhimõtted

- **Õpilaste masinad on ebausaldusväärsed.** Neil on ligipääs ainult internetti; labori sisevõrgud on nende eest suletud.
- **Vähimad õigused.** Portaal suhtleb klastriga piiratud õigustega kasutajana, mis näeb ainult portaali loodud masinaid.
- **Ükski sisemine teenus pole otse internetis.** Portaal ja wiki on avaldatud Cloudflare'i tunneli kaudu.
- **Paroolid ja võtmed ei ole koodis ega dokumentatsioonis.** Need on eraldi paroolihalduris.
- **Kõik muudatused on jälgitavad.** Infrastruktuuri muudatused käivad läbi Git-i ja portaal kirjutab olulised tegevused auditilogisse.

### Kasutajate privaatsus

- Portaal hoiab nime, e-posti, rühmi ja masinaid ning seda, mis portaali kasutamisel tekib: sisselogimised ja
  tegevused (koos IP-aadressiga), laborite tulemused, vestlus, tagasiside ja kasutusstatistika.
- Kui õpetaja võtab õpilase sessiooni üle, **näeb õpilane seda** portaalis. Õpetaja saab õpilase portaali ka ainult
  vaadata; selle kohta õpilane eraldi teadet ei saa. Mõlemad jäävad auditilogisse.
- Õpetaja ei saa õpilase nimel muuta tema SSH võtmeid, parooli ega kaheastmelist kinnitust.
- Administraator saab lahkunud kasutaja isikuandmed kustutada. Auditilogi vanu ridu ei muudeta.

### Mida õpilane tohib teha?

- ✅ Katsetada oma masinates ja privaatvõrkudes mida iganes, sh ründe- ja kaitseharjutusi.
- ✅ Teha masinast ruuter, tulemüür või server.
- ❌ Rünnata teisi õpilasi, labori infrastruktuuri või väliseid süsteeme.
- ❌ Kasutada laborit väljaspool õppetööd ebaseaduslikuks tegevuseks.

Reeglite rikkumise korral saab administraator masina **karantiini** panna ja võrgust lahti ühendada.

### Turvaprobleemist teatamine

Kui leiad laborist või portaalist turvavea, anna sellest teada labori meeskonnale otse ja ära jaga seda avalikult enne, kui see on parandatud.

<p align="right"><a href="#sisukord">↑ Sisukorda</a></p>

---

## Korduma kippuvad küsimused

#### Kas õpilane peab oma arvutisse midagi paigaldama?

Ei. Kõik töötab brauseris: konsool, masinate haldus ja võrgud. Soovi korral saab kasutada SSH-d või VS Code'i.

#### Kas labor töötab ka kodus?

Jah. Portaal on internetis ([technolabor.ee](https://technolabor.ee)), sisselogimine käib kooli kontoga. VPN-i pole vaja.

#### Mitu masinat õpilane saab?

Seda määrab rühma kvoot, mida õpetaja ja administraator saavad muuta. Tavaliselt piisab mitmest masinast korraga,
et ehitada näiteks ruuter + server + tööjaam võrgulabor.

#### Kas masinad jäävad alles igaveseks?

Ei. Igal masinal on kehtivusaeg. Enne aegumist tuleb teade ja masinale saab taotleda pikendust. Nii ei jää klastrisse
unustatud masinaid.

#### Mis juhtub, kui server rikki läheb?

Masinate kettad on Ceph salvestuses kolmes koopias eri korpustes, nii et andmed ei kao. Masina saab käivitada teises
serveris. Hoolduse ajaks liigutatakse masinad töö käigus teise serverisse.

#### Kas õpilased näevad teineteise masinaid?

Ei portaalis. Iga õpilane näeb ainult oma masinaid ja võrke. Õpetaja näeb oma rühma õpilaste masinaid.

#### Kas ma saan teha oma labori tervele klassile?

Jah. Õpetaja koostab labori (masinad, võrgud, juhend ja soovi korral automaatkontrollid) ja käivitab selle tervele rühmale
ühe nupuga. Tulemusi näeb koondtabelis.

#### Kas laborit saab kasutada eksamiks?

Jah. Eksamirežiimis on ajapiirang, internet saab olla suletud ja õpilane näeb ainult eksami masinaid. Eksami lõpus
tehakse tööst automaatselt snapshot.

#### Kas külalised väljastpoolt kooli saavad laborit kasutada?

Jah, administraatori kutsega külaliskontoga (parool + kaheastmeline kinnitus, piiratud kehtivusaeg). Sobib töötubadeks
ja koostööprojektideks.

#### Kas laborit saab automatiseerida?

Jah. Portaalil on REST API, isiklikud API tokenid, käsurea tööriist `klab` ja Terraformi tugi.

<p align="right"><a href="#sisukord">↑ Sisukorda</a></p>

---

## Kasulikud lingid

- Portaal: **https://technolabor.ee**
- Kasutusjuhendid (wiki): **https://wiki.technolabor.ee**

Küsimused ja ettepanekud: võta ühendust labori meeskonnaga.
