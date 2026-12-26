# Turvalisus ja privaatsus

[← Tagasi avalehele](../README.md)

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

## Põhimõtted

- **Õpilaste masinad on ebausaldusväärsed.** Neil on ligipääs ainult internetti; labori sisevõrgud on nende eest suletud.
- **Vähimad õigused.** Portaal suhtleb klastriga piiratud õigustega kasutajana, mis näeb ainult portaali loodud masinaid.
- **Ükski sisemine teenus pole otse internetis.** Portaal ja wiki on avaldatud Cloudflare'i tunneli kaudu.
- **Paroolid ja võtmed ei ole koodis ega dokumentatsioonis.** Need on eraldi paroolihalduris.
- **Kõik muudatused on jälgitavad.** Infrastruktuuri muudatused käivad läbi Git-i ja portaal kirjutab olulised tegevused auditilogisse.

## Kasutajate privaatsus

- Portaal hoiab nime, e-posti, rühmi ja masinaid ning seda, mis portaali kasutamisel tekib: sisselogimised ja
  tegevused (koos IP-aadressiga), laborite tulemused, vestlus, tagasiside ja kasutusstatistika.
- Kui õpetaja võtab õpilase sessiooni üle, **näeb õpilane seda** portaalis. Õpetaja saab õpilase portaali ka ainult
  vaadata; selle kohta õpilane eraldi teadet ei saa. Mõlemad jäävad auditilogisse.
- Õpetaja ei saa õpilase nimel muuta tema SSH võtmeid, parooli ega kaheastmelist kinnitust.
- Administraator saab lahkunud kasutaja isikuandmed kustutada. Auditilogi vanu ridu ei muudeta.

## Mida õpilane tohib teha?

- ✅ Katsetada oma masinates ja privaatvõrkudes mida iganes, sh ründe- ja kaitseharjutusi.
- ✅ Teha masinast ruuter, tulemüür või server.
- ❌ Rünnata teisi õpilasi, labori infrastruktuuri või väliseid süsteeme.
- ❌ Kasutada laborit väljaspool õppetööd ebaseaduslikuks tegevuseks.

Reeglite rikkumise korral saab administraator masina **karantiini** panna ja võrgust lahti ühendada.

## Turvaprobleemist teatamine

Kui leiad laborist või portaalist turvavea, anna sellest teada labori meeskonnale otse ja ära jaga seda avalikult enne, kui see on parandatud.
