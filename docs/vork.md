# Võrk

[← Tagasi avalehele](../README.md)

Labori võrk on jaotatud **eraldi tsoonideks**. Põhimõte on lihtne: **kõik, mida pole otseselt lubatud, on keelatud**.
Õpilaste masinaid käsitletakse alati kui ebausaldusväärseid, nii et need ei pääse ligi labori enda infrastruktuurile.

> [!NOTE]
> Siin on kirjeldatud ainult loogiline ülesehitus. Aadressid, VLAN-id ja tulemüüri reeglid on sisemises dokumentatsioonis.

## Tsoonid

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

## Õpilase masina võrgud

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

### Miks VXLAN?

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

## Kuidas õpilane oma masinale ligi pääseb?

| Viis | Kuidas töötab |
|---|---|
| 🖥️ Konsool brauseris | Graafiline (noVNC) või tekstikonsool (xterm.js) otse portaalis; masinal ei pea olema avatud porte |
| 🔑 SSH lüüs | Üks ühine SSH-aadress; portaal suunab ühenduse õige masinani õpilase SSH võtme järgi |
| 💻 VS Code | Nupp "Ava VS Code'is" ja valmis SSH config |
| 🌐 Veebi eelvaade | Masinas töötav veebiteenus on nähtav eraldi alamdomeenis (`*.technolabor.eu`) |
| 🌍 Avalik IPv6 (valikuline) | Õpetaja kinnitusel saab masin avaliku IPv6 aadressi ainult lubatud portidele, ajaliselt piiratud |

Kõik need töötavad **ilma VPN-ita** ja ilma, et õpilase masin oleks otse internetist kättesaadav.

## Õpilaste omavaheline eraldatus

- Tulemüür lubab õpilaste tsoonist väljuda ainult internetti.
- Portaal haldab iga masina tulemüüri: masin saab kasutada ainult talle antud aadressi.
- Õpetaja saab vajadusel masina internetiühenduse sulgeda (näiteks eksami ajaks).
- Ühe masina ühenduste arv on piiratud, nii et üks masin ei saa kogu võrku umbe ajada.
