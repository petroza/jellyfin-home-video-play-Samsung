# Jellyfin: domácí filmy na Samsung Smart TV (Tizen)

🇬🇧 [English version](README.en.md)

Domácí filmotéka z PC s Windows do televize Samsung přes **oficiální Jellyfin Server** a **nativní aplikaci
Jellyfin na televizi**. Žádný vlastní server, žádné přehrávání v prohlížeči televize. Cílem je hlavně
**stabilní přehrávání** (Direct Play, přetáčení, pokračování od místa, kde jste skončili).

Řešení je ověřené na Samsungu **UE70RU7092** (2019, Tizen 5.0) a Jellyfinu **12.4**. Server běží na Windows 11
s grafikou NVIDIA RTX.

> Repozitář obsahuje jen princip, skripty a návod. Nejsou v něm filmy, hesla, certifikáty, instalačky ani adresy konkrétní sítě.

## Pro jaké televize to je

Pro **televize Samsung se systémem Tizen**, hlavně modely **2017–2020**, pro které Jellyfin v obchodě aplikací
není. Rok výroby poznáte podle písmene v označení modelu, například UE70**R**U7092 = 2019.

| Rok | Písmeno v modelu | Tizen | Jellyfin v obchodě Samsung | Tento návod (instalace z PC) | Vyrovnání hlasitosti |
|---|---|---|---|---|---|
| 2017 | M (např. UE55**M**U6172) | 3.0 | ❌ | ⚠️ neověřeno | ⚠️ spíš ne |
| 2018 | N (např. UE55**N**U7172) | 4.0 | ❌ | ⚠️ mělo by fungovat | ⚠️ spíš ne |
| **2019** | **R** (např. UE70**R**U7092) | **5.0** | ❌ | ✅ **ověřeno** | ❌ **nefunguje** |
| 2020 | T (např. UE55**T**U7172) | 5.5 | ❌ | ⚠️ mělo by fungovat | ⚠️ spíš ne |
| 2021 a novější | A, B, C, D… | 6.0+ | ✅ stačí obchod | není potřeba | ⚠️ spíš ne |

- Ověřeno je to na **UE70RU7092** (2019, Tizen 5.0) s Jellyfinem 12.4. U ostatních modelů se podívejte do seznamu
  odzkoušených televizí v [jellyfin-tizen-builds/COMPATIBILITY.md](https://github.com/jeppevinkel/jellyfin-tizen-builds/blob/HEAD/COMPATIBILITY.md).
- U televizí **2021 a novějších** stačí aplikace z obchodu.
- **Vyrovnání hlasitosti v aplikaci (krok 6) na ověřené TV nefunguje** – viz poznámka v kroku 6. Místo něj použijte
  vestavěnou funkci televize **Automatická hlasitost**.
- Samsungy **z roku 2016 a starší** (Tizen 2.x, ještě starší Orsay) mají příliš starý prohlížeč a současný Jellyfin
  na nich nejspíš nepoběží. **Není to ani pro jiné značky**: LG (webOS) a Android TV / Google TV mají vlastní
  aplikaci Jellyfin.
- Režim vývojáře, přes který se aplikace instaluje, mají všechny Samsungy s Tizenem. Nepotřebujete účet Samsung
  ani nic platit.

---

## Jak to funguje

```mermaid
flowchart LR
    subgraph PC["PC s Windows (domácí síť)"]
        DISK[("Složka s filmy<br/>např. D:\FILMY")]
        JF["Jellyfin Server<br/>služba Windows, autostart<br/>port 8096"]
        GPU["NVIDIA NVENC/NVDEC<br/>jen když je nutný převod"]
        DISK -- čte jen pro čtení --> JF
        JF -. převod .-> GPU
    end

    subgraph TV["Samsung Smart TV (Tizen)"]
        APP["Aplikace Jellyfin<br/>(nativní .wgt)"]
        PLAYER["Přehrávač TV<br/>H.264 / HEVC / HDR10 / AC3 / E-AC3"]
        APP --> PLAYER
    end

    JF == "Direct Play: soubor beze změny (HTTP)" ==> APP
    JF -- "jen co TV neumí: převod (např. zvuk DTS → AAC)" --> APP
    PHONE["Mobil / PC v prohlížeči<br/>http://IP-PC:8096"] --- JF
```

**Co se kdy děje při spuštění filmu:**

```mermaid
flowchart TD
    A[Spuštění filmu na TV] --> B{Umí TV kontejner,<br/>video i zvuk?}
    B -- ano --> C[Direct Play<br/>soubor jde do TV beze změny<br/>nejstabilnější, PC skoro nepracuje]
    B -- jen zvuk ne<br/>např. DTS, TrueHD --> D[Obraz se kopíruje,<br/>převede se jen zvuk na AAC]
    B -- video ne --> E[Převod videa na GPU<br/>NVENC H.264]
    C & D & E --> F[Pozice se průběžně ukládá na server<br/>→ tlačítko Pokračovat na všech zařízeních]
```

**Jak se aplikace dostane do televize:**

```mermaid
sequenceDiagram
    participant U as Vy (ovladač)
    participant TV as Samsung TV
    participant PC as PC (Tizen CLI)
    U->>TV: Aplikace → 1 2 3 4 5 → Developer mode ON, IP = PC
    U->>TV: restart TV
    PC->>TV: GET :8001/api/v2 – ověření modelu a MAC (je to MOJE TV?)
    PC->>PC: podpis Jellyfin.wgt vlastním certifikátem
    PC->>TV: sdb connect :26101
    PC->>TV: tizen install Jellyfin.wgt
    TV-->>U: ikona Jellyfin mezi aplikacemi
```

### Proč sideload a ne obchod Samsung

Aplikace Jellyfin v obchodě Samsung Apps je jen pro televize **2021 a novější** (Tizen 6+). Starší modely
(2017–2020) ji v obchodě nenajdou. Stejnou oficiální aplikaci
([jellyfin/jellyfin-tizen](https://github.com/jellyfin/jellyfin-tizen)) ale jde nainstalovat z PC v režimu
vývojáře. Hotové sestavené balíčky jsou v
[jeppevinkel/jellyfin-tizen-builds](https://github.com/jeppevinkel/jellyfin-tizen-builds).

**Verze aplikace v TV musí odpovídat verzi serveru.** Při aktualizaci serveru proto nainstalujte i novou aplikaci
(postup je stejný, podepisuje se stejným certifikátem).

---

## Co je potřeba

| Co | Kde |
|---|---|
| PC s Windows 10/11 v domácí síti (ideálně kabelem, s pevnou IP nebo DHCP rezervací) | – |
| Jellyfin Server pro Windows | https://jellyfin.org/downloads/windows |
| Tizen Studio **CLI** (web-cli, bez IDE) od Samsungu | https://developer.tizen.org/development/tizen-studio/download |
| Jellyfin.wgt **stejné verze jako server** | https://github.com/jeppevinkel/jellyfin-tizen-builds/releases |
| Volitelně grafika NVIDIA (převod videa) | – |
| Python 3 (jen pro `tv_info.py`) | https://www.python.org |

---

## Instalace krok za krokem

### 1. Server na PC

1. Stáhněte instalačku Jellyfin Serveru pro Windows a ověřte její SHA256.
2. Ve **zvýšeném** PowerShellu spusťte:
   ```powershell
   .\scripts\1_install_server.ps1 -Installer C:\Downloads\jellyfin_12.4_windows-x64.exe
   ```
   Skript nainstaluje Jellyfin jako službu se **startem s Windows** a **restartem při pádu**. Ve firewallu otevře
   porty 8096/TCP a 7359/UDP, ale **jen pro soukromou síť a místní podsíť**.
3. Zkontrolujte, že síť PC má profil **Soukromá**:
   ```powershell
   Get-NetConnectionProfile
   ```
4. **Nastavte PC v routeru pevnou adresu** (DHCP rezervaci). Jinak po restartu routeru televize server nenajde,
   viz [Pozor na adresu PC](#️-pozor-na-adresu-pc-nastavte-ji-natrvalo).

### 2. Knihovna filmů

1. Ještě **před** dokončením průvodce spusťte:
   ```powershell
   .\scripts\2_setup_library.ps1 -MediaPath 'D:\FILMY' -ServerName 'FILMY'
   ```
   Skript nastaví češtinu a vytvoří knihovnu **Filmy**. Je jen pro čtení: do složek s filmy se nic nezapisuje,
   metadata a náhledy jsou v `C:\ProgramData\Jellyfin\Server`.
2. Otevřete `http://localhost:8096` a projděte průvodce. Účet správce si založte sami a heslo si zapamatujte.
   **Proklikejte se až na poslední „Hotovo“** (viz [Řešení problémů](#řešení-problémů)).

#### Víc knihoven (např. filmy podle jazyka)

Každá knihovna je v aplikaci na TV samostatná dlaždice. Hodí se třeba na oddělení filmů s českým a ukrajinským
dabingem, filmů pro děti nebo seriálů. Princip je jednoduchý: **jedna podsložka = jedna knihovna**.

```
D:\FILMY\
├── CZ\   → knihovna „Filmy“
└── UA\   → knihovna „UA filmy“
```

- **Při prvním nastavení** (před dokončením průvodce) to udělá skript:
  ```powershell
  .\scripts\2_setup_library.ps1 -ServerName 'FILMY' -Libraries @{ 'Filmy' = 'D:\FILMY\CZ'; 'UA filmy' = 'D:\FILMY\UA' }
  ```
- **Později** ve webovém rozhraní: **Ovládací panel → Knihovny → Přidat knihovnu**, typ obsahu *Filmy*, složka
  `D:\FILMY\UA`. U původní knihovny pak v jejím nastavení odeberte kořen `D:\FILMY` a přidejte `D:\FILMY\CZ`, jinak by
  se UA filmy ukazovaly v obou knihovnách.
- Žádný film nesmí zůstat přímo v kořeni `D:\FILMY`, jinak v aplikaci zmizí. Přesuňte ho do některé podsložky.
- Jellyfin pozná film podle cesty k souboru. Po přesunu souboru nebo změně složek knihovny může zmizet rozkoukaná
  pozice („Pokračovat“). Proto je lepší složky rozdělit hned na začátku.

### 3. Převod na grafické kartě (NVIDIA)

Nastavení kódování jde změnit jen po přihlášení, proto přes webové rozhraní:
**Ovládací panel → Přehrávání → Překódování**

- Hardwarová akcelerace: **Nvidia NVENC**
- Dekódování: zaškrtnout H.264, HEVC, MPEG2, VC1, VP8, VP9, AV1, HEVC 10bit a VP9 10bit
- Kódování: **H.264**. *HEVC a AV1 kódování vypnout*, protože H.264 je pro starší televize nejbezpečnější.
- Tone mapping: zapnout (HDR → SDR, když je potřeba)

Cílem ale je, aby převod skoro nikdy nebyl potřeba (Direct Play).

### 4. Aplikace do televize

1. Nainstalujte **Tizen Studio CLI**, například do `C:\tizen-studio`. Tichá instalace:
   ```powershell
   web-cli_Tizen_Studio_6.1_windows-64.exe --accept-license C:\tizen-studio
   ```
   Instalátor může po dokopírování souborů zůstat viset. Jakmile existuje `tools\sdb.exe`, je hotovo.
2. Stáhněte `Jellyfin.wgt` **stejné verze jako server**.
3. **Na televizi zapněte režim vývojáře:**
   1. Otevřete **Aplikace**.
   2. Na ovladači stiskněte **1 2 3 4 5**.
   3. Zvolte **Developer mode → On** a jako **Host PC IP** zadejte IP vašeho PC.
   4. Televizi **restartujte**, nejlépe na 10 s ze zásuvky.
4. Zjistěte, že na zvolené IP je opravdu vaše televize:
   ```powershell
   python scripts\tv_info.py 192.168.1.20
   ```
   Zapište si `modelName` a `wifiMac`.
5. Nainstalujte aplikaci:
   ```powershell
   .\scripts\3_install_tv.ps1 -TvIp 192.168.1.20 -ExpectedModel UE70RU7092UXXH -ExpectedMac aa:bb:cc:dd:ee:ff `
                              -Wgt C:\Downloads\Jellyfin.wgt -TizenRoot C:\tizen-studio
   ```
   Skript **nejdřív ověří model a MAC**, aby se aplikace nenainstalovala do sousedovy televize na stejné síti.
   Při prvním spuštění vytvoří podpisový certifikát a jeho heslo uloží mimo repozitář. Podepíše kopii balíčku,
   připojí se k TV, aplikaci nainstaluje a spustí.

### 5. První spuštění na TV

1. Aplikace Jellyfin server často nenajde sama. V takovém případě zvolte **Přidat server** a zadejte
   `IP-PC:8096`, například `192.168.1.10:8096`.
2. Přihlaste se. Pohodlnější je **Rychlé připojení**: televize ukáže kód a vy ho potvrdíte na PC nebo mobilu,
   kde jste přihlášení (ikona uživatele → Rychlé připojení). Heslo pak nemusíte psát ovladačem.

### 6. Vyrovnání hlasitosti na ovladači (experimentální – na Samsung TV nefunguje)

> ⚠️ **Na UE70RU7092 (Tizen 5.0) to nefunguje.** Televize přehrává video hardwarovým přehrávačem a zvuk videa do
> Web Audio vůbec nepustí. Vyrovnávač dostane ticho, pojistka vrátí původní zvuk a ukáže hlášku
> „Vyrovnání tady nejde – zvuk vrácen“. V prohlížeči na PC funguje. Jiné televize Samsung se nejspíš chovají
> stejně ([podobná zkušenost s TV 2021](https://forum.developer.samsung.com/t/webaudio-on-tizentv/25669)).
>
> **Co funguje:** vestavěná funkce televize *Nastavení → Zvuk → Nastavení pro odborníky → Automatická hlasitost*
> (**Normální** / **Noc**). Nastaví se jednou a platí pro všechno včetně Jellyfinu.
>
> Popis níže zůstává pro zájemce, kteří to chtějí zkusit na jiném zařízení nebo to vylepšit.

Znáte to: dialogy šeptají a výbuchy řvou. Do aplikace jde přidat rychlou volbu na **tlačítko kanálů** ovladače,
bez jakéhokoli nastavování v televizi:

| Během přehrávání filmu | Co se stane |
|---|---|
| **CH ▲** | Vypnuto → 🔊 **Vyrovnat hlasitost** → 🌙 **Noční režim** → Vypnuto |
| **CH ▼** | vyrovnání vypnout |

![Ovladač: CH ▲ přepíná vyrovnání hlasitosti, CH ▼ ho vypne](docs/ovladac.svg)

Nahoře na obrazovce se na 2 vteřiny ukáže, který režim je zapnutý. Aplikace si režim pamatuje i pro další filmy.
Mimo přehrávání tlačítko nic nedělá.

```mermaid
flowchart LR
    V["Video v aplikaci"] --> S["Web Audio<br/>MediaElementSource"]
    S --> K["Kompresor<br/>ztiší špičky"]
    K --> G["Zesílení<br/>zvedne dialogy"]
    G --> R["Reproduktory TV"]
    S -. "Vypnuto = zvuk jde beze změny" .-> R
```

- **Vyrovnat hlasitost**: mírná komprese (práh −28 dB, poměr 4:1, +5 dB). Hodí se na běžné večerní sledování.
- **Noční režim**: silná komprese (práh −40 dB, poměr 12:1, +11 dB). Výbuchy a hudba jsou skoro stejně hlasité
  jako řeč.
- **Pojistky**: ve stavu *Vypnuto* skript na zvuk vůbec nesahá. Když by po zapnutí bylo ticho (televize Web Audio
  u videa nepodporuje), sám vrátí původní zvuk a ukáže hlášku.
- Jellyfin jinak tlačítko kanálů používá k přeskočení na další položku. Během filmu ho skript zachytí, takže film
  nepřeskočí.

**Instalace:** skript přidá [tv/vyrovnani.js](tv/vyrovnani.js) do staženého balíčku. Originál zůstane beze změny.
Nový balíček pak nainstalujete obvyklým skriptem jako aktualizaci, takže přihlášení na TV zůstane.

```powershell
.\scripts\4_add_volume_leveling.ps1 -Wgt C:\Downloads\Jellyfin.wgt
# -> C:\Downloads\vyrovnani\Jellyfin.wgt
.\scripts\3_install_tv.ps1 -TvIp 192.168.1.20 -ExpectedModel UE70RU7092UXXH -ExpectedMac aa:bb:cc:dd:ee:ff `
                           -Wgt C:\Downloads\vyrovnani\Jellyfin.wgt -TizenRoot C:\tizen-studio
```

**Návrat zpět:** nainstalujte stejným způsobem původní `C:\Downloads\Jellyfin.wgt`.
**Při aktualizaci serveru** stáhněte nový `.wgt` a skript 4 spusťte znovu, jinak vyrovnání v nové verzi nebude.

Vyzkoušeno na UE70RU7092 (Tizen 5.0) s Jellyfinem 12.4: aplikace se nainstaluje a CH ▲ nepřeskočí film, ale
vyrovnání zvuku na této TV nefunguje (viz upozornění výše).

---

## Co televize 2019 (Tizen 5) umí přehrát přímo

| | Direct Play | Poznámka |
|---|---|---|
| MP4 / MKV, H.264 | ✅ | |
| MKV, HEVC (i 10bit), 4K, HDR10 | ✅ | |
| Dolby Vision | ⚠️ | TV ho neumí; profil 8 přehraje jako HDR10, profil 5 se převádí |
| AVI, MPEG-4 ASP (XviD/DivX) | ✅/⚠️ | starší ripy, většinou jdou |
| Zvuk AAC, AC3, E-AC3 (DD+) | ✅ | |
| Zvuk **DTS**, TrueHD | ❌ | server převede **jen zvuk** na AAC, obraz jde beze změny |

Jak se film opravdu přehrává, uvidíte v **Ovládacím panelu → Aktivita / Relace**: Direct Play, nebo Transcode
i s důvodem.

---

## Tipy pro televizi

### ⚠️ Pozor na adresu PC: nastavte ji natrvalo

Televize si pamatuje server **podle IP adresy** (např. `192.168.1.10:8096`) a stejně tak režim vývojáře (Host PC IP).
Router ale adresy rozdává dynamicky a **po restartu routeru může PC dostat jinou adresu**. Televize pak hlásí, že
server nenajde, a nainstalovat do ní nejde nic.

- **Řešení jednou provždy:** v routeru nastavte pro PC **rezervaci adresy** (DHCP rezervace, „statické přidělení“,
  „Address Reservation“) podle MAC adresy síťové karty PC. MAC zjistíte příkazem `Get-NetAdapter`.
- Rezervujte tu adresu, kterou PC má teď (`ipconfig`). Na televizi pak nemusíte nic měnit.
- Některé routery nemají webové nastavení a nastavují se jen aplikací výrobce. Rezervace bývá v části *DHCP*.
- Když už se to stalo: buď v routeru PC vraťte původní adresu, nebo na TV zadejte nový server (`nová-IP:8096`)
  a v režimu vývojáře novou Host PC IP.

#### Rezervace je nastavená, a PC má stejně jinou adresu?

Pak adresy v síti nejspíš **rozdává ještě jiné zařízení**, typicky **Wi-Fi zesilovač (extender)** nebo druhý router.
Některé zesilovače mají rozdávání adres (DHCP server) v režimu **Auto** a samy ho občas zapnou. Rezervace v hlavním
routeru pak nefunguje, protože PC dostane adresu od zesilovače.

1. Zjistěte, kdo adresu přidělil:
   ```powershell
   ipconfig /all
   ```
   Řádek **DHCP Server** musí ukazovat adresu hlavního routeru (stejnou jako *Default Gateway*). Pokud je tam jiná
   adresa, je to ten zesilovač.
2. Otevřete tu adresu v prohlížeči (`http://adresa-zesilovače`), přihlaste se a v části **DHCP Server** nastavte
   **Off** (ne *Auto*). Uložte.
3. Obnovte adresu PC:
   ```powershell
   ipconfig /release; ipconfig /renew
   ```
   PC teď dostane adresu od hlavního routeru včetně rezervace. Televizi případně vypněte a zapněte.

### Některé filmy vypadají „moc plynule“ (efekt telenovely)

Filmy mají skoro vždy **24 snímků za sekundu** (23,976). Když některý působí plynule jako televizní zprávy, obvykle
to **nedělá soubor, ale televize**: funkce **Auto Motion Plus** (u novějších modelů *Čistota obrazu*) dopočítává
mezisnímky.

- Samsung má **oddělené nastavení obrazu pro HDR**. Proto se to často týká jen 4K HDR filmů, zatímco běžné filmy
  vypadají normálně.
- **Oprava:** pusťte HDR film (aby televize byla v HDR režimu) a pak *Nastavení → Obraz → Nastavení pro odborníky →
  Auto Motion Plus* → **Vypnuto**, nebo **Vlastní** s *Rozmazání* i *Chvění* na **0**. Nastavení se uloží jen pro
  režim, ve kterém je televize právě teď, takže to případně zopakujte i u běžného (SDR) filmu.
- Skutečnou snímkovou frekvenci souboru uvidíte v Jellyfinu v detailu filmu (Informace o médiu → *Snímková
  frekvence*). **25 fps** jsou evropské TV a DVD verze, **50 / 60 fps** televizní dokumenty, a **48 fps** u filmu
  z kina znamená, že někdo snímky uměle zdvojil. Pak pomůže jen jiná verze souboru.

### Hlasitost: tiché dialogy, hlasité výbuchy

*Nastavení → Zvuk → Nastavení pro odborníky → Automatická hlasitost* → **Normální** (nebo **Noc**). Platí pro
všechny aplikace včetně Jellyfinu. (Vyrovnání přímo v aplikaci na Samsungu nejde, viz krok 6.)

### Mazání filmů z televize

Uživatel, který má povolené mazání (správce ho má automaticky, ostatním ho zapnete v *Ovládací panel → Uživatelé →
uživatel → Povolit mazání médií*), může film smazat přímo na TV: detail filmu → **⋮** (nebo podržet **OK** na
plakátu) → **Smazat**.

- Mazání je **trvalé**: soubor nejde do koše. Smažou se i soubory se stejným názvem vedle něj (titulky).
- Služba Jellyfin musí mít ke složce s filmy právo zápisu. Na datových discích to obvykle platí (*Authenticated
  Users: Modify*), ověříte to příkazem `icacls D:\FILMY`.
- Kdo by neměl mazat (děti, návštěva), ať má vlastní účet bez tohoto práva.

---

## Řešení problémů

| Příznak | Příčina / řešení |
|---|---|
| TV píše „nebyly nalezeny žádné servery“ | Automatické hledání (UDP 7359) na Tizenu často nefunguje. Zadejte server ručně: `IP-PC:8096`. |
| TV místo přihlášení ukazuje průvodce nastavením | Průvodce na serveru nebyl dokončený (`IsStartupWizardCompleted=false` v `system.xml`). Dokončete ho v prohlížeči až do „Hotovo“, nebo z PC: `Invoke-WebRequest http://localhost:8096/Startup/Complete -Method Post`. Průvodce na TV heslo existujícího účtu nezmění. |
| Zapomenuté heslo | Na přihlašovací stránce PC zvolte **Zapomenuté heslo** a zadejte uživatele. PIN se uloží do `C:\ProgramData\Jellyfin\Server\passwordreset*.json`. Po jeho zadání na stránce PIN je **heslo = ten PIN** (např. `AB-12-CD-34`). Přihlaste se s ním a v Profilu ho změňte. |
| `tv_info.py` hlásí `developerMode: 0` | Některé modely hlásí 0, i když je režim zapnutý. Rozhoduje, jestli projde `sdb connect IP:26101`. |
| `sdb connect` neprojde | Režim vývojáře je zapnutý s jinou IP, TV po zapnutí nebyla restartovaná, nebo PC a TV nejsou ve stejné síti. |
| Po aktualizaci serveru aplikace na TV hlásí chybu | Verze aplikace a serveru se liší. Stáhněte nový `.wgt` stejné verze a spusťte znovu krok 4.5. |
| `tv_info.py` nebo `sdb connect` na staré IP neodpovídá | TV dostala od routeru jinou adresu (DHCP). Najděte ji podle MAC: `Get-NetNeighbor \| Where-Object LinkLayerAddress -like 'AA-BB-CC*'`. Trvale pomůže rezervace IP v routeru. |
| CH ▲ během filmu přeskočí na další film | Normální chování Jellyfinu (kanál = další položka). Krok 6 to mění, ale vyrovnání na Samsung TV nefunguje. |
| Po restartu routeru TV nenajde server | PC dostalo jinou IP. V routeru nastavte pro PC rezervaci adresy (DHCP rezervace podle MAC). |
| PC má jinou adresu, i když je rezervace nastavená | Adresy rozdává i jiné zařízení (Wi-Fi zesilovač). `ipconfig /all` → *DHCP Server*; v zesilovači vypněte DHCP (Off, ne Auto). |
| Volání API vrací 401 | Od verze 12 nefunguje `?api_key=` v URL. Použijte hlavičku `Authorization: MediaBrowser Client="x", Device="x", DeviceId="x", Version="1", Token="…"`. |

---

## Bezpečnost

- Server je dostupný **jen z domácí sítě**: firewall pouští pouze profil Private a místní podsíť. Port do internetu
  se neotevírá.
- Do repozitáře nikdy nedávejte `*.p12`, hesla, `*.wgt`, instalačky ani filmy. Hlídá to `.gitignore`.
- Každý člen domácnosti by měl mít vlastní účet (Ovládací panel → Uživatelé), aby měl svou historii
  a „Pokračovat ve sledování“.
- Režim vývojáře na TV může zůstat zapnutý. Povoluje instalaci jen z jedné IP adresy, té vašeho PC.

## Licence a poděkování

Skripty v tomto repozitáři jsou volně k použití. Jellyfin je pod licencí GPL-2.0 a je projektem
[jellyfin.org](https://jellyfin.org). Balíčky pro Tizen sestavuje
[jeppevinkel/jellyfin-tizen-builds](https://github.com/jeppevinkel/jellyfin-tizen-builds).
