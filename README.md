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

| Dokument | Millest räägib |
|---|---|
| [Riistvara](docs/riistvara.md) | Serverid, salvestus, võrguseadmed ja mida see õppetöö jaoks tähendab |
| [Tehnoloogiad](docs/tehnoloogiad.md) | Tarkvara virn (stack): Proxmox, Ceph, TrueNAS, portaal, monitooring |
| [Võrk](docs/vork.md) | Kuidas võrk on loogiliselt jaotatud ja kuidas õpilaste võrgud on eraldatud |
| [TechnoTLN portaal](docs/portaal.md) | Mida portaal õpilasele, õpetajale ja administraatorile võimaldab |
| [Mallid](docs/mallid.md) | Millised operatsioonisüsteemid ja seadmed on ühe klikiga saadaval |
| [Turvalisus ja privaatsus](docs/turvalisus.md) | Põhimõtted, kuidas labor kaitseb kasutajaid ja ennast |
| [KKK](docs/kkk.md) | Korduma kippuvad küsimused õpetajatelt ja huvilistelt |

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

## Kasulikud lingid

- Portaal: **https://technolabor.ee**
- Kasutusjuhendid (wiki): **https://wiki.technolabor.ee**

Küsimused ja ettepanekud: võta ühendust labori meeskonnaga.
