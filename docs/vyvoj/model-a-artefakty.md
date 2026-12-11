# Výzkumné artefakty Modelu A: trénink a průběžný report

[Vývoj](README.md) · [Registry a načtení modelu](../technika/model-a.md) · [Význam M4 metrik](../medicina/model-a-hodnoceni.md)

Vlastník: výzkum modelů. Platnost: [snímek V1](../zmeny/vydani.md). Dva níže uvedené nástroje jsou oddělené od API. Příkazy jsou určeny oprávněnému správci v odděleném výzkumném prostředí se syntetickými nebo řádně oprávněnými daty. Dokumentační běh neprovedl trénink, neotevřel soukromý shadow export a nezměnil registry aplikace.

## Staging nového modelového balíku

`backend/scripts/train_model_a_bundle.py` vyžaduje Python prostředí výzkumných závislostí včetně NumPy a LightGBM, data AZT1D a konkrétní M2/M3 reporty. Běžné serverové serving závislosti se nesmějí automaticky zaměnit s úplným výzkumným prostředím.

| Přepínač | Povinnost a význam |
|---|---|
| `--data-root` | Povinná cesta k datům; očekává `azt1d-v1-tabular` a `downloads/azt1d-v1.zip`. |
| `--registry-root` | Povinný vlastní výstupní kořen stagingu, nikoli automaticky aktivní registr serveru. |
| `--model-id` | Povinná nová identita immutable balíku; validace je v registru. |
| `--trained-at` | Povinný výslovný text času pro provenienci; parser jen označuje očekávaný ISO tvar v nápovědě, sám jej časově nevaliduje. |
| `--expected-m3-manifest-content-sha256` | Povinná očekávaná hodnota pole provenience M3. |
| `--m3-report` | Volitelné, jinak projektový `M3-HYPO-GENERALIZACE-DEV-VYSTUP.json`. |
| `--m2-report` | Volitelné, jinak projektový `PUBLIC-DATA-M1M2-VYSTUP.json`. |

Nástroj porovná očekávanou hodnotu s prvním dostupným polem M3: `recalibration_manifest_sha256`, náhradně `development_manifest_sha256`, náhradně `m3_split_manifest_sha256`. Potom načte M2, AZT1D, sestaví vzorky a nové populační rozdělení. Tréninková množina je sjednocení train a validation ID napříč vývojovými foldy; musí být disjunktní s holdout ID. Vývojové validation body jsou zde záměrně součástí konečného tréninku, nikoli nezávislým testem tohoto konečného balíku.

Po vyloučení vzorků bez úplného příznakového vektoru vyžaduje alespoň 100 přísných tréninkových vzorků. Natrénuje bodový model s `LIGHTGBM_PARAMS` a kvantilové modely podle `QUANTILES`. Trénink ukládá i kvantil 0,50; lehký serving používá šest krajních kvantilů pro intervaly a tento prostřední soubor nenačítá.

Je-li přítomen `final_development_recalibration_profile`, musí jeho příslušný vývojový verdikt být přesně `PASS`; bez profilu nástroj přebere dřívější symetrické OOF posuny 50/80/90 %. Neprovádí tím novou externí validaci. Do manifestu uloží otisky M2/M3 reportů, aktuální fingerprint datasetu, předaný M3 split hash, počet tréninkových vzorků, identitu příznaků a kalibraci. Nastaví `serving_approved=False`, `clinical_evidence=False`, `holdout_opened=False` a předá vše `stage_bundle`.

**Rozsah ověření provenience:** porovnání předané hodnoty s polem reportu není samo porovnáním nově vytvořeného rozdělení s tímto historickým M3 rozdělením. Tělo tohoto příkazového nástroje takovou druhou rovnost explicitně nekontroluje. Původ a totožnost reportů/dat/rozdělení proto musí doložit celý výzkumný záznam, nikoli jen návratový kód 0.

Příklad pro samostatné Linuxové výzkumné prostředí, pracovní adresář `backend`, s předem připravenými vlastními cestami:

```bash
python -m scripts.train_model_a_bundle \
  --data-root /srv/glucobite-research/input \
  --registry-root /srv/glucobite-research/staging \
  --model-id model-a-synthetic-review \
  --trained-at 2026-10-07T00:00:00Z \
  --expected-m3-manifest-content-sha256 '<ověřená hodnota M3>' \
  --m3-report /srv/glucobite-research/input/m3.json \
  --m2-report /srv/glucobite-research/input/m2.json
```

Text v ostrých závorkách se musí nahradit skutečně ověřenou hodnotou, není to spustitelná hotová konfigurace. Očekávaným výstupem je adresář balíku, manifest, modelové texty a JSON s `serving_approved:false`. Selhání validace, chybějící data/závislosti nebo konflikt immutable ID musí zůstat chybou. Tento příklad nebyl proveden a nezaručuje podporu libovolné nové instalace.

## Průběžný report z kopie shadow CSV

`backend/scripts/model_a_m4_progress.py` nepotřebuje DB spojení. Vstup je již získaný soubor; SQL export a oprávnění jsou jiný krok. Přepínače jsou `--shadow-csv`, `--bootstrap-replicates` (default 5000, ne záporné), `--output-json`, `--output-markdown` a `--output-manifest`. Výchozí cesty zapisují do projektové složky `docs`, proto se pro oddělenou kontrolu musí předat všechny výstupy výslovně.

Příklad, pracovní adresář `backend`, vlastní oddělené výzkumné prostředí:

```bash
python -m scripts.model_a_m4_progress \
  --shadow-csv /srv/glucobite-research/input/shadow-synthetic.csv \
  --bootstrap-replicates 5000 \
  --output-json /srv/glucobite-research/output/m4.json \
  --output-markdown /srv/glucobite-research/output/m4.md \
  --output-manifest /srv/glucobite-research/output/m4-manifest.json
```

Nástroj načte/ověří CSV a vytvoří report; pokud soubor neexistuje, úspěšně zapíše **prázdný report se stavem `MISSING_SHADOW_EXPORT`**. Kód 0 tedy nedokládá existenci měření. Chybný existující CSV se nepřekryje prázdným úspěchem. Zápis tří artefaktů používá jednotlivé ověřované atomické zápisy; celý trojsouborový výstup není jedna transakce.

Manifest obsahuje SHA vstupu, počet řádků, bootstrap nastavení, definice odvozených polí, limity a výslovný zákaz tvrdit M4 verdikt. Jeho hash se vloží do JSON; hash JSON a manifestu do Markdownu. Výstupní nástroj model netrénuje ani nenasazuje. Vzájemné otisky umožňují zjistit záměnu souboru, nejsou podpisem jejich odborného schválení.

Před interpretací projděte [všechny jmenovatele a omezení M4](../medicina/model-a-hodnoceni.md). Zejména neoznačujte `READY_FOR_FROZEN_M4_EVALUATION` jako úspěšnou bránu a neopravujte nízké pokrytí nebo nevyhovující výsledek změnou předem stanoveného pravidla po jeho zjištění.

Podklady jednotlivých kroků: [datové adaptéry](model-a-data.md), [baseline a dělení](../medicina/model-a-vyzkum.md), [kalibrace](../medicina/model-a-kalibrace.md) a [reference traineru/M4](../reference/backend/model-a-hodnoceni.md).

Samostatná [noční robustnostní diagnostika](model-a-nocni.md) používá již existující balík bez nového učení a nemění jeho schválení. Vlastní cestu registru je třeba odlišit od ověřené shody ID zmrazené specifikace.

Výzkumná [wearable ablace A-v2](model-a-wearable.md) má vlastní čtyři fáze, osobní kalibraci a výsledek INCONCLUSIVE. Její predikční CSV není serving bundle; názvy panelů neudělují produkční schválení.

Skutečný tvar exportního SQL a hranice posledního hodnocení k 15. říjnu jsou interní výzkumný podklad, který tato dokumentace nepopisuje.
