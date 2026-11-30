# Marcel AI anglicky · co zbývá na straně skriptu

Stránka `index.html` v tomhle repozitáři umí od 29. 11. 2026 česky i anglicky.
Tenhle soubor je podklad pro Marcela: co stránka posílá, co od skriptu čeká
a hlavně **které texty se do rozhovoru dostávají ze serveru, ne ze stránky** —
ty přeložit sama neumí.

Společná dohoda, podle které je to postavené, je
`aeternum-clinic/docs/preklad-en.md`. Nic jsem v ní neměnil.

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

Hodnota je vždycky `cs` nebo `en`, nic jiného. Když ji skript ignoruje, nic se
nerozbije; dneska ji ignoruje.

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

Odpovědi beze změny, jen dvě věci navíc a jedna podmínka.

### `advisorAsk` → `r.text`

**Musí přijít v jazyce klienta** (podle pole `lang` v požadavku). Stránka
odpověď nijak nepřekládá, jen ji rozseká na odstavce a vysází po bublinách.

A pořád platí to, co česky: **odstavce oddělené prázdným řádkem**. Bez nich
spadne celá odpověď do jedné bubliny a je na první pohled vidět, že to psal
stroj. Scénář chodí po replikách, odpověď modelu musí taky.

### Nová pole `…En` pro texty, které skládá server

Tohle je ta hlavní věc. Následující texty vznikají na serveru a stránka je
sází doprostřed Marcelových replik. Česky fungují; anglicky by do anglické
věty spadlo české slovo, takže se v angličtině berou z pole se sufixem `En`.
**Dokud ho skript neposílá, stránka je vynechá** a replika se bez nich obejde:
raději kratší věta než „because of onkologické léčby“.

| pole dnes | nové pole | kde se to objeví | co se stane bez něj |
|---|---|---|---|
| `drugWhy` | `drugWhyEn` | kapitola `drug`: „…what comes out for you is **Mounjaro**, *protože…*“ | věta skončí po názvu léku, bez zdůvodnění |
| `blockReason` | `blockReasonEn` | kapitola `blocked`, klient s kontraindikací | nahradí se obecným „a circumstance that may be an obstacle to this therapy“ |
| `pohyb` | `pohybEn` | kapitola `life`, navázání na dotazník | anglicky se dnes necituje vůbec, řekne se jen „How much you move I have from your questionnaire.“ |
| `variants[].desc` | `variants[].descEn` | karta programu, **jen** u programu, který nemá vlastní výčet v `PLAN_FEATS` | prázdný popis |

`drugWhy` a `blockReason` jsou ty dvě, na kterých záleží; zbylé dvě jsou
kosmetika.

### Hotovo 30. 11. 2026

Skript všechna čtyři pole posílá.

- `descEn` měl už dřív, bere se z `PLANS[].descEn`.
- `pohybEn` překládá frekvenci podle nabídky, druh pohybu zůstává tak, jak
  ho klient napsal.
- `blockReasonEn` má slovník `CONTRA_EN` a vlastní tvar pro obě věty o BMI.
  U anglického řádku se bere rovnou ze sloupce.
- `drugWhyEn` se posílá jen u anglického řádku, protože zdůvodnění píše
  stránka screeningu v jazyce klienta a přeložit ho skript neumí. Klient,
  který vyplnil screening česky a konzultaci si přepnul do angličtiny,
  uvidí větu bez zdůvodnění, přesně jak je popsáno výš.

Přibylo navíc páté pole, `conditional` a `conditionalEn`: podmíněná stopka
z e-screeningu. Kapitola o vstupním screeningu kvůli ní má jednu repliku
navíc, která se ukáže jen tomu, koho se týká.

### Co se nepřekládá a přijít má česky

- `variants[].name` — Standard, Premium, Meds-inclusive. Názvy programů
  zůstávají stejné v obou jazycích.
- `drug` — Mounjaro, Wegovy.
- `drugPacks[].dose` — chodí česky jako `2,5 mg`; stránka si v angličtině
  sama přepíše čárku na tečku.
- `examHold.vs` — variabilní symbol. Anglicky se vysvětluje v závorce
  („payment reference (variabilní symbol)“), stejně jako v rezervaci.
- `termsUrl`, `checkoutUrl`, `examHold.url` — adresy.
- čísla a příznaky: `examMinutes`, `examDoctorPart`, `months`, `lose`, `bmi`,
  `height`, `weight`, `target`, `hoursLeft`, `rescheduleHours`, `praha`,
  `pmos`, `sex`, `blocked`, `scenario`.

### Chybové kódy

Beze změny, stránka je jen hlásí jinými slovy:
`advisor_off`, `advisor_locked`, `advisor_expired`, `not_found`,
`slot_taken`, `advisor_limit`.

---

## 3. Co jde ze stránky do dat a v jakém jazyce

Důležité pro sloupce v tabulce a pro follow-up e-maily.

### Vždycky česky, i u anglického klienta

- **`answers`** — všechny odpovědi z nabídek: `rezim`, `expect`, `source`,
  `glp`, `alcohol`, `smoking`, `digestion`, `piti`. Ukládá se české znění
  nabídky, i když klient klikal anglicky; překládá se jen popisek na tlačítku.
  Čte je lékař a jde z nich karta.
- **`variant`** — věta do tabulky, pořád `Standard · 8 měs. · 5970 Kč`.
  Stejně tak `variantData` (klíč, měsíce, cena).
- **`device`** — `mobil`, `tablet`, `počítač`.
- **`stage`**, **`hash`**, **`scenario`** — klíče, ne texty.

Volné odpovědi (`job`, `motivation`, `diet`, `limits`, `pastAttempts`) chodí
tak, jak je klient napsal, tedy u anglického klienta anglicky. S tím se nedá
nic dělat a je to správně.

### V jazyce, kterým rozhovor běžel

- **`log`** — přepis. Co klient viděl na obrazovce, to je v přepisu. U anglického
  klienta tedy anglicky, včetně dvou služebních řádků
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

## 5. Provozní díry, které kód nevyřeší

Anglický klient projde konzultací anglicky, ale pak dostane:

- **informovaný souhlas a návrh smlouvy o zdravotní péči** — česky
- **obchodní podmínky** — česká stránka na Wixu. U odkazu v platební kartě
  je proto poznámka „(in Czech)“
- **žádanku ze Synlabu** — chodí z jejich systému, česky
- **ceník BENU** u medikace — česky

Je to totéž, co hlásí screening a rezervace. Není to věc k opravě v kódu.

---

## 6. České repliky, které potřebují tvoji ruku

Při práci se ukázalo, že commit `5c7ba83` z 26. 11. 2026 omylem smazal souvislý
kus souboru: konec `DEMO`, pomocné funkce (`bmiTarget`, `startDose`, `maPmos`,
`ova`, `sam`), seznam `CHAPTERS`, řádek `const SCRIPT = {` a kapitoly `intro`,
`vas`, `vas2`, `vas3`, `vas4`, `life`, `life2`, `life3`, `lifeEnd`, `howAsk`
a `how`. Stránka se tím rozbila celá a nikdo si toho nevšiml, protože Marcel AI
je vlastností `ADVISOR_OFF` vypnutý.

Blok je vrácený přesně ve znění z commitu `9f2c3c5` (commit
„Vratit scenar, ktery se omylem smazal pri uprave tempa“). Tvoje korektury
z 26. 11., které ten commit měl udělat, se v souboru **nikdy neobjevily**
a dohledat je nejde. Konkrétně:

1. **„čtyři kroky“ v úvodu.** Kapitola `intro`, třetí replika, říká, že cesta
   k terapii má čtyři kroky. Ukazatel nahoře má tři. V commitu stojí, že to
   mělo být opravené na tři a že replika má říkat „nahoře to máte vidět“.
   Anglické znění říká schválně totéž co české, aby se nerozešla; až dopíšeš
   svoje, přeloží se jedna k jedné.
2. **Reakce na vybrané pití.** Klient si na cloně vybere kávu, čaj, vodu nebo
   nic; volba se ukládá do `S.answers.piti`, ale žádná replika na ni
   nereaguje. V commitu to být mělo.
3. **Bulovka v úvodu.** Měla v úvodu zaznít, nezazní.
4. **Nový titul koordinátora.** V kartách programu už „odborný koordinátor“ je,
   v úvodních kapitolách zůstal starší text.
5. **Dlouhé pomlčky.** Vrácený blok je má (`—`), zbytek souboru už ne.
   Nesahal jsem na ně, protože je to tvoje formulace; anglická znění jsou
   psaná bez nich, podle dohody.

### Stav k 30. 11. 2026

1. **Čtyři kroky.** Opraveno na tři, podle ukazatele nahoře i podle
   systémového promptu ve skriptu. Zahájení programu není krok k terapii.
2. **Reakce na vybrané pití.** Zkusila se a Marcel ji 30. 11. 2026 zamítl,
   takže žádná není a replika je zase pryč. Volba se dál ukládá do
   `S.answers.piti` a jde do karty klienta, jen o ní Marcel AI nemluví.
3. **Bulovka v úvodu.** Doplněno. Adresa stála jen v kartě programu
   s léčivem v ceně, takže ji viděl zlomek klientů; úvod teď říká, že
   klinika sídlí v Praze 8 v budově Bulovka Medical and Business Centre,
   a hned k tomu, že péči vedeme po celé republice.
4. **Nový titul koordinátora.** Doplněno. Znění je z commit message
   `5c7ba83`: „odborný koordinátor na redukci hmotnosti a zdravý životní
   styl“. Úvod ho teď říká místo „koordinátora programů péče“.
5. **Dlouhé pomlčky.** Vyřešeno, ve scénáři jich je nula. Třináct replik
   se přepsalo na čárku, dvojtečku nebo otazník.

Zbývá jediná věc, která potřebuje tvoji ruku: reakce na vybrané pití je
moje formulace, ne tvoje. Až ji přepíšeš, pošli mi ji a doplním k ní
anglické znění.
Dvojice drží u sebe v `bi('česky', 'anglicky')`, takže nejde změnit jedno
bez druhého.

---

## 7. Jak se pozná regrese

Česká cesta se musí chovat přesně jako dřív. Ověřeno proti commitu
`af8f773` (stav před překladem): 141 sond — každá kapitola ve čtyřech stavech
výběru programu, FAQ, karty programů, souhlasy, platební karta, držený termín,
popisky kroků, skloňování hodin a měsíců, formát data a obě věty o testech
a protokolu — **nula rozdílů, znak po znaku**. Otisk scénáře `SCENARIO_HASH`
zůstal `598d98b1`, takže se vracejícím klientům nepustí rozdělaná kapitola
znovu.

Zkoušet se to dá lokálně: `.claude/launch.json` v `aeternum-clinic` má
konfiguraci `econsult`, která tenhle adresář servíruje na portu 4313. Na ostrý
backend chodit netřeba, `fetch` na adresu skriptu se dá v konzoli odchytit.
