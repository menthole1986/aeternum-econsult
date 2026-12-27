# Marcel AI anglicky · smlouva mezi stránkou a skriptem

Stránka `index.html` v tomhle repozitáři umí od 29. 11. 2026 česky i anglicky.
Tenhle soubor popisuje, co stránka posílá, co od skriptu čeká a co jde do dat
v jakém jazyce.

Původně to byl seznam úkolů pro backend. Skript je mezitím všechny splnil,
takže je to dneska **popis hotového stavu**; co zbývá, je shrnuté v části 8.

Společná dohoda, podle které je to postavené, je
`aeternum-clinic/docs/preklad-en.md`.

Poslední srovnání se skutečností: **27. 12. 2026.**

---

## 1. Co stránka posílá

### Pole `lang` v těle každého POSTu

V `api()` jde `lang` hned za `sid`, stejně jako na screeningu a v rezervaci:

```
{ action: 'econsult', sid: '…', lang: 'en', id: 'SC260920-ABC123' }
```

Posílá se u **všech** akcí, které stránka volá:

| akce | kdy |
|---|---|
| `econsult` | při načtení, vytažení karty klienta |
| `econsultLog` | v milnících rozhovoru (důkazní stopa a záložka) |
| `advisorAsk` | volný dotaz klienta |
| `question` | dotaz, na který model neodpověděl a jde na kliniku |
| `slots` | nabídka termínů vyšetření |
| `hold` | zabrání termínu |

Hodnota je vždycky `cs` nebo `en`, nic jiného.

### Odkazy na rezervaci nesou `lang`

Všechna tři místa, odkud stránka vede do rezervace, přidávají `&lang=<cs|en>`:
`finalScreen` (tlačítko po dokončení), `offPanel` (vypnutý poradce) a
`lockedPanel` (nezaplaceno nebo vypršelo). Formát je stejný jako ze screeningu:

```
https://booking.aeternumclinic.cz/?kind=exam&id=<ID screeningu>&lang=en
```

### Odkud stránka jazyk bere

1. `?lang=en` nebo `?lang=cs` v adrese — **přebíjí všechno ostatní**, protože
   na tuhle stránku se klient dostává odkazem z e-mailu.
2. jazyk ze serverové zálohy (`D.state.lang`), tedy ten, kterým klient mluvil
   na jiném zařízení.
3. uložená volba v tomhle prohlížeči (`S.lang` ve stávajícím
   `CFG.storageKey`, žádný nový klíč v localStorage).
4. jinak `cs`. Z prohlížeče ani z IP adresy se jazyk neodvozuje nikdy.

---

## 2. Co stránka čeká od skriptu

### `advisorAsk` → `r.text`

**Musí přijít v jazyce klienta** (podle pole `lang` v požadavku). Stránka
odpověď nijak nepřekládá, jen ji rozseká na odstavce a vysází po bublinách.

A pořád platí to, co česky: **odstavce oddělené prázdným řádkem**. Bez nich
spadne celá odpověď do jedné bubliny a je na první pohled vidět, že to psal
stroj. Scénář chodí po replikách, odpověď modelu musí taky.

### Pole `…En` pro texty, které skládá server

Tyhle texty vznikají na serveru a stránka je sází doprostřed Marcelových
replik. Česky chodí v `D.<klíč>`, anglicky v `D.<klíč>En`. Když anglické pole
nedorazí, **stránka text vynechá** a replika se bez něj obejde: raději kratší
věta než „because of onkologické léčby“.

| pole | anglické pole | kde se to objeví | co se stane bez něj |
|---|---|---|---|
| `drugWhy` | `drugWhyEn` | kapitola `drug`: „…what comes out for you is **Mounjaro**, *protože…*“ | věta skončí po názvu léku, bez zdůvodnění |
| `blockReason` | `blockReasonEn` | kapitola `blocked`, klient s kontraindikací | nahradí se obecným „a circumstance that may be an obstacle to this therapy“ |
| `conditional` | `conditionalEn` | podmíněná stopka z e-screeningu, replika navíc v kapitole o screeningu | replika se neukáže |
| `pohyb` | `pohybEn` | kapitola `life`, navázání na dotazník | anglicky se necituje, řekne se jen „How much you move I have from your questionnaire.“ |
| `variants[].desc` | `variants[].descEn` | karta programu, **jen** u programu bez vlastního výčtu v `PLAN_FEATS` | prázdný popis |

**Skript všechna tahle pole posílá od 30. 11. 2026.** Jak:

- `descEn` bere z `PLANS[].descEn`.
- `pohybEn` překládá frekvenci podle nabídky, druh pohybu zůstává tak, jak ho
  klient napsal.
- `blockReasonEn` má slovník `CONTRA_EN` a vlastní tvar pro obě věty o BMI.
  U anglického řádku se bere rovnou ze sloupce.
- `drugWhyEn` se posílá **jen u anglického řádku**, protože zdůvodnění píše
  stránka screeningu v jazyce klienta a přeložit ho skript neumí. Klient,
  který vyplnil screening česky a konzultaci si přepnul do angličtiny, uvidí
  větu bez zdůvodnění, přesně jak je popsáno v tabulce.

### Odkaz na obchodní podmínky

`termsUrl` chodí ze skriptu už podle jazyka řádku (`termsUrl_(rowLang_(d))`).
Stránka má zálohu pro oba jazyky, `CFG.termsUrl` a `CFG.termsUrlEn`, a sáhne
po ní, jen když server nic nepošle.

Jedna past: server vybírá podle **jazyka řádku**, ne podle `lang` v požadavku,
a `D.termsUrl` se tahá jednou při načtení. Klient s českým řádkem, který si
konzultaci přepne do angličtiny, dostane v platební kartě odkaz na české
podmínky. Je to okrajové a stránka s tím sama nic nenadělá; kdyby to vadilo,
nejlevnější oprava je poslat do stránky obě adresy (`termsUrl` i `termsUrlEn`)
a nechat výběr na ní.

### Co se nepřekládá a přijít má česky

- `variants[].name` — Essential, Standard, Premium, Meds-inclusive. Názvy
  programů zůstávají stejné v obou jazycích.
- `drug` — Mounjaro, Wegovy.
- `drugPacks[].dose` — chodí česky jako `2,5 mg`; stránka si v angličtině sama
  přepíše čárku na tečku.
- `examHold.vs` — variabilní symbol. Anglicky se vysvětluje v závorce
  („payment reference (variabilní symbol)“), stejně jako v rezervaci.
- `checkoutUrl`, `examHold.url` — adresy.
- čísla a příznaky: `examMinutes`, `examDoctorPart`, `months`, `lose`, `bmi`,
  `height`, `weight`, `target`, `hoursLeft`, `rescheduleHours`, `praha`,
  `pmos`, `sex`, `blocked`, `scenario`.

### Chybové kódy

Stránka hlásí vlastními slovy v obou jazycích: `advisor_off`,
`advisor_locked`, `advisor_expired`, `not_found`, `slot_taken`,
`advisor_limit`, a u formuláře pro laboratoř `checksum`, `dob`, `rc_invalid`,
`rc_dob`, `bad_address`.

Dva novější kódy ze 7. 12. (`consult_first` a `consult_human`, povinná
konzultace pod BMI 25) stránka **nezná**. Patří druhým dvěma webům:
`consult_human` padá při nákupu AI konzultace, `consult_first` při rezervaci
vyšetření bez zaplacené konzultace, a klient Marcela AI zaplacenou konzultaci
z definice má. Kdyby přesto někdy dorazily, klient uvidí obecné „Termín se mi
nepodařilo zabrat“ a zavolá; nic se neztratí, jen to nebude moc nápomocné.

---

## 3. Co jde ze stránky do dat a v jakém jazyce

### Vždycky česky, i u anglického klienta

- **`answers`** — odpovědi z nabídek: `rezim`, `expect`, `source`, `glp`,
  `alcohol`, `smoking`, `digestion`, `piti`. Ukládá se české znění nabídky,
  i když klient klikal anglicky; překládá se jen popisek na tlačítku.
  Čte je lékař a jde z nich karta.
- **`variant`** — věta do tabulky, pořád `Standard · 8 měs. · 5970 Kč`.
  Stejně tak `variantData` (klíč, měsíce, cena).
- **`device`** — `mobil`, `tablet`, `počítač`.
- **`stage`**, **`hash`**, **`scenario`** — klíče, ne texty.

Volné odpovědi (`job`, `motivation`, `diet`, `limits`, `pastAttempts`) chodí
tak, jak je klient napsal, tedy u anglického klienta anglicky. S tím se nedá
nic dělat a je to správně.

### V jazyce, kterým rozhovor běžel

- **`log`** — přepis. Co klient viděl na obrazovce, to je v přepisu. U
  anglického klienta tedy anglicky, včetně dvou služebních řádků
  („Chose the Standard programme · …“, „Chose the appointment on …“).
- **`consents[].text`** — znění souhlasu tak, jak ho klient odklikl. Do důkazní
  stopy patří přesně ta věta, kterou měl na obrazovce, ne její překlad.
  Kdyby to mělo být jinak, je to věc pro právníka, ne pro kód.

### Sloupec `Jazyk`

Plň ho z pole `lang`, ne z obsahu ostatních sloupců. Stejně jako u screeningu
a rezervace.

---

## 4. Přepnutí jazyka uprostřed rozhovoru

Přepnout jde kdykoli. Překreslí se obrazovka, popisky, otevřený formulář
i nabídka a **nic se nesmaže**: odpovědi, zaškrtnutá políčka i rozepsaný text
v poli zůstanou.

**Repliky, které už padly, zůstávají v jazyce, ve kterém padly.** Není to
opomenutí, je to rozhodnutí: přepis je důkazní stopa a u souhlasů a cen do něj
patří přesně to, co klient viděl. Přeložit ho zpětně by znamenalo přepsat
důkaz. Od přepnutí dál mluví Marcel novým jazykem.

Klient, který přijde s `?lang=en` nebo si přepne hned na úvodní cloně, projde
celou konzultaci anglicky a žádnou českou větu nepotká.

---

## 5. Co anglický klient pořád dostane česky

- **žádanku ze Synlabu** — chodí z jejich systému, česky. Kód s tím nic
  nenadělá.
- **ceník léků BENU** — česká stránka.
- **informovaný souhlas a smlouvu o zdravotní péči** — skript **anglické
  šablony umí** (`TPL_CONSENT_EN_ID`, `TPL_CONTRACT_EN_ID`,
  `TPL_CONTRACT_WEGOVY_EN_ID`). Jestli jsou nahrané, vypíše funkce `stav()`
  řádkem „Šablony dokumentů“. Když u některé stojí „anglicky CHYBÍ“, dostane
  anglický klient český dokument.

**Vyřešeno 1. 12. 2026:** obchodní podmínky mají anglickou verzi na vlastní
adrese (`/terms-and-conditions`). Popisek odkazu v platební kartě proto od
27. 12. už netvrdí „(in Czech)“.

---

## 6. České repliky, které čekaly na Marcela — hotovo

Commit `5c7ba83` z 26. 11. 2026 měl upravit úvod, ale při editaci smazal
souvislý kus souboru: konec `DEMO`, pomocné funkce, seznam `CHAPTERS`, řádek
`const SCRIPT = {` a jedenáct kapitol. Stránka se tím rozbila celá. Vrácena
v commitu `af8f773` ve znění z `9f2c3c5`.

Pět korektur, které ten commit měl udělat a které se ztratily, je od té doby
dopsaných:

1. **Čtyři kroky** → opraveno na tři, podle ukazatele nahoře i podle
   systémového promptu. Zahájení programu není krok k terapii.
2. **Reakce na vybrané pití** → zkusila se a Marcel ji 30. 11. zamítl. Volba
   se dál ukládá do `S.answers.piti` a jde do karty, jen o ní Marcel AI
   nemluví.
3. **Bulovka v úvodu** → doplněno, i s větou, že péči vedeme po celé
   republice.
4. **Titul koordinátora** → srovnáno.
5. **Dlouhé pomlčky** → vyřešené.

---

## 7. Jak se pozná regrese

**Historický základ.** Při překladu se česká cesta porovnala proti commitu
`af8f773`, tedy stavu těsně před ním: 141 sond, nula rozdílů, znak po znaku.
Od té doby se scénář hodně změnil (dnes 32 kapitol, 17 odpovědí FAQ, 80 textů
rozhraní, 411 dvojic `bi()`), takže ten konkrétní výsledek už znovu
nereprodukuješ. `SCENARIO_HASH` je dnes `0e65c75f`.

**Co se dá zkoušet dál.** Lokálně: `.claude/launch.json` v `aeternum-clinic`
má konfiguraci `econsult`, která tenhle adresář servíruje na portu 4313. Na
ostrý backend chodit netřeba, `fetch` na adresu skriptu se dá v konzoli
odchytit a odpovědět mu podvrženými daty.

Při kontrole 27. 12. 2026 prošly obě jazykové verze od úvodní clony až
k výběru termínu. Ceny sedí na obou stranách: screening 2 970 Kč / CZK 2,970,
programy 3 970 / 5 970 / 9 970 / 13 970, balení 5 890 a 6 890, concierge
7 900 plus 35 Kč za kilometr, infuze 4 970 měsíčně, vyšší dávka u
Meds-inclusive 17 970, vyšetření 40 minut. Anglicky `CZK 2,970`, česky
`2 970 Kč`, nikde se to nekříží.

Jediná čeština, která v anglické verzi zbývá, je **povinná**: vysvětlení
„Czech personal identification number (rodné číslo)“ a adresa lékárny
(Chlumčanského, BENU, Bulovka). Obojí podle dohody.

---

## 8. Co zbývá

Nic, co by blokovalo provoz. Dvě drobnosti k rozhodnutí:

1. **Anglické šablony souhlasu a smlouvy** — ověřit funkcí `stav()`, že jsou
   nahrané ve vlastnostech skriptu. Viz část 5.
2. **`termsUrl` podle jazyka řádku, ne podle přepnutí** — okrajová past
   popsaná v části 2. Oprava je na straně skriptu: poslat obě adresy.

---

## Dodatek: kde je vypínač Marcela AI

Sem to nepatří tematicky, ale hledá se to špatně, tak ať je to zapsané.

`ADVISOR_OFF` **není řádek v kódu**, je to **vlastnost skriptu**: v editoru
Apps Scriptu Nastavení projektu → Vlastnosti skriptu. Kód se jí jen ptá:

```
function advisorOff_() { return String(prop_('ADVISOR_OFF') || '').trim() === '1'; }
```

Zapnutý je, jen když se hodnota rovná přesně `1`. **Vypíná se smazáním té
vlastnosti.** Hlídá se na dvou místech: `holdAdvisor_` novou konzultaci
nikomu neprodá a `econsult_` nepustí dovnitř ani toho, kdo si ji koupil dřív.

**Normální stav je, že ta vlastnost ve Vlastnostech skriptu vůbec není.**
Existuje jen tehdy, když konzultaci někdo schválně zavře, a po otevření se
zase maže. Když ji tam nevidíš, nic se neztratilo: znamená to, že Marcel AI
běží. Výpis „ADVISOR_OFF: vypnuto“ čti jako „vypínač je vypnutý“, tedy
konzultace je povolená, ne naopak.

Vedle toho je `ADVISOR_ONLY`: seznam ID screeningů, kterým se konzultace
otevře, i když je pro ostatní zavřená.

Co je zrovna nastavené, vypíše funkce **`stavMarcelaAI()`** — projde serverovou
stranu a řekne, co ještě brání spuštění. Funkce `stav()` to hlásí taky, ale
pozor: ptá se jen `prop_('ADVISOR_OFF') ? …`, takže libovolná neprázdná
hodnota (třeba `0`) se jí jeví jako „vypnutý“, zatímco `advisorOff_()` by
konzultaci pustil. Když si ty dvě funkce odporují, platí `stavMarcelaAI()`.
