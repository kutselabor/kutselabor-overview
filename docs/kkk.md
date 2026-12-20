# Korduma kippuvad küsimused

[← Tagasi avalehele](../README.md)

### Kas õpilane peab oma arvutisse midagi paigaldama?

Ei. Kõik töötab brauseris: konsool, masinate haldus ja võrgud. Soovi korral saab kasutada SSH-d või VS Code'i.

### Kas labor töötab ka kodus?

Jah. Portaal on internetis ([technolabor.ee](https://technolabor.ee)), sisselogimine käib kooli kontoga. VPN-i pole vaja.

### Mitu masinat õpilane saab?

Seda määrab rühma kvoot, mida õpetaja ja administraator saavad muuta. Tavaliselt piisab mitmest masinast korraga,
et ehitada näiteks ruuter + server + tööjaam võrgulabor.

### Kas masinad jäävad alles igaveseks?

Ei. Igal masinal on kehtivusaeg. Enne aegumist tuleb teade ja masinale saab taotleda pikendust. Nii ei jää klastrisse
unustatud masinaid.

### Mis juhtub, kui server rikki läheb?

Masinate kettad on Ceph salvestuses kolmes koopias eri korpustes, nii et andmed ei kao. Masina saab käivitada teises
serveris. Hoolduse ajaks liigutatakse masinad töö käigus teise serverisse.

### Kas õpilased näevad teineteise masinaid?

Ei portaalis. Iga õpilane näeb ainult oma masinaid ja võrke. Õpetaja näeb oma rühma õpilaste masinaid.

### Kas ma saan teha oma labori tervele klassile?

Jah. Õpetaja koostab labori (masinad, võrgud, juhend ja soovi korral automaatkontrollid) ja käivitab selle tervele rühmale
ühe nupuga. Tulemusi näeb koondtabelis.

### Kas laborit saab kasutada eksamiks?

Jah. Eksamirežiimis on ajapiirang, internet saab olla suletud ja õpilane näeb ainult eksami masinaid. Eksami lõpus
tehakse tööst automaatselt snapshot.

### Kas külalised väljastpoolt kooli saavad laborit kasutada?

Jah, administraatori kutsega külaliskontoga (parool + kaheastmeline kinnitus, piiratud kehtivusaeg). Sobib töötubadeks
ja koostööprojektideks.

### Kas laborit saab automatiseerida?

Jah. Portaalil on REST API, isiklikud API tokenid, käsurea tööriist `klab` ja Terraformi tugi.
