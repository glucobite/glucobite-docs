# Místní hodinová okna reportu

Modul klasifikuje již předanou místní hodinu nebo začátek epizody. Nečte profil, DB nebo aktuální čas a neurčuje vznik CGM epizody; ten zůstává v samostatném modulu cgm_epizody.

## Okna a hranice

| Klíč | Od včetně | Do bez |
|---|---:|---:|
| `noc` |0|6|
| `rano` |6|12|
| `odpoledne` |12|18|
| `vecer` |18|22|
| `pozdni_vecer` |22|24|

`DEN_BEZ_POZDNIHO_VECERA` je 6–22 a nezahrnuje oddělený pozdní večer. `v_okne` běžné okno od<do vyhodnotí jako od<=hodina<do. V opačné větvi použije hodina>=od OR hodina<do,což podporuje přechod přes půlnoc. Stejná větev se použije také při od==do: pro běžné porovnatelné hodiny vznikne celé okno,nikoli prázdné. Helper neprovádí modulo 24 ani validaci hodin a mezí.

`je_noc` používá 0–6, `je_pozdni_vecer` 22–24. `okno_hodiny` vrací jen jejich dva klíče nebo None; nemá pětiblokový výstup a None samo neověřuje platnost vstupu. `blok_dne` projde tabulku a vrátí první vyhovující klíč; při žádné shodě zvedá ValueError. Jeho vlastní přímý vnější aktivní caller nebyl v prohledaném backendu doložen. Report používá tabulku přímo pro seznam bloků. Stejnojmenný `services.isf_service.blok_dne(datetime,tz)` je samostatná funkce; nepatří mezi nové callery této hodinové funkce.

## Epizoda a poznámka přes půlnoc

`okno_epizody` používá výhradně `zacatek_local.hour`. Konec nemění přiřazení do okna a funkce epizodu nerozděluje. `pres_pulnoc` je pouze bool výrazu: konec existuje a jeho `.date()` je větší než datum začátku. Nejde o rozdíl okamžiků,ověření pořadí nebo počítání skutečných půlnocí.

Staticky odvozené příklady: začátek 23:50 a konec příští den 00:30 patří do pozdního večera s true poznámkou; začátek 01:00 a konec tentýž den 02:00 patří do noci bez poznámky. Konec None dává false. Také dřívější datum konce dává false,aniž helper vyvolá vlastní chronologickou chybu. Žádný z těchto příkladů nebyl při tvorbě dokumentace vykonán jako nový test.

## Kdo připravuje místní čas

Reportové převody hypo,L2 a TAR epizod volají `to_local` pro oba konce. Reportový `to_local` čte contextvar pásma; None vrací beze změny a naive timestamp označí jako UTC před převodem. To je konkrétní politika reportového helperu,nikoli obecná vlastnost `denni_okna` nebo všech časových utilit aplikace.

`activity_glucose_service._is_nocturnal` má naopak volitelný adaptér. Při at=None vrátí false. Pokud převod dostane,použije ho,jinak vezme původní at a jeho hour. Samotné `je_noc` správné pásmo nedoplní. Hodinové bloky tak nelze popsat jako nezávislé zajištění pacientovy časové zóny.

Vybrané reportové callery používají `v_okne` pro výběr vážených bloků,řádků a startovních hodin již vytvořených epizod. `_calc_night_safety` a večerní vzorec mají další samostatné podmínky. Hodinový helper nepočítá procenta CGM,délku epizody,ISF nebo příčinný účinek inzulinu. Zařazení opakované hodiny během DST samo nevyhodnocuje uplynulý čas nebo fold.

Stávající `CALC-REPORT-NIGHT-WINDOW` a samostatný starší noční vzorec zůstávají oddělenými pravidly. Nové helpery jejich dosavadní důkazy nemění.


## Stav ověření

[Individuální reference](../reference/backend/denni-okna.md). Celý vlastní zdroj a všechny jeho individuální významy prošly zdrojovým čtením a jeho nezávislou kontrolou 24.10.2026. Jde o zdrojový rozbor; v tomto bloku se nespouštěla aplikace, konfigurace, DB/SQL, HTTP ani testy. Dřívější výsledky zůstaly zachované. Skutečné nasazení, telefonní průchod a klinické schválení se tím nedokládají.
