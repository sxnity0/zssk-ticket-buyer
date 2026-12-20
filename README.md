# ZSSK Ticket Buyer

Nakúp si **lístky za 0 € na viac dní naraz** priamo z telefónu. Aplikácia beží v Termuxe na Androide. V prehliadači nastavíš trasu, odchody a dátumy, potom jedným potvrdením spustíš nákup. ZSSK ti vystavené lístky pošle e-mailom.

[Inštalácia](#inštalácia) · [Prvá cesta](#prvá-cesta) · [Test a nákup](#test-a-nákup) · [Prerušený nákup](#prerušený-nákup) · [Aktualizácia](#aktualizácia) · [Riešenie problémov](#riešenie-problémov)

## Pre koho je aplikácia

- **Jeden žiak alebo študent** s platným nárokom na 100 % zľavu ZSSK. Formulár podporuje vekové kategórie 16 – 17 a 18 – 25 rokov.
- **Priamy spoj v jednom smere** s presným časom odchodu. Na každý deň v týždni si môžeš nastaviť jeden čas.
- **Iba lístky za 0 € v druhej triede.** Ak sa spoj nedá jednoznačne určiť, ponuka je vypredaná alebo cena nesedí, aplikácia sa zastaví. Iný odchod nevyberie.

Ide o neoficiálny projekt. Aplikácia ovláda [predajný web ZSSK](https://predaj.zssk.sk/search) cez prehliadač Chromium. Zmeny na webe môžu ovplyvniť jej fungovanie.

## Inštalácia

Na telefóne potrebuješ [Termux](https://termux.dev/), internet a voľné miesto na Debian a Chromium. V Termuxe spusti tieto príkazy. Prvá inštalácia môže trvať niekoľko minút.

```bash
cd ~
pkg update -y
pkg install -y git
git clone https://github.com/sxnity0/zssk-ticket-buyer.git
cd zssk-ticket-buyer
bash setup.sh
zssk
```

Príkaz `zssk` otvorí stránku v prehliadači a automaticky ťa prihlási. Pri ďalšom spustení už stačí zadať `zssk` z ľubovoľného priečinka v Termuxe.

**Termux nechaj počas nákupu bežať.** Tlačidlom **Zastaviť** ukončíš aktuálny test alebo nákup. Celú službu ukončíš v Termuxe cez `Ctrl+C`.

## Prvá cesta

1. **Údaje cestujúceho** — vyplň meno, priezvisko, e-mail, vekovú kategóriu a číslo zľavy ZSSK. Môže sa líšiť od čísla ISIC. Stlač **Uložiť údaje**.
2. **Odkiaľ** a **Kam** — vyber stanice a stlač **Uložiť trasu**. Ak stanica v zozname chýba, napíš jej presný názov podľa ZSSK.
3. **Upraviť dni a časy** — zapni dni, keď cestuješ, nastav odchody podľa cestovného poriadku a stlač **Uložiť rozpis**.
4. **Vyber dni nákupu** — v kalendári ťukni na prvý a posledný deň. Oba sa počítajú. Vybrať môžeš najviac rok. Ak chceš jediný deň, ťukni naň dvakrát.

### Príklad týždňa s jedným voľným dňom

Pri predvolenej trase **Poprad-Tatry → Liptovský Mikuláš** vyber v kalendári celý budúci týždeň. Do poľa **Vynechať dátumy** zadaj dátum stredy vo formáte `RRRR-MM-DD` a stlač **Uložiť údaje**. Pri predvolenom rozpise a prázdnej histórii uvidíš štyri čakajúce cesty.

| Deň | Plánovaný odchod |
| --- | --- |
| Pondelok, utorok | 14:35 |
| Streda | Vynechaný dátum |
| Štvrtok, piatok | 13:35 |
| Sobota, nedeľa | Vypnuté v rozpise |

Ak vynechávaš viac dní, oddeľ ich čiarkou, napríklad `2027-01-13, 2027-01-15`.

## Test a nákup

> [!IMPORTANT]
> Oba režimy odosielajú údaje cestujúceho na web ZSSK a automaticky potvrdzujú obchodné podmienky. **Test bez nákupu** sa zastaví pred posledným kliknutím na platbu. **Kúpiť vybraný rozsah** vystaví skutočné lístky.

### Test bez nákupu

1. Skontroluj dátum a čas pri tlačidle **Test bez nákupu**. Test prehľadá 31 kalendárnych dní od dátumu **dnes + 7 dní**. Vyberie prvý odchod podľa rozpisu, ktorý si nevynechal a ktorý ešte nemáš v histórii. Môže byť aj mimo rozsahu v kalendári.
2. Spusti test. Aplikácia v súhrne overí stanice, dátum, čas odchodu, údaje cestujúceho a nulovú cenu.
3. Keď sa zobrazí **Test prešiel**, otvor **Zobraziť ZSSK** a pozri si súhrn. Potom stlač **Zastaviť**, aby sa sprístupnil nákup.

### Kúpiť vybraný rozsah

Pred potvrdením skontroluj trasu, dátumy a počet čakajúcich lístkov. Aplikácia postupne spracuje budúce odchody a pri každom počká na potvrdenie vystavenia od ZSSK.

**História rozlišuje trasu, dátum a čas odchodu.** Potvrdené cesty preskočí. Lístky kúpené inde nepozná, preto ich dátumy vopred pridaj do poľa **Vynechať dátumy**.

## Prerušený nákup

Ak sa nákup zastaví, cez **Zobraziť ZSSK** skontroluj posledný krok a stlač **Zastaviť**. Pri stave **Overiť** najprv skontroluj e-mail aj objednávky ZSSK. V časti **Dokonči overenie** vyber výsledok pre danú cestu.

| Čo si zistil | Ako pokračovať |
| --- | --- |
| ZSSK potvrdila vystavenie lístka | Vyber **Lístok už mám**. Číslo objednávky je nepovinné. |
| Overil si, že lístok nebol vystavený | Vyber **Overil som: lístok nemám**. Cesta sa znova zaradí medzi čakajúce. |
| Výsledok stále nie je jasný | Nechaj záznam otvorený, aby si neriskoval duplicitný nákup. |

Kým zostáva aspoň jeden nevyriešený záznam, aplikácia zablokuje ďalší test aj nákup.

## Aktualizácia

Po dokončení nákupu spusti v ďalšom okne Termuxu tieto príkazy.

```bash
cd ~/zssk-ticket-buyer
git pull --ff-only
bash setup.sh
zssk restart
```

Pri prechode zo staršej ZIP verzie použi postup z [inštalácie](#inštalácia). Ak už máš kontajner `zssk-mobile`, konfigurácia aj história v ňom zostanú. Skript `setup.sh` nasmeruje príkaz `zssk` na nový priečinok.

## Riešenie problémov

| Problém | Postup |
| --- | --- |
| Stránka sa neotvorila alebo žiada PIN | V ďalšom okne Termuxu zadaj `zssk`. Prípadne otvor [127.0.0.1:8765](http://127.0.0.1:8765) a zadaj aktuálny PIN z Termuxu. |
| Vpravo hore svieti **Odpojené** | Skontroluj, či služba v Termuxe beží. Indikátor sleduje spojenie prehliadača s lokálnou službou. |
| Port je obsadený | Po skončení nákupu zadaj `zssk restart`. Ak stará služba stále beží, ukonči ju cez `Ctrl+C` v pôvodnom okne. |
| Aplikácia nenašla spoj | Porovnaj presné názvy staníc a čas odchodu s cestovným poriadkom ZSSK. Skontroluj, či ide o priamy spoj. |

Ak sa po stlačení **Zobraziť ZSSK** neukáže prehliadač, v ďalšom okne Termuxu vypíš posledných 60 riadkov záznamu.

```bash
proot-distro login zssk-mobile --no-sysvipc -- \
  tail -n 60 /root/.local/share/zssk-helper/display.log
```

## Súkromie a nastavenia

Ovládacia stránka počúva na `127.0.0.1`. Aplikácia ukladá údaje do priečinka `/root/.local/share/zssk-helper/` v kontajneri `zssk-mobile`.

- `config.json` obsahuje osobné údaje, trasu, rozpis a vynechané dátumy.
- `history.json` obsahuje záznamy o nákupoch vrátane ciest, ktoré čakajú na overenie.

**Nezverejňuj tieto súbory, PIN, prihlasovací odkaz ani logy.**

Farebným kruhom vľavo hore zmeníš farbu stránky. Prehliadač si výber zapamätá aj pre prihlasovaciu obrazovku.

## Pre vývojárov

[setup.sh](setup.sh) vytvorí príkaz `zssk` a pri prvej inštalácii zavolá [install.sh](install.sh). Službu spúšťa [start.sh](start.sh). Lokálne rozhranie obsluhuje [mobile.py](mobile.py) cez Flask, nákup riadi [zssk.py](zssk.py) cez Playwright. Šablóny a štýly sú v [templates/](templates/) a [static/](static/).

### Lokálne testy

V koreňovom priečinku projektu použi Linux alebo WSL s Pythonom 3.10+ a podporou `venv`. Projekt používa unixový modul `fcntl`.

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m unittest discover -s tests
for script in setup.sh install.sh start.sh; do
  bash -n "$script" || break
done
```

[Jednotkové testy](tests/) používajú simulované údaje. Nekontaktujú ZSSK ani nekupujú lístky. Správanie na telefóne overíš cez **Test bez nákupu**.
