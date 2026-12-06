# Vygenerované CLAUDE.md mají víc užitečných příkazů než ty psané ručně

‹ Novější Starší ›

30. 11. 2026 Claude Code ![Patrick Zandl](https://avatars.githubusercontent.com/u/996974?v=4)[Patrick Zandl](/autor/patrick-zandl/) [Read in English](https://www.vibecoding.cz/en/generated-claude-md-files-contain-more-useful-commands-than-hand-written-ones/)

Na mých školeních je problematika CLAUDE.md častým zdrojem dotazů. Abych nepředával jen dojmy, ale zkušenost, postavil jsem si kdysi nástroj, který pravidelně scanuje GIT repozitáře a sleduje mi trendy. Pojďme si v tématu udělat pořádek!

Naše akce

   $ tahák

Claude Code cheat sheet — příkazy, hooks, MCP a nastavení na jedné stránce. [Otevřít tahák →](/cheat-sheet/claude-code/)

CLAUDE.md je soubor v kořeni repozitáře, který si Claude Code načte na začátku každé práce. Píšete do něj, jak se projekt sestavuje, jak se testuje, jaké má konvence a co agent nesmí dělat. Jiní agenti (Codex, Cursor, Copilot) čtou obdobný soubor AGENTS.md. Na školeních dostávám pořád stejnou otázku: co tam mám napsat? Na internetu říkali, že se tam musí zdůraznit “nedělej chyby”!

Místo dalšího osobního názoru jsem se rozhodl podívat, co tam píšou ostatní.

**Data.** Základem je databáze 110 000 souborů CLAUDE.md ze stovky tisíc Github repozitářů z období června až listopadu, kterou jsem sestavil scanováním zdrojů. Co sleduji? To, co lidé do souborů píšou a co v nich chybí.

---

## Polovina repozitářů už je mrtvá

**Než začnete věřit statistikám o CLAUDE.md, podívejte se, odkud jsou.** Ze vzorku 3 000 repozitářů jich po čtyřech měsících 45 % nemělo jediný nový commit a dalších 5 % zmizelo nebo se změnilo na soukromé. Zhruba polovina je tedy mrtvá. Asi tolik k životnosti navajbkóděných projektů. Snad jen doufejme, že z těch pěti procent zmizelých repozitářů většina přešla do fáze komerčního úspěchu a tím je majitelé přesunuli na soukromé 😎

Velká část veřejných CLAUDE.md jsou víkendové pokusy. Kdo vám řekne „analyzovali jsme desítky tisíc souborů a lidé dělají tohle“, popisuje hlavně opuštěné projekty. Proto jsem pro hlubší rozbor vybral jen živé projekty: aspoň 10 commitů za poslední tři měsíce. Pro část analýzy ještě přísněji, aspoň 1 000 hvězdiček a pět aktivních autorů. Takových projektů je 2 433. A to jsou taky projekty, kde se vyplatí autorům kontext projektu dobře odladit a nastavit - sami pro sebe si ledasco okecáme…

---

## Agent neví, jak ověřit svou práci

\*\*AI \*\*agent, který změní kód, potřebuje vědět, jak si ověří, že nic nerozbil. Nejrychlejší cesta je spustit testy. Ideálně jen ten jeden test, kterého se změna týká, protože celá sada může běžet desítky minut. Tzn. je dobrý nápad dát do kontextu instrukce, jak je to s testy. Jak?

|  | Příkaz pro testy | Příkaz pro jeden test |
| --- | --- | --- |
| Všechny soubory v kořeni repozitáře | 37 % | 15 % |
| Repozitáře s 1 000+ hvězdičkami | 53 % | 27 % |
| Živé a populární projekty | 55 % | 28 % |

Dvě třetiny souborů agentovi neřeknou, jak spustit testy. U velkých projektů je to lepší, ale pořád zhruba polovina. Část projektů testy vůbec nemá, to je fér přiznat. Jenže agent pak buď spouští celou sadu, nebo neověří nic.

Velké rozdíly jsou mezi jazyky. V Go a Rustu má příkaz pro testy kolem 64 % souborů, v JavaScriptu jen 26 %. Kultura „před commitem spusť testy“ se zjevně přenáší i do pokynů pro agenty.

---

## Vygenerovaný soubor je bohužel lepší než ručně psaný

**Tohle mě překvapilo nejvíc.** Claude Code umí soubor vygenerovat sám příkazem `/init`. Pozná se to podle úvodní věty, kterou do souboru vloží. Čekal bych, že ručně psané soubory budou promyšlenější. Data říkají opak:

|  | Soubory z `/init` | Ručně psané |
| --- | --- | --- |
| Příkaz pro testy | 45 % | 32 % |
| Příkaz pro jeden test | **29 %** | **8 %** |
| Zákazy velkými písmeny (NEVER, MUST…) | 13 % | 22 % |

Ruční soubory mají víc zákazů a víc křiku, ale méně praktických příkazů. Lidé píšou, co je štve („NIKDY nemaž testy!“), a zapomínají na to, co agent potřebuje každou minutu.

Výhrada: hlavička z `/init` v souboru zůstane, i když ho autor později přepíše. Část „vygenerovaných“ souborů jsou tedy vygenerované a ručně vylepšené. I tak z toho plyne praktická rada: nechte si soubor vygenerovat a pak ho upravujte. Psát od nuly se nevyplácí. Zejména, pokud jste začátečník a vlastně nevíte, co do CLAUDE.md napsat…

---

## Soubory rostou, chyby zůstávají

**U 804 souborů, které se mezi červencem a listopadem změnily, jsem porovnal obě verze.** Delších bylo 494, kratších 220. Lidé tedy hlavně přidávají.

Opravují ale málo. Příkaz pro testy přibyl jen v 53 souborech, příkaz pro jeden test v 17. Osobní cesty z autorova počítače (`C:\Users\…`, `/Users/…`), které jinde nefungují a prozrazují uživatelské jméno, zmizely z 16 souborů a do 9 přibyly. Má je přitom zhruba každý šestnáctý soubor.

Za mne je to nejpraktičtější zjištění pro každého, kdo CLAUDE.md používá: soubor se sám nezlepší. Když ho jednou za čas neprojdete s kontrolním seznamem v ruce, bude jen bobtnat. Znám to sám, nedávno jsem koukal do svého velkého projektu na dvacet tisíc řádků CLAUDE.md, kam se zapisovalo každé jednotlivé rozhodnutí. Samozřejmě je to maximálně neefektivní, rozhodnutí se mají psát do souboru bokem!

---

## AGENTS.md vytlačuje CLAUDE.md

**V živých populárních projektech za čtyři měsíce přešlo na AGENTS.md 15 %.** Polovina z nich CLAUDE.md smazala, druhá polovina z něj nechala jediný řádek `@AGENTS.md`, který obsah AGENTS.md vloží. U malých projektů bez hvězdiček to bylo jen kolem 2 %. Částečně tomu asi pomáhá i to, že Claude Code nově importuje AGENTS.md, pokud neexistuje CLAUDE.md.

Důvod je praktický. Velké projekty mají přispěvatele, kteří používají různé agenty, a nikdo nechce udržovat dva soubory se stejným obsahem. Pokud pracujete v týmu, kde někdo používá Claude Code a jiný Cursor nebo Codex, je čas sjednotit pokyny do AGENTS.md. CLAUDE.md pak může obsahovat jen import a věci specifické pro Claude. Dřívější teze, že Claude Code má poněkud jiný harness a tak potřebuje jinou sadu příkazů, je už neudržitelná, moderní modely se s tím nějak vyrovnají.

---

## Paměť agenta zatím žije hlavně na sociálních sítích

**Na X a v blozích se hodně píše o agentech, kteří si vedou paměť, deník chyb a poučení mezi sezeními.** V 2 433 nejlepších živých projektech něco takového používají 4 % projektů. Mechanismus „agent si zapíše, kde se spletl“ má zhruba 1 %. Sám s tím nemám nejlepší zkušenosti, když to nastavíte blbě, tak to píšete do bobtnajícího CLAUDE.md (zmínil jsem výše) nebo do souboru, který nikdo nečte. Paměť je důležitá hlavně pro projekty s více vývojáři, kde je třeba řešit přenos kontextu, pokud vyvíjíte sami, je podle mých zkušeností zlepšení zanedbatelné a nestojí často za tu práci.

**Jak to dělají ti, kterým to funguje?** Ve vzorku jsem našel dva přístupy, které mají v historii repozitáře doložitelné stopy. Projekt claude-desktop-debian (neoficiální balíček Claude Desktop pro Linux) má adresář `docs/learnings/`: jedna stránka na jeden typ problému z ladění. Agent ji má přečíst, než začne pracovat v dané oblasti, a nový záznam přidá, když objeví něco neočividného. Zastaralé záznamy jdou do archivu s hlavičkou, že už neplatí. Od května v adresáři přibylo 17 záznamů v 65 commitech (zdroj: [AGENTS.md projektu](https://github.com/aaddrick/claude-desktop-debian/blob/6ffe35efaf0dbc13058a6f948bf270ce7e60eaa7/AGENTS.md)).

Druhý přístup má Distr (open source platforma pro distribuci softwaru zákazníkům): když uživatel agenta opraví, agent přidá do CLAUDE.md pravidlo. Jenže podle přísných pravidel - pouze pokyn, co dělat a kde, žádný popis systému ani historie. CLAUDE.md se od září změnil ve 29 commitech, většinou o jeden dva řádky uvnitř běžné práce (zdroj: [CLAUDE.md projektu](https://github.com/distr-sh/distr/blob/d110b984411df1fa574f3fbd2186b081500ddf64/CLAUDE.md)). Společné mají oba to, že poznání jdou do sdíleného souboru, který prochází revizí v PR, a že je jasné, co do něj patří a co ne.

Mezi projekty, které samy vyvíjejí AI nástroje, je práce s pamětí agenta dvakrát až třikrát častější než jinde. Velké běžné projekty na to zatím nesáhly. Své znalosti ukládají jinak: do vnořených souborů AGENTS.md v jednotlivých modulech (34 % projektů), do skills (zhruba 20 %) a do odkazů typu „před prací na X si přečtěte dokument Y“.

Podobně je na tom dokumentace. Adresář `docs/` má 72 % nejlepších projektů, ale jen 8 % agentovi ukládá dokumentaci při změně kódu aktualizovat. Dokumentaci agent k dispozici má, jen po něm skoro nikdo nechce, aby ji udržoval. Tomu, jak to řeší těch pár projektů, které to dělají dobře, se budu věnovat v dalším článku.

---

## Co si z toho odnést: pět úprav na půl hodiny

Když dnes otevřete svůj CLAUDE.md, zkontrolujte tohle:

1. **Je tam příkaz pro testy a příkaz pro spuštění jednoho testu?** Má ho jen 15 % souborů, a přitom agentovi šetří nejvíc času.
2. **Nemáte tam cesty ze svého počítače?** Jinde nefungují a prozrazují, jak se jmenujete.
3. **Je každý zákaz velkými písmeny opravdu potřeba?** Co se dá vynutit nastavením oprávnění nebo hooky, nepatří do textu, kde ho agent může přehlédnout. Zeptejte se Claude, zda by tuto instrukci nemohl přepsat do Hooku. U pravidel, co jdou strojově zkontrolovat, to tak je lepší, pravidla na úsudek typu “piš čistě” hookem nepůjdou.
4. **Nemá soubor přes 200 řádků?** Přes tuto hranici je zhruba každý pátý. Rozdělte ho do vnořených souborů podle modulů a moduly volejte jen přes zpětné lomítko, ne přes zavináč. Zpětné lomítko dává možnost agentovi soubor nestahovat, když není třeba, zavináč ho nutí jej stáhnout.
5. **Používá váš tým víc agentů?** Přesuňte obsah do AGENTS.md a v CLAUDE.md nechte import.

A jedno pravidlo navíc, které jsem viděl u nejlépe udržovaných projektů: když agent udělá stejnou chybu podruhé, přidejte pravidlo. Když pravidlo přestane dávat smysl, smažte ho. Soubor, který jen roste, časem nikdo nečte. Ani agent. Jak vyhodnotit, že pravidlo dává smysl?

* Ke každému pravidlu připsat jednou větou proč vzniklo. Když důvod zmizí, je to vidět.
* Pravidlo, které odkazuje na neexistující cestu nebo příkaz, je zastaralé. To jde hledat i automaticky (třeba při každém commitu nebo jednou měsíčně či týdně při hodnocení projektu).
* Po novém modelu pravidlo zkusmo vypnout a dát agentovi úlohu, kde chyboval. Když chybu nezopakuje, pravidlo pryč. To ale obnáší na to včas pamatovat a ukládat si chyby.

---

*Poznámka k datům: Analýza vychází z databáze claude-repo-files (stav červenec 2026), datasetu GHAgentFiles z univerzity v Monsu (licence CC BY 4.0) a z vlastního stažení aktuálního stavu repozitářů 14. listopadu 2026. Znaky souborů (příkazy pro testy, cesty, zákazy) jsem určoval automaticky podle textu a ověřoval ručně na vzorcích, čísla proto berte jako orientační. Pracuje se jen s veřejnými repozitáři, firemní praxe může být jiná. Claude Code i konvence kolem AGENTS.md se mění po týdnech.*