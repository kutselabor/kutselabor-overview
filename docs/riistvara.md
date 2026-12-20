# Riistvara

[← Tagasi avalehele](../README.md)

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

## Serverid

| Grupp | Mudel | Kogus | CPU (sõlme kohta) | RAM (sõlme kohta) | Roll |
|---|---|---|---|---|---|
| 🟣 **Ceph** | Supermicro BigTwin (2 sõlme 2U korpuses) | 6 | 2× Intel Xeon Silver 4314, 32 tuuma / 64 lõime | 128 GB DDR4 | Arvutus **ja** jagatud NVMe salvestus (12 NVMe ketast sõlmes) |
| 🟢 **Compute** | Supermicro BigTwin (4 sõlme 2U korpuses) | 4 | 2× Intel Xeon Silver 4310, 24 tuuma / 48 lõime | 128 GB DDR4 | Üldine arvutusvõimsus |
| 🟡 **Fast compute** | Minisforum MS-01 | 8 | Intel Core i9-13900H, 6 P-tuuma / 12 lõime | 96 GB DDR5 | Kõrge taktsagedusega CPU, töölauad ja kiiret ühte lõime vajavad ülesanded |
| 🔵 **Blade** | HPE BL460c Gen9 | 8+ | 2× Intel Xeon E5-2697 v3, 28 tuuma / 56 lõime | 256–512 GB DDR4 | Lisavõimsus koormuse tippudeks (overflow); mälumahukad ülesanded |

> [!TIP]
> Portaal paigutab uued masinad automaatselt kõige sobivamasse sõlme. Blade-serverid on **reserv**: neid kasutatakse siis,
> kui muud sõlmed on hõivatud, ja muul ajal võivad nad energia säästmiseks olla ootel (standby).

### Kuidas arvutusvõimsus jaguneb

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

## Salvestus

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

## Võrguriistvara

| Seade | Mis see on |
|---|---|
| Juniper SRX tulemüür | Ruuter ja tulemüür: eraldab võrgud, teeb NAT-i ja hoiab õpilaste masinaid kooli võrgust lahus |
| 2× HPE FlexFabric 5710 | Tuumkommutaatorid ühe loogilise seadmena (IRF stack): 10G SFP+ ja 40G QSFP+ pordid |
| Haldusvõrgu kommutaator | Eraldi 1G võrk serverite kaughaldusele (BMC, Intel AMT, iLO) |

Serverid on ühendatud **10G või 25G** linkidega, enamik kahe lingiga korraga (LACP), et ühe kaabli või pordi rike ei katkestaks
ühendust. Ceph sõlmedel on lisaks omavaheline otseühendus salvestusliikluse jaoks.

## Kaughaldus (out-of-band)

Igal serveril on eraldi halduskontroller (Supermicro BMC, HPE iLO või Intel AMT). Selle kaudu saab serverit sisse ja välja
lülitada, näha selle ekraani ning paigaldada operatsioonisüsteemi ka siis, kui server ise ei tööta. Haldusvõrk on
täiesti eraldi ja sellele ei pääse ligi õpilaste võrkudest ega internetist.

## Mida see õppetöö jaoks tähendab?

- 🧑‍🤝‍🧑 **Terve klass korraga:** iga õpilane saab mitu oma virtuaalmasinat ja need töötavad üheaegselt.
- 🪟 **Ka rasked süsteemid:** Windows Server, Windows 11, ja graafilised Linuxi töölauad.
- 🌐 **Päris võrgulaborid:** virtuaalsed ruuterid ja tulemüürid (VyOS, OPNsense, MikroTik, OpenWrt) oma privaatvõrkudes.
- 🛡️ **Töökindlus:** üksiku serveri rike ei peata tundi; masinad saab teise sõlme taaskäivitada.
