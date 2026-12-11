# Datový kontrakt CrashReportRequest

[API](../README.md) · [Operace](../operace/crash_report.md#api-2623d3fa466125e4)

Všech šest polí jsou nepovinné String s výchozím prázdným textem. JSON tělo operace je povinné. Model sám neurčuje maximální délku; uvedené řezy provádí až handler před bleach.clean.

| Pole | Význam | Serverový řez |
|---|---|---|
|app_version | Identifikace sestavení ve zprávě a předmětu |100 znaků |
|platform | Operační systém |50 znaků |
|device | Text verze OS či technického prostředí od klienta |100 znaků |
|error | Text chyby |2000 znaků |
|stack_trace | Text zásobníku |5000 znaků |
|extra | Doplňkový text; mobil vkládá serializovaný JSON |1000 znaků |

Extra není strukturálně ověřený JSON objekt. Mobil jej také ořezává jako String po serializaci,takže může obsahovat neúplný JSON. Nejde o klinický výstup ani o libovolnou přílohu. HTML čištění není obecnou redakcí citlivých údajů. Konkrétní přenosová pravidla a meze popisuje [hlášení pádů](../../technika/hlaseni-padu.md).

**Vlastník:** serverová podpora. **Stav:** skutečný Pydantic model a handler izolovaně ověřeny; ne provozní průchod. **Vydání:** [evidence](../../zmeny/vydani.md).
