# Datový kontrakt CurrentSeries

[API](../README.md) · [Kontrakty](README.md) · [CurrentResponse](CurrentResponse.md) · [Pravidla serveru](../../technika/garmin-cifernik-server.md#rada)

Původní třída byla 23. října 2026 přezkoumaná a její schéma odvozené pomocí Pydantic 2.6.3/FastAPI 0.110.0 bez importu aplikace. Dostupnost řídí výchozí zapnutý GARMIN_CIFERNIK_DATA; nový model není důkaz nasazení.

| Pole | Povinné | Typ | Význam a meze |
|---|---|---|---|
| start | ano | integer | Unix sekundy začátku prvního okna. Schéma samo nevyžaduje kladnost. |
| step_s | ano | integer | Krok mezi začátky oken v sekundách. Builder dodává 300; model samotný jej neomezuje touto konstantou. |
| values | ano | array(number nebo null) | Hodnoty v jednotce CurrentResponse.unit. Builder dodává 36 položek; samotné schéma nemá min/max délky. |

Bod i patří do okna start+i×step_s. Null není nula a nic se neinterpoluje. Prázdný celý výsledek se z builderu vrací jako series:null místo objektu se samými null. Více měření v okně nahradí nejnovější; při shodném čase rozhodne poslední stabilní vstup.

Řada nepřenáší samostatnou jednotku ani timestamp každého měření. Uvedený začátek je začátek okna, nikoli přesný čas jeho posledního bodu. [Limit společného dotazu](../../technika/garmin-cifernik-server.md#limit-dotazu) může vytvořit úvodní mezery i při existujících starších datech.

Použití: CurrentResponse.series ze samostatného current i přiloženého BatchResponse.current. Není to doporučení léčby nebo doklad dostupného hotového ciferníku.
