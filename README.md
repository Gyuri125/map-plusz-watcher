# MÁP+ Watcher

![MÁP+ ellenőrzés](https://github.com/Gyuri125/map-plusz-watcher/actions/workflows/map-plusz-check.yml/badge.svg)
![Tesztek](https://github.com/Gyuri125/map-plusz-watcher/actions/workflows/tests.yml/badge.svg)

> **English:** Watches new Hungarian MÁP+ government bond series and sends
> Discord/Telegram alerts when they are announced, when they become
> available for purchase, and before the sales period ends. The local
> scheduled check runs daily but only sends a message when something
> changes. GitHub Actions workflows are optional; the Pages dashboard
> refreshes daily.

Magyar állampapír-figyelő, kifejezetten a **MÁP+ (Magyar Állampapír Plusz)**
sorozatokra. Nem híreket gyűjt, nem híroldalakat scrape-el: kizárólag az ÁKK
hivatalos nyilvános ajánlattételeit és lakossági kamatadatait dolgozza fel.

A cél, hogy időben tudd:

- **mikor jelenik meg** egy új MÁP+ sorozat,
- **mikor és meddig vásárolható**,
- **mikor közeledik az utolsó vásárlási nap**, amíg a régi sorozat még kapható,
- **mennyiért** vehető meg (kamat, EHM, vételár),
- **mit tud** a termék (futamidő, kamatozás, címlet, kamatfizetés),
- melyik hivatalos dokumentumban vannak a részletek.

Az értesítések **Discordra és Telegramra** mennek. A figyelő helyben,
egyetlen paranccsal vagy a `scripts\run_local.bat` dupla kattintásával
futtatható; az értesítő GitHub Actions workflow manuális, a Pages
dashboard viszont naponta automatikusan frissül. A tesztek push/PR esetén
automatikusan futnak.
A dashboard, a kamatgrafikon, az összehasonlítás és a naptárletöltés
helyben is elérhető, GitHub Pages használatával pedig online is.

Helyi gyors használat: `python -m allampapir_ertesito setup` (Discord és
Telegram is bekapcsolható), majd `scripts\run_local.bat` dupla kattintás.

![MÁP+ értesítés mintája Discordon](docs/discord-preview.png)

*Minta: a Discord-üzenet elrendezése. A linkek a valós értesítésben kattinthatók.*

---

## Mit tartalmaz az értesítés?

Példa egy indulási értesítésre:

```text
Ma válik vásárolhatóvá: 2031/M6 MÁP+

A(z) 2031/M6 MÁP+ sorozat ma már megvásárolható.

  Sorozat: 2031/M6
  ISIN: HU0000407689
  Értékesítés: 2026. 10. 01. – 2026. 12. 31.
  Lejárat: 2031. 11. 27.
  Kamat: 5,00% – 6,00%
  EHM: 5,47%
  Termék: 5 éves futamidő, fix sávos kamatozás, 1 Ft-os alapcímlet;
          a kamat évente kerül jóváírásra.
  Vételár: a névérték 100%-a + a vásárlásig felhalmozott kamat,
           valamint a forgalmazó díja (ha van).

Fizetés: a vételárat a vásárlásnál kell rendezni. WebKincstárnál ehhez
elegendő pénznek kell lennie a pénzszámládon; bankfiókban vagy MÁK irodában
a helyszínen fizetsz. A forgalmazási díj forgalmazónként eltérhet.

Vásárlás:
  WebKincstár: https://webkincstar.allamkincstar.gov.hu/
  Magyar Államkincstár irodái
  Lakossági forgalmazók (bankok)

További információ:
  Nyilvános ajánlattétel (PDF): https://documents.akk.hu/...
  MÁP+ termékoldal: https://www.akk.hu/...
```

A kihirdetéskori értesítésben ezen felül a **kihirdetés időpontja** is
szerepel, hogy lásd, mikor jelent meg a sorozat.

Discordon ugyanez **mezőkre bontott kártyaként** jelenik meg, a fontos
adatokkal és kattintható gombokkal. A Telegram-üzenetben a címkék
félkövérek, alatta szintén gombok vannak.

### Grafikon az értesítésekben

Az eseményértesítésekhez és a `quick` helyzetjelentéshez **PNG grafikon**
csatolódik:

- a MÁP+ sorozatok induláskori **EHM-története**,
- a **MÁP+, FixMÁP, PMÁP és BMÁP** aktuális kamatainak összehasonlítása.

Discordon a kártyán belül, Telegramon külön fotóként jelenik meg. A
grafikon nem kell a működéshez: ha a Pillow csomag nincs telepítve, a
szöveges értesítés akkor is elmegy. Telepítés:

```powershell
pip install pillow
```

vagy a csomagból:

```powershell
pip install ".[charts]"
```

Kikapcsolás a `config.toml`-ban:

```toml
[app]
attach_chart = false
```

![Grafikon az értesítésben](docs/chart-preview.png)

*A Discord/Telegram üzenethez csatolt grafikon mintája.*

## Dashboard (helyben vagy GitHub Pages)

Helyben a `scripts\run_local.bat` vagy a `quick --dashboard --open`
parancs generálja és nyitja meg. A GitHub Pages csak akkor kell, ha
online is el akarod érni.

![MÁP+ dashboard](docs/dashboard-preview.png)

*Minta a dashboardból. A teljes, mindig friss oldal a Pages alatt érhető el.*

A dashboard ugyanezt az adatot mutatja böngészőben:

- aktuális MÁP+ sorozat a legfontosabb adatokkal,
- a következő sorozat és a kezdésig hátralévő idő,
- EHM-grafikon a korábbi sorozatokból,
- korábbi sorozatok táblázata PDF-linkekkel,
- MÁP+ és más lakossági állampapírok összehasonlítása,
- hozamkalkulátor a befektetett összeg alapján,
- letölthető **naptárfájl** (`.ics`) az indulási és zárónapokkal.

![Dashboard – összehasonlítás és hozamkalkulátor](docs/dashboard-calculator.png)

*Az összehasonlító táblázat és a hozamkalkulátor a dashboard alsó részén.*

A dashboard alapból helyben készül el. Ha online is szeretnéd, a
**Dashboard** workflow manuálisan publikálja GitHub Pages artifactként,
nem commitol a repóba. A naptárfájl a dashboardról
tölthető le: `map-plusz.ics`. A Discord és Telegram **Dashboard** gombja
csak akkor jelenik meg, ha az `[app] public_url` be van állítva; a
**Naptárba** gomb szintén ehhez a nyilvános címhez kötődik.

A build és a deploy külön jobban fut, hogy a deploy ne előzhesse meg
saját artifactját. A deploy háromszor próbálkozik; ha mindhárom
sikertelen, a workflow artifact- és Pages-diagnosztikát ír a logba, és
Discord/Telegram hibaértesítést küld a futás linkjével.

A Pages első engedélyezése kézi lépés:

**Settings > Pages > Build and deployment > Source: GitHub Actions**

Ezután a dashboard itt érhető el:

**https://gyuri125.github.io/map-plusz-watcher/**

A GitHub Pages **nyilvános repóhoz ingyenes, időkorlát nélkül**. A
hivatalos soft limitek: 1 GB publikált oldalméret, 100 GB forgalom
havonta és 10 build óránként. Ez a dashboard néhány tíz KB, manuális
vagy napi frissítéssel, tehát messze a limitek alatt van. Nyilvános
repóban a GitHub Actions standard futói is ingyenesek. Privát repóhoz a
Pages csak fizetős GitHub-csomaggal érhető el.

---

## Hogyan működik?

Két független ÁKK-adatforrást használ:

1. **Nyilvános ajánlattételek** (`getPublicOfferings`, `MAPP_T`):
   itt jelenik meg először az új sorozat, jellemzően néhány nappal a
   vásárlási időszak kezdete előtt. Innen jön a név, ISIN, kezdő- és
   zárónap, lejárat, kamatsáv, valamint a PDF-link.
2. **Aktuális lakossági kamatok** (`getRetailInterestExt`, `MÁP Plusz`):
   innen jön a pontosabb kamat/EHM adat, és ez a tartalék forrás, ha az
   ajánlattételi lista átmenetileg késik.

A program **nem feltételezi**, hogy minden hónapban ugyanaznap indul egy
sorozat. Az ÁKK által közzétett tényleges `startPeriod` dátumot használja,
így a változó ütemezésnél is jó.

Kétfázisú értesítés:

- **Kihirdetés:** az ÁKK megjelenteti a következő sorozatot.
- **Indulás:** elérkezik a vásárlási időszak kezdete.

Az automatikus ellenőrzésnél az ismételt értesítéseket a `state.json`
állapotfájl akadályozza meg. GitHub Actions alatt ez az állapot az
**Actions cache-ben** tárolódik, nem commitolódik a repóba. A helyi
`quick` parancs szándékosan minden futáskor elküldi a helyzetjelentést.

> Az ÁKK adatforrása nem dokumentált, nyilvános API. Ha az ÁKK változtat
> rajta, a program hibát jelez a naplóban; ilyenkor a forráskódban a
> végpontot kell frissíteni. Egy ellenőrzés két kisméretű kérést jelent.

---

## GitHub Actions beállítása

A repó: [Gyuri125/map-plusz-watcher](https://github.com/Gyuri125/map-plusz-watcher).
A helyi futtatás az elsődleges. A GitHub Actions workflow-k opcionálisak:
kézzel indíthatók, és alapból nem futnak automatikusan. Ha forkoltad a
repót, a secretöket a saját forkodban állítsd be.

### 1. Secretök beállítása

A GitHubon: **Settings > Secrets and variables > Actions > New repository
secret**.

A `.gitignore` miatt a `config.toml`, `.env`, `state.json` és `logs/` nem
kerül a repóba. A `config.ci.toml` viszont igen, mert abban csak `${...}`
helyőrzők vannak, valódi titkok nincsenek.

| Secret | Kötelező? | Mit tartalmaz? |
|---|---|---|
| `DISCORD_WEBHOOK_URL` | igen, ha a Discord be van kapcsolva | A Discord csatorna webhook URL-je. |
| `TELEGRAM_BOT_TOKEN` | igen, ha a Telegram be van kapcsolva | A @BotFather által adott bot token. |
| `TELEGRAM_CHAT_ID` | igen, ha a Telegram be van kapcsolva | A cél chat/csatorna azonosítója. |

A `config.ci.toml` alapból csak a Discordot használja; a Telegram ott
`enabled = false`. Ha csak Discordot használsz, a `DISCORD_WEBHOOK_URL`
secret elég. Ha a Telegramot is akarod, a `TELEGRAM_BOT_TOKEN` mellett a
`TELEGRAM_CHAT_ID` secret is kell, és a configban állítsd
`enabled = true`-ra.

A GitHub secretök **csak az Actionsben** élnek. A laptopos futtatáshoz a
config melletti `.env` fájl kell; a kettő független. Ha mindkét helyen
használod, ugyanazokat az értékeket tedd be a secretökbe és a `.env`-be is.

### 2. Első futtatás

A GitHubon: **Actions > MÁP+ ellenőrzés > Run workflow**.

Az első futás egy összefoglalót küld a jelenleg kapható és a hamarosan
induló sorozatokról. Ezután már csak akkor küld, ha új sorozat jelenik meg,
vagy egy sorozat vásárolhatóvá válik.

### 3. Futtatás

A workflow a `.github/workflows/map-plusz-check.yml` fájlban van, és
alapból **manuális**: Actions > MÁP+ ellenőrzés > Run workflow.

Ha mégis napi automatikus futást szeretnél, a workflow fájljában van egy
kommentelt `schedule` blokk; azt kell visszakapcsolni. A helyi
`run_local.bat` ettől függetlenül bármikor futtatható.

### 4. Állapot és cache

A workflow a `state.json`-t az Actions cache-ből állítja vissza, majd a
futás végén új cache-be menti. Ez biztosítja, hogy ne küldjön ugyanarról
a sorozatról minden futáskor újra értesítést.

- A cache nem része a repónak, így nem szennyezi a commitokat.
- Ha a cache 7 nap inaktivitás miatt törlődik, a következő futás újra
  „első futásnak” számít, és összefoglalót küld. Ez nem hiba.
- A GitHub Actions cache a default branch-hez tartozik; a scheduled
  workflow is ott fut.

A futás végén a GitHub Actions **Step Summary** is megjelenik a run oldalán:
jelenleg kapható és hamarosan induló sorozatok, valamint az értesítések
összefoglalója.

### 5. Tesztek

A repóban külön workflow futtatja a unit teszteket push és pull request
esetén:

```text
.github/workflows/tests.yml
```

Ez nem küld értesítést, nem kellenek hozzá secretök.

### 6. Dashboard (opcionális GitHub Pages)

A dashboardhoz nem kell secret. A workflow:

```text
.github/workflows/pages.yml
```

A Pages forrást állítsd **GitHub Actions**-ra:

**Settings > Pages > Build and deployment > Source: GitHub Actions**

A workflow naponta egyszer automatikusan frissíti a dashboardot, és az
**Actions > Dashboard > Run workflow** paranccsal kézzel is indíthatod.
Ha nem szeretnéd a napi frissítést, töröld a `schedule` blokkot.
A dashboard a `config.site.toml` fájlt használja, amely nem tartalmaz
titkot, és a generált `site/` mappát artifactként tölti fel.

Helyben ugyanez a `python -m allampapir_ertesito dashboard` paranccsal
vagy a `scripts\run_local.bat`-tal érhető el.

---

## Discord webhook beállítása

1. A Discord szerveren nyisd meg a kívánt csatorna beállításait:
   **Csatorna szerkesztése > Integrációk > Webhookok > Új webhook**.
2. Adj neki nevet (pl. `MÁP+ értesítő`), válaszd ki a csatornát, és
   másold ki a **Webhook URL**-t.
3. GitHubon add hozzá `DISCORD_WEBHOOK_URL` néven secretként.
4. Helyi teszthez a `.env` fájlba:

```dotenv
DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/...
```

A webhook URL **titok**, mert aki ismeri, tud üzenetet küldeni a
csatornára. Ne commitold, ne oszd meg, és ha véletlenül kikerül, töröld
a webhookot a Discordban, majd készíts újat.

A program Discord **embed** formában küldi az értesítést: cím, rövid
leírás, mezők (sorozat, kamat, EHM, vételár, termék), lábléc, valamint
WebKincstár, ajánlattétel, dashboard, naptár és termékoldal gombok.
A PDF-link az embed címére és a gombok közé is kerül.

---

## Telegram bot beállítása

Fontos: ez a Telegram-bot **nem chatbot**. Nem válaszol `/id`, `/is`
vagy más parancsokra, és nem kell folyamatosan futnia. A program csak
üzenetküldésre használja a Telegram Bot API-t. Akkor fog „megjelenni”,
amikor az első üzenetet elküldi a csoportba.

1. Telegramban nyisd meg a **@BotFather** botot.
2. `/newbot`, adj neki nevet és felhasználónevet.
3. Jegyezd fel a kapott **bot tokent**. Ha a token bárhová kikerül,
   a BotFather `/revoke` parancsával generálj újat.
4. Add hozzá a botot a csoporthoz.
5. A csoport `chat_id`-jét a bot update-jeiből olvashatod ki:

```powershell
python -m allampapir_ertesito telegram-chat-id
```

Ha a token még nincs a `.env`-ben, a parancs bekéri (nem jeleníti meg).
A csoport ID általában negatív szám, például `-1001234567890`.

Ha nem talál chatet:

- írj a csoportban valamit, például: `@Papirleso_bot teszt`, majd
  futtasd újra a parancsot;
- vagy a BotFatherban: `/setprivacy` -> `Disable`, majd írj a botnak;
- vagy add hozzá a csoporthoz a `@getidsbot` botot, és olvasd le az ID-t.

6. Írd a `.env` fájlba:

```dotenv
TELEGRAM_BOT_TOKEN=123456:ABC...
TELEGRAM_CHAT_ID=-1001234567890
```

7. Kapcsold be a `config.toml`-ban:

```toml
[notifiers.telegram]
enabled = true
```

Vagy futtasd újra a `python -m allampapir_ertesito setup` parancsot.
Utána tesztelj:

```powershell
python -m allampapir_ertesito test
```

Az üzenetben a fontos címkék félkövérek, alatta WebKincstár,
ajánlattétel, dashboard, naptár és termékoldal gombok jelennek meg.

---

## Helyi egygombos futtatás

Ez a leggyorsabb út, ha csak a saját gépedről szeretnél egy pillantást
és egy Discord-értesítést:

1. `python -m allampapir_ertesito setup` – Discord igen, Telegram nem.
2. Dupla kattintás: `scripts\run_local.bat`

Ez elküldi a helyzetjelentést a Discord webhookra, legenerálja a helyi
dashboardot kalkulátor nélkül, és megnyitja a böngészőben.

Csak a webhookra: `scripts\run_webhook.bat`, vagy közvetlenül:
`python -m allampapir_ertesito quick`.

A `quick` minden futáskor elküldi az aktuális helyzetet, nem használ
duplikációvédelmet. A helyi dashboard a `site/index.html` fájlban jön
létre.

### Csendes, ütemezett futtatás

Ha nem akarsz kattintani, a Windows Feladatütemezővel csendben is
futtatható:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\register_silent_task.ps1 -Time "09:00"
```

A feladat `pythonw.exe`-vel fut, ezért:

- nincs konzolablak,
- nem nyit böngészőt,
- csak akkor küld Discord/Telegram üzenetet, ha van új esemény,
- csendben frissíti a helyi dashboardot (`site/index.html`),
- kalkulátor nélkül generálja a helyi oldalt.

A napi futás tehát nem jelent napi értesítést. A figyelő az alábbi
eseményekről szól, és ugyanarról nem ír kétszer:

- új MÁP+ sorozat kihirdetése (a vásárlás kezdete előtt),
- egy sorozat vásárolhatóvá válása,
- a jelenlegi sorozat utolsó vásárlási napja közeledik
  (`ending_soon_days`, alapból 14 nappal előtte),
- eljött az utolsó vásárlási nap,
- esedékes vásárlási emlékeztető,
- az első futás összefoglalója.

Ha nincs ilyen esemény, a feladat csak csendben frissíti a dashboardot.
A `quick` ezzel szemben kézi parancs: az minden futáskor elküldi az
aktuális helyzetjelentést.

A feladat az aktuális felhasználóhoz jön létre, és jellemzően bejelentkezve
fut. Ha a laptop alszik, a `StartWhenAvailable` a következő ébredéskor
pótolja. Azonnali teszt:

```powershell
Start-ScheduledTask -TaskName "MapPluszNapi"
```

Törlés:

```powershell
Unregister-ScheduledTask -TaskName "MapPluszNapi" -Confirm:$false
```

A teljes dashboardot a feladat nem nyitja meg (az pop-up lenne); ha látni
akarod, nyisd meg kézzel a `site/index.html` fájlt. A telefonos nézethez
a GitHub Pages link vagy a csatolt grafikon szolgál; a csendes task a
szöveges eseményértesítéseket és a PNG grafikont küldi.

## Helyi használat

A GitHub Actions mellett helyben is kipróbálhatod. Klónozd a repót:

```powershell
git clone https://github.com/Gyuri125/map-plusz-watcher.git
cd map-plusz-watcher
```

### 1. Python

Python **3.11 vagy újabb** kell. Ellenőrzés:

```powershell
python --version
```

A grafikonos értesítésekhez opcionális csomag:

```powershell
pip install pillow
```

### 2. Config létrehozása

```powershell
python -m allampapir_ertesito init
```

Ez létrehozza a `config.toml`-t a `config.example.toml` mintából. A
`config.toml` a `.gitignore` miatt nem kerül a repóba.

Gyorsabb út a Discord/Telegram beállításához:

```powershell
python -m allampapir_ertesito setup
```

A varázsló elkéri a webhookot, a bot tokent és a chat_id-t, megírja a
`.env`-et, és bekapcsolja a kiválasztott csatornákat a `config.toml`-ban.
A titkokat nem írja a képernyőre és nem teszi a repóba.

### 3. Titkok `.env` fájlban

```powershell
copy .env.example .env
```

Töltsd ki a `.env`-t. A program a config mellett lévő `.env`-t
automatikusan betölti; a már beállított környezeti változókat nem írja
felül.

### 4. Csatorna bekapcsolása

A `config.toml`-ban kapcsold be a Discordot és/vagy a Telegramot:

```toml
[notifiers.discord]
enabled = true
webhook_url = "${DISCORD_WEBHOOK_URL}"

[notifiers.telegram]
enabled = true
bot_token = "${TELEGRAM_BOT_TOKEN}"
chat_id = "${TELEGRAM_CHAT_ID}"
```

### 5. Teszt és próba

```powershell
python -m allampapir_ertesito test
python -m allampapir_ertesito check --dry-run
python -m allampapir_ertesito check
```

A `--dry-run` nem küld értesítést és nem módosítja az állapotot, csak
kiírja, mi menne ki.

### 6. Opcionális: helyi ütemezés

Ha nem GitHub Actions alatt szeretnéd futtatni, hanem a saját gépeden:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\register_task.ps1 -Time "09:00","15:00"
```

A részletek a szkript fejlécében és a `scripts/` mappában vannak.

### 7. Dashboard helyben

A dashboard helyben is legenerálható:

```powershell
python -m allampapir_ertesito dashboard --config config.site.toml --output site --no-calculator --open
```

A `--no-calculator` elhagyja a hozamkalkulátort, az `--open` pedig
megnyitja a böngészőben. A `site/map-plusz.ics` a naptárfájl. A `site/`
mappa a `.gitignore` miatt nem kerül a repóba.

---

## Beállítások

A teljes, kommentelt minta a [`config.example.toml`](config.example.toml).
A GitHub Actions a [`config.ci.toml`](config.ci.toml) fájlt használja.

Fontosabb `[app]` kulcsok:

| Kulcs | Alapértelmezés | Jelentés |
|---|---|---|
| `first_run_notify` | `true` | Első futáskor küldjön-e összefoglalót. |
| `announce_new_offerings` | `true` | Küldjön-e értesítést kihirdetéskor. |
| `notify_on_start` | `true` | Küldjön-e értesítést az indulás napján. |
| `ending_soon_days` | `14` | Ennyi nappal az utolsó vásárlási nap előtt jelezzen. `0` = kikapcsolva. |
| `attach_chart` | `true` | Csatoljon-e PNG grafikont az értesítésekhez. Pillow kell hozzá. |
| `notify_on_error` | `false` | Küldjön-e hibát, ha mindkét forrás elérhetetlen. |
| `state_file` | `state.json` | Duplikációvédelem állapotfájlja. |
| `log_file` | `logs/allampapir.log` | Naplófájl; üresen hagyva nincs fájlnapló. |
| `timezone` | `Europe/Budapest` | Az indulás/lezárás napjának értelmezése. |
| `lookback_days` | `730` | Visszamenőleges adatlekérés. |
| `announce_horizon_days` | `120` | Ennyi nappal előre jelezze a kihirdetett sorozatokat. |
| `public_url` | `""` | Nyilvános dashboard URL. Ha üres, nincs Dashboard/Naptárba gomb. |

Webhook-only helyi módban hagyd a `public_url` értékét üresen. Ha később
GitHub Pages alá teszed a dashboardot, állítsd be a Pages URL-re.

### Értesítési csatornák

| Csatorna | Config szakasz | Megjegyzés |
|---|---|---|
| Discord | `[notifiers.discord]` | Webhook URL secretből. |
| Telegram | `[notifiers.telegram]` | Bot token + chat_id secretből. |
| ntfy | `[notifiers.ntfy]` | Opcionális mobil push. |
| E-mail | `[notifiers.email]` | SMTP, Gmailnél alkalmazásjelszó. |
| Windows | `[notifiers.windows]` | `pip install winotify`. |
| Webhook | `[notifiers.webhook]` | Általános JSON POST. |
| Konzol | `[notifiers.console]` | Képernyő/napló. |

### Vásárlási/fizetési emlékeztető

Opcionálisan az indulási értesítés után egy nappal emlékeztetőt is küldhet:

```toml
[reminder]
enabled = true
delay_hours = 24
text = "Ne feledd: a MÁP+ megvásárlásához a vételárat is rendezned kell."
```

Az emlékeztető csak akkor ütemeződik, ha egy sorozat indulási értesítése
ténylegesen kiment. Ha a vásárlási időszak a tervezett emlékeztető előtt
lejár, a program kihagyja. A `config.ci.toml`-ban ez alapértelmezésben
ki van kapcsolva.

---

## Hogyan kerüli el az ismételt értesítéseket?

A `state.json` tárolja:

- mely sorozatokról ment már **előzetes** értesítés,
- mely sorozatokról ment már **indulási** értesítés,
- a függő emlékeztetőket.

Ha több nap kimarad, a program a legfrissebb adatokból pótolja az
értesítést, de ugyanarról a sorozatról csak egyszer szól.

GitHub Actions alatt a `state.json` az Actions cache-ben van, nem a
repóban. Ha kézzel törlöd a cache-t, a következő futás újra „első
futásnak” számít, és összefoglalót küld.

> Ne futtasd egyszerre a helyi `watch` módot és a GitHub Actions feladatot.
> A duplikációvédelem a futás végén mentett állapoton alapul, ezért két
> párhuzamos futás még küldhet ugyanarról a sorozatról értesítést.

A kézi `quick` parancs ezzel szemben **minden futáskor** elküldi a
helyzetjelentést, mert az egy szándékos „frissíts most” művelet.

---

## Hibakeresés

### A GitHub Action hibára fut

- Nézd meg az Actions futtatás logját.
- Ha `Konfigurációs hiba` szerepel, valószínűleg hiányzik egy secret:
  `DISCORD_WEBHOOK_URL`, `TELEGRAM_BOT_TOKEN` vagy `TELEGRAM_CHAT_ID`.
- Ha a Discord `401`/`404` hibát ad, a webhook URL hibás vagy törölték.
  Készíts újat, és frissítsd a secretet.
- Ha a Telegram `chat not found` hibát ad, a botot még nem indítottad el,
  vagy rossz a `chat_id`.

### Nincs értesítés

- Futtasd helyben: `python -m allampapir_ertesito test`.
- Nézd meg a naplót: `logs/allampapir.log` (helyi futtatásnál).
- GitHub Actions alatt a log az Actions futtatásban van.
- Az első futás összefoglalót küld; ez nem hiba.

### Az ÁKK adatforrás megváltozott

A program hibát ír a naplóba. Ilyenkor az `akk.py` végpontját vagy a
feldolgozást kell frissíteni. Az ÁKK adatforrása nem dokumentált API,
ezért ez időnként előfordulhat.

### A cache elveszett

Ha a GitHub Actions cache 7 nap inaktivitás után törlődik, a következő
futás első futásként indul, és összefoglalót küld. Utána ismét normalizálódik.

---

## Biztonság

- A `config.toml`, `.env`, `state.json`, `logs/` és a generált `site/`
  a `.gitignore` miatt nem kerül a repóba.
- A `config.ci.toml` és a `config.site.toml` csak helyőrzőket és nyilvános
  beállításokat tartalmaz, valódi titkot nem.
- A dashboard workflow nem használ secretet, és nem commitol a repóba.
- A Discord webhook URL és a Telegram bot token **secret**. Ha bármelyik
  kikerül, azonnal töröld/újítsd meg. Telegramnál a BotFather
  `/revoke` parancsa ad új tokent.
- A program a Discord és Telegram hibákban kitakarja a webhook URL-t,
  illetve a bot tokent, hogy ne kerülhessen a nyilvános action logba.
- A nyilvános repó Action logja nem tartalmazza a kimenő üzenetek teljes
  szövegét, mert a CI-ben a konzol csatorna ki van kapcsolva.

Részletek: [`SECURITY.md`](SECURITY.md).

---

## Korlátok

- Ez nem hivatalos ÁKK-integráció; a nyilvános adatforrás változhat.
- A GitHub Actions ütemezett futása néhány percet késhet.
- A GitHub Actions cache 7 nap inaktivitás után törlődhet; ez legfeljebb
  egy plusz összefoglaló értesítést jelent.
- Ha bekapcsolod a cron ütemezést, a GitHub a **60 napig inaktív**
  repókban automatikusan letilthatja az ütemezett workflow-kat. Ilyenkor
  az Actions oldalon engedélyezd újra, és tölts fel egy apró commitot
  (vagy nyiss egy issue-t/PR-t), hogy a repó ismét aktívnak számítson.
- A dashboard és a naptár helyben is elérhető; a GitHub Pages
  publikáláshoz a Settings > Pages alatt a GitHub Actions forrást kell
  kiválasztani.
- A naptárfájl az aktuális és a már kihirdetett következő sorozatokat
  tartalmazza, a korábbiakat nem.
- A hozamkalkulátor az első évi kamattal számoló becslés, nem teljes
  pénzügyi modell.
- A program nem ad befektetési tanácsot. Vásárlás előtt mindig ellenőrizd
  a hivatalos nyilvános ajánlattételt és a forgalmazó tájékoztatását.

---

## Projekt szerkezete

```text
allampapir_ertesito/
  akk.py            ÁKK API kliens és feldolgozás
  cli.py            parancssori felület
  config.py         TOML beállítások, .env betöltés
  calendar.py       .ics naptárfájl generálás
  dashboard.py      statikus dashboard generálás
  messages.py       magyar értesítésszövegek
  models.py         adatmodellek
  monitor.py        figyelési logika
  setup_wizard.py   interaktív helyi beállítás
  summary.py        GitHub Actions összefoglaló
  state.py          állapot és emlékeztetők
  telegram_util.py  Telegram chat_id felderítés
  util.py           formázás, segédfüggvények
  notifiers/        discord, telegram, ntfy, email, webhook, windows, console
tests/              unittest tesztek
scripts/            helyi futtató szkriptek (run_local.bat, run_webhook.bat,
                    register_silent_task.ps1)
docs/               minta képek és social preview
.github/workflows/  GitHub Actions: ellenőrzés, tesztek, dashboard
config.example.toml helyi beállításminta
config.ci.toml      GitHub Actions beállítás (titkok nélkül)
config.site.toml    dashboard beállítás (titkok nélkül)
.env.example        helyi titkok mintája
site/               generált dashboard (ignored)
```

---

## Tesztek

```powershell
python -m unittest discover -s tests -t . -v
```

A tesztek nem hálózatoznak; hamis adatokkal ellenőrzik a feldolgozást,
a kétfázisú értesítést, a duplikációvédelmet, a Discord/Telegram payloadot,
a `.env` betöltést, a dashboardot, a naptárfájlt, a setup segédfüggvényeit,
a Telegram chat-felderítést, a lejárat előtti figyelmeztetést és az
emlékeztetőt. Jelenleg 64 unittest fut.

A GitHubon a `Tesztek` workflow push és pull request esetén automatikusan
lefut Ubuntu és Windows alatt is.

---

## Licenc

MIT – lásd a [`LICENSE`](LICENSE) fájlt.

---

## Fontos

Ez a program **nem áll kapcsolatban** az Államadósság Kezelő Központtal,
a Magyar Államkincstárral vagy a forgalmazókkal. Az adatok tájékoztató
jellegűek, az ÁKK bármikor változtathat rajtuk. Vásárlás előtt mindig
ellenőrizd a hivatalos nyilvános ajánlattételt és a forgalmazó
tájékoztatását. Ez nem befektetési tanács.

A vételárat a vásárlásnál kell rendezni. WebKincstárnál ehhez elegendő
pénznek kell lennie a pénzszámládon; bankfiókban vagy MÁK irodában a
helyszínen fizetsz. A forgalmazási díj forgalmazónként eltérhet.
