# TechnoTLN portaal

[← Tagasi avalehele](../README.md)

**TechnoTLN portaal** ([technolabor.ee](https://technolabor.ee)) on labori enda arendatud veebikeskkond, kus õpilased ja
õpetajad loovad virtuaalmasinaid, konteinereid ja privaatvõrke kooli Proxmox klastrisse. Kõik käib brauseris:
mingit tarkvara ei pea oma arvutisse paigaldama. Portaal töötab ka telefonis ja on kasutatav **eesti, inglise ja vene** keeles.

Kasutusjuhendid on wikis: [wiki.technolabor.ee](https://wiki.technolabor.ee).

## Rollid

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

## Mida õpilane saab teha?

| | Võimalus |
|---|---|
| 🧪 | Luua virtuaalmasina või LXC konteineri valmis mallist mõne klikiga ([mallid](mallid.md)) |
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

## Mida õpetaja saab teha?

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

## Kuidas masin sünnib?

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

## Masina elutsükkel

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

## Portaali arhitektuur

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

## Pildid

Portaali ekraanipilte ja samm-sammulisi juhendeid leiad wikist: [wiki.technolabor.ee](https://wiki.technolabor.ee).
