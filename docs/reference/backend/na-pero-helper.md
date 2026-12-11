# Reference převodu zobrazené dávky na krok pera

Vlastník oblasti: odpovědný modul mobilu nebo backendu. Stav: původní těla a individuální významy úplně přezkoumány a nezávisle zkontrolovány 24.10.2026;bez nového aplikačního,SQL nebo klinického důkazu.

[Výpočtová karta dávky](../../medicina/davka.md)

Samostatně dokumentuje původní funkci na_pero. Není plnou inventurou celého modulu. Hlavní návrh dávky, podmínky zobrazení nadřazeného obalu a uložení skutečně podané dávky jsou oddělené operace.

**Rozsah:** 1 jednotlivých původních definic. **Ověření:** pouze úplné čtení uvedených těl a statických návazností,0 nových aplikačních/SQL/device/klinických případů. Staré kontroly se zde nepřehrály ani nezapočítaly.

<a id="symbol-a40a0955333a1fed"></a>
### `na_pero`

**ID:** `SYMBOL-a40a0955333a1fed` · **Druh:** function · **Zdroj:** `backend/services/na_pero.py:106–163`

**Původní inventární signatura:**
```python
na_pero(celkem: Any, krok: Any=VYCHOZI_KROK_U, cgm: Any=None, trend: Optional[str]=None, iob: Any=None, isf: Any=None, rychlost: Any=None, locale: Optional[str]='cs') -> Optional[dict]
```

**Účel:** Vytvoří samostatnou prezentační hodnotu dávky na kroku pera z již vypočteného celku.

**Vstupy:** celkem U; krok U default 1; CGM mmol/l; trendový text, IOB U, ISF mmol/l/U, rychlost mmol/l/min a locale defaultcs.

**Výstup:** None pro nečíselný,nekonečný,NaN nebo záporný celek; jinak slovník celkem_u,krok_u,stav,davka_u,dolu,duvody,text,poznamka.

**Postup:** _konecne odmítá bool,ne-int/float,NaN/inf; neplatný/nekladný krok nahradí 1U. c<0,5−EPS→nula; c<krok−EPS→mene_nez_krok s davka_u=None. Jinak při důvodu CGM<6, trend falling/fallingFast/falling_fast nebo rychlost<−0,03, případně IOB×ISF>3+EPS použije floor(c/k+EPS), jinak floor(c/k+0,5+EPS). Davka round(n*k,2); dolu je true jen s důvodem a změnou větší nežEPS.

**Vedlejší účinky:** Pouze nový slovník/texty přes translator; nemění vstupní suggested_dose ani neukládá/píchá dávku.

**Chyby a meze:** Chybějící rizikový údaj důvod nevytvoří. Funkce nemá catch: propagují výjimky navazujících konverzí _konecne, početních operací včetně floor a formátování nebo translatoru; podmínka finite vstupu sama neověřuje každý následný mezivýsledek. Nepotvrzuje kladnost IOB/ISF ani osobní klinickou vhodnost prahů. Texty nebo komentáře o schválení nejsou nový klinický důkaz.

**Volající:** na_pero_pro_navrh pro hlavní/historickou/ICR záložku; router bolus_calculator přes tento obal.

**Čas a souběh:** Synchronní čistý číselný helper s EPS1e−9; nemá vlastní čerstvost CGM, účet, zámek ani serverový IOB dotaz.

**Výpočtové kontexty:** `CALC-NA-PERO`. Jde o odkaz na existující identitu,ne nový klinický důkaz.

[Ostatní helpery celého modulu](na-pero-kontrakty.md).
