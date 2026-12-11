# Co je GlucoBite a jak do sebe části zapadají

[Rozcestník](../README.md) · [Slovník](slovnik.md) · [Technická příručka](../technika/README.md)

GlucoBite shromažďuje údaje o glykémii, inzulinu, jídle a dalších okolnostech každodenního života. Propojení těchto údajů umožňuje zobrazit průběh dne, odhadnout zbývající aktivní inzulin, připravit návrh dávky a sestavit statistický report. Vždy záleží na tom, zda má systém potřebné údaje, zda patří ke správnému účtu a zda jsou dostatečně čerstvé.

## Jedna aplikace, několik samostatných částí

| Část | Co dělá | Co potřebuje |
|---|---|---|
| Telefon s Androidem | Přehled, deník, zápis událostí, lokální výpočty a upozornění, spojení s perem a některými zdroji glykémie | Nainstalovanou podepsanou aplikaci, účet a oprávnění podle používané funkce |
| Server GlucoBite | Uživatelské účty, synchronizaci, ukládání dat, společné výpočty, integrace a reporty | Vlastní nakonfigurovanou instanci a PostgreSQL |
| Dohledové centrum | Přehled provozu, účtů, datových cest, chyb a modelů pro oprávněného správce | Samostatnou aplikaci a správní přístup |
| Widget Garmin | Zobrazuje vybrané údaje a odesílá dostupná data z hodinek | Podporované zařízení Connect IQ, instalaci widgetu a dokončené párování |
| Informační web | Vysvětluje projekt a jeho veřejný obsah | Samostatný projekt Astro; není zdravotním backendem |
| Studijní web | Starší oddělená webová část pro studii | Vlastní kontext a nasazení; není náhradou uživatelské aplikace |

Přítomnost adresářů iOS, web, Windows, macOS a Linux ve Flutter projektu nedokládá podporované vydání pro tyto platformy. Tato příručka popisuje doloženou cestu Androidu. Rodinné sledování nebo oprávnění pečujícího nelze odvozovat z toho, že server uchovává více účtů. Samostatná hotová cesta pro pečujícího není v této dokumentaci doložena.

## Odkud se berou údaje

Měření může přijít z připojené služby senzoru, z jiného podporovaného zdroje nebo z ručního zápisu. Dávka může být zadána ručně nebo načtena z podporovaného pera. Jídlo může být opakovanou položkou katalogu, záznamem konkrétního jídla či potravinou s nutričními hodnotami. Tyto tři významy se nemají zaměňovat: změna receptu v katalogu není sama o sobě důkaz, že člověk právě jedl.

Údaje z Garminu, Oury a Health Connect doplňují souvislosti. Rozdílné zdroje mohou měřit jinou veličinu, v jiném intervalu a podle odlišné definice. Chybějící záznam spánku neznamená nulový spánek; neodeslaný srdeční tep neznamená nulový tep. Podrobnosti a aktivaci popisují [integrace](../uzivatel/zdravi-a-zdroje.md).

## Co znamenají výpočty

- **IOB** odhaduje z dávky, času a parametrů modelu množství dosud aktivního rychlého inzulinu. Nejde o přímé měření inzulinu v těle.
- **Návrh dávky** vychází ze zadaných jídel, historie a parametrů. Přijetí návrhu zaznamená rozhodnutí; skutečné podání se zaznamenává zvlášť.
- **Statistika** shrnuje vybraná data za období. Nízké pokrytí nebo promíchané zdroje mohou omezit její význam.
- **Upozornění** je podmíněné pravidlem i dostupností telefonu. Jeho absence není potvrzením, že je zdravotní stav v pořádku.

Každý z těchto výstupů má vlastní podmínky dostupnosti. Podrobná pravidla jsou v [medicínské a matematické příručce](../medicina/README.md); nastavení aplikace nepředstavuje univerzální léčebné doporučení.

## První orientace

1. Přečtěte [první spuštění](../uzivatel/prvni-spusteni.md) a dokončete potřebné části průvodce.
2. Na přehledu zkontrolujte zdroj a čas posledního měření, ne pouze velké číslo.
3. Ověřte nastavení inzulinu a per dříve, než začnete hodnotit IOB.
4. Vyzkoušejte [upozornění](../uzivatel/upozorneni.md) a zkontrolujte systémová povolení.
5. Při první práci s jídlem odlište [záznam jídla, návrh a potvrzení](../uzivatel/jidlo-a-navrh.md).

Veřejné zdrojové repo, licence projektu a nové veřejné distribuční kanály nejsou touto dokumentací založeny. Vydání popisuje [samostatná evidence](../zmeny/vydani.md). Vlastní instalace vyžaduje přečíst její současná omezení v [instalační části](../instalace/README.md).

**Platnost a kontrola:** snímek V1; systémový přehled ověřen proti registraci komponent a zdrojům. Skutečný uživatelský průchod a odborné posouzení se sledují odděleně.
