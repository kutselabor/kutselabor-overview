# Mallid

[← Tagasi avalehele](../README.md)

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

## Kõik mallid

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

## Oma mallid

- **Õpetaja** saab teha oma masinast **rühma malli**: näiteks eelseadistatud labori lähtemasina, mille iga õpilane saab endale.
- **Õpilane** saab teha oma masinast **isikliku malli**.
- Õpetaja saab jagada rühmaga **ISO-faile** ning ISO-t saab laadida ka otse URL-ist.
