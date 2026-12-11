# Reference případů:tep,čas a export

[Smysl a meze ověření](../../technika/overeni-tep-cas-export.md) · [Index reference](../README.md). Přijatých 39 logických očekávání má 39 skutečných úspěšných výsledků. Dva případy mají výslovně odlišné ID skutečného opravného pokusu;jejich logická identita zůstává uvedená.

| Skutečné ID | Logické očekávání | Ověřená větev |
|---|---|---|
| `CHECK-HCTE-RAM-20261024-D01` | `CHECK-HCTE-RAM-20261024-D01` | empty iterable |
| `CHECK-HCTE-RAM-20261024-D02` | `CHECK-HCTE-RAM-20261024-D02` | same instant different offsets / equal HR |
| `CHECK-HCTE-RAM-20261024-D03` | `CHECK-HCTE-RAM-20261024-D03` | same minute different seconds |
| `CHECK-HCTE-RAM-20261024-D04` | `CHECK-HCTE-RAM-20261024-D04` | microsecond distinction |
| `CHECK-HCTE-RAM-20261024-D05` | `CHECK-HCTE-RAM-20261024-D05` | source frequency includes repeated input points |
| `CHECK-HCTE-RAM-20261024-D06` | `CHECK-HCTE-RAM-20261024-D06` | alphabetical tie |
| `CHECK-HCTE-RAM-20261024-D07` | `CHECK-HCTE-RAM-20261024-D07` | case-sensitive source order |
| `CHECK-HCTE-RAM-20261024-D08` | `CHECK-HCTE-RAM-20261024-D08` | named source above absent / counters relative to winner |
| `CHECK-HCTE-RAM-20261024-D09` | `CHECK-HCTE-RAM-20261024-D09` | same source earlier index wins |
| `CHECK-HCTE-RAM-20261024-D10` | `CHECK-HCTE-RAM-20261024-D10` | same source reversed input changes winner |
| `CHECK-HCTE-RAM-20261024-D11` | `CHECK-HCTE-RAM-20261024-D11` | null empty whitespace sources coalesce |
| `CHECK-HCTE-RAM-20261024-D12` | `CHECK-HCTE-RAM-20261024-D12` | output sorted by UTC timestamp |
| `CHECK-HCTE-RAM-20261024-D13` | `CHECK-HCTE-RAM-20261024-D13` | naive timestamp rejected |
| `CHECK-HCTE-RAM-20261024-D14` | `CHECK-HCTE-RAM-20261024-D14` | HR int conversion error |
| `CHECK-HCTE-RAM-20261024-T01` | `CHECK-HCTE-RAM-20261024-T01` | zone default Prague |
| `CHECK-HCTE-RAM-20261024-T02` | `CHECK-HCTE-RAM-20261024-T02` | invalid zone explicit fallback |
| `CHECK-HCTE-RAM-20261024-T03` | `CHECK-HCTE-RAM-20261024-T03` | valid trimmed zone wins |
| `CHECK-HCTE-RAM-20261024-T04` | `CHECK-HCTE-RAM-20261024-T04` | UTC normalization exact offset |
| `CHECK-HCTE-RAM-20261024-T05` | `CHECK-HCTE-RAM-20261024-T05` | naive conversion rejected |
| `CHECK-HCTE-RAM-20261024-T06` | `CHECK-HCTE-RAM-20261024-T06` | ordinary Prague day / last fractional second |
| `CHECK-HCTE-RAM-20261024-T07` | `CHECK-HCTE-RAM-20261024-T07` | spring DST day |
| `CHECK-HCTE-RAM-20261024-T08` | `CHECK-HCTE-RAM-20261024-T08` | autumn DST day |
| `CHECK-HCTE-RAM-20261024-T09` | `CHECK-HCTE-RAM-20261024-T09` | explicit per-user quarter-hour offset |
| `CHECK-HCTE-RAM-20261024-T10` | `CHECK-HCTE-RAM-20261024-T10` | autumn first repeated hour |
| `CHECK-HCTE-RAM-20261024-T11` | `CHECK-HCTE-RAM-20261024-T11` | autumn second repeated hour |
| `CHECK-HCTE-RAM-20261024-T12` | `CHECK-HCTE-RAM-20261024-T12` | explicit UTC output zone |
| `CHECK-HCTE-RAM-20261024-T13` | `CHECK-HCTE-RAM-20261024-T13` | local converter propagates naive rejection |
| `CHECK-HCTE-RAM-20261024-T14-R2` | `CHECK-HCTE-RAM-20261024-T14` | offset-free formatting loses fold distinction |
| `CHECK-HCTE-RAM-20261024-T15-R2` | `CHECK-HCTE-RAM-20261024-T15` | display precision minutes |
| `CHECK-HCTE-RAM-20261024-T16` | `CHECK-HCTE-RAM-20261024-T16` | UTC clock dependency in RAM |
| `CHECK-HCTE-RAM-20261024-T17` | `CHECK-HCTE-RAM-20261024-T17` | Prague date across UTC midnight gap |
| `CHECK-HCTE-RAM-20261024-T18` | `CHECK-HCTE-RAM-20261024-T18` | explicit UTC calendar date |
| `CHECK-HCTE-RAM-20261024-T19` | `CHECK-HCTE-RAM-20261024-T19` | reversed range not validated here |
| `CHECK-HCTE-RAM-20261024-E01` | `CHECK-HCTE-RAM-20261024-E01` | empty JSON |
| `CHECK-HCTE-RAM-20261024-E02` | `CHECK-HCTE-RAM-20261024-E02` | JSON null vs 0 / Unicode / offset preserved |
| `CHECK-HCTE-RAM-20261024-E03` | `CHECK-HCTE-RAM-20261024-E03` | empty CSV header |
| `CHECK-HCTE-RAM-20261024-E04` | `CHECK-HCTE-RAM-20261024-E04` | CSV null empty vs 0 and quoting |
| `CHECK-HCTE-RAM-20261024-E05` | `CHECK-HCTE-RAM-20261024-E05` | JSON required attribute missing |
| `CHECK-HCTE-RAM-20261024-E06` | `CHECK-HCTE-RAM-20261024-E06` | CSV required attribute missing |

## Doslovné vstupy a očekávání všech39 případů

### `CHECK-HCTE-RAM-20261024-D01`

Žádný bod nemůže vytvořit vítěze; všechny čtyři počty jsou 0.

```json
{
  "inputs": [],
  "expected": {
    "rows": [],
    "stats": {
      "total": 0,
      "kept": 0,
      "exact_duplicates": 0,
      "conflicts": 0
    }
  },
  "actual": {
    "rows": [],
    "stats": {
      "total": 0,
      "kept": 0,
      "exact_duplicates": 0,
      "conflicts": 0
    }
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-D02`

Oba časy jsou tentýž UTC okamžik; při četnosti 1:1 vyhraje A a shodný HR dává jednu exact duplicitu.

```json
{
  "inputs": [
    {
      "timestamp": "2031-02-03T05:05:00+01:00",
      "heart_rate": 70,
      "source": "B"
    },
    {
      "timestamp": "2031-02-03T04:05:00+00:00",
      "heart_rate": 70,
      "source": "A"
    }
  ],
  "expected": {
    "rows": [
      [
        "2031-02-03T04:05:00+00:00",
        70,
        "A"
      ]
    ],
    "stats": {
      "total": 2,
      "kept": 1,
      "exact_duplicates": 1,
      "conflicts": 0
    }
  },
  "actual": {
    "rows": [
      [
        "2031-02-03T04:05:00+00:00",
        70,
        "A"
      ]
    ],
    "stats": {
      "total": 2,
      "kept": 1,
      "exact_duplicates": 1,
      "conflicts": 0
    }
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-D03`

Dva různé okamžiky v jedné minutě mají být dva výsledné body, nikoli minutový bucket.

```json
{
  "inputs": [
    {
      "timestamp": "2031-02-03T04:05:05+00:00",
      "heart_rate": 70,
      "source": "A"
    },
    {
      "timestamp": "2031-02-03T04:05:25+00:00",
      "heart_rate": 71,
      "source": "B"
    }
  ],
  "expected": {
    "rows": [
      [
        "2031-02-03T04:05:05+00:00",
        70,
        "A"
      ],
      [
        "2031-02-03T04:05:25+00:00",
        71,
        "B"
      ]
    ],
    "stats": {
      "total": 2,
      "kept": 2,
      "exact_duplicates": 0,
      "conflicts": 0
    }
  },
  "actual": {
    "rows": [
      [
        "2031-02-03T04:05:05+00:00",
        70,
        "A"
      ],
      [
        "2031-02-03T04:05:25+00:00",
        71,
        "B"
      ]
    ],
    "stats": {
      "total": 2,
      "kept": 2,
      "exact_duplicates": 0,
      "conflicts": 0
    }
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-D04`

Ani rozdíl jedné mikrosekundy se nemá slít do stejného timestampu.

```json
{
  "inputs": [
    {
      "timestamp": "2031-02-03T04:05:00.000001+00:00",
      "heart_rate": 70,
      "source": "A"
    },
    {
      "timestamp": "2031-02-03T04:05:00.000002+00:00",
      "heart_rate": 71,
      "source": "A"
    }
  ],
  "expected": {
    "rows": [
      [
        "2031-02-03T04:05:00.000001+00:00",
        70,
        "A"
      ],
      [
        "2031-02-03T04:05:00.000002+00:00",
        71,
        "A"
      ]
    ],
    "stats": {
      "total": 2,
      "kept": 2,
      "exact_duplicates": 0,
      "conflicts": 0
    }
  },
  "actual": {
    "rows": [
      [
        "2031-02-03T04:05:00.000001+00:00",
        70,
        "A"
      ],
      [
        "2031-02-03T04:05:00.000002+00:00",
        71,
        "A"
      ]
    ],
    "stats": {
      "total": 2,
      "kept": 2,
      "exact_duplicates": 0,
      "conflicts": 0
    }
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-D05`

z má 3 vstupní body, a má 2, takže z vyhraje společný čas navzdory abecedě; jedna jeho shoda je exact, a90 je konflikt.

```json
{
  "inputs": [
    {
      "timestamp": "2031-02-03T04:05:00+00:00",
      "heart_rate": 90,
      "source": "a"
    },
    {
      "timestamp": "2031-02-03T04:05:00+00:00",
      "heart_rate": 70,
      "source": "z"
    },
    {
      "timestamp": "2031-02-03T04:05:00+00:00",
      "heart_rate": 70,
      "source": "z"
    },
    {
      "timestamp": "2031-02-03T04:06:00+00:00",
      "heart_rate": 71,
      "source": "z"
    },
    {
      "timestamp": "2031-02-03T04:07:00+00:00",
      "heart_rate": 72,
      "source": "a"
    }
  ],
  "expected": {
    "rows": [
      [
        "2031-02-03T04:05:00+00:00",
        70,
        "z"
      ],
      [
        "2031-02-03T04:06:00+00:00",
        71,
        "z"
      ],
      [
        "2031-02-03T04:07:00+00:00",
        72,
        "a"
      ]
    ],
    "stats": {
      "total": 5,
      "kept": 3,
      "exact_duplicates": 1,
      "conflicts": 1
    }
  },
  "actual": {
    "rows": [
      [
        "2031-02-03T04:05:00+00:00",
        70,
        "z"
      ],
      [
        "2031-02-03T04:06:00+00:00",
        71,
        "z"
      ],
      [
        "2031-02-03T04:07:00+00:00",
        72,
        "a"
      ]
    ],
    "stats": {
      "total": 5,
      "kept": 3,
      "exact_duplicates": 1,
      "conflicts": 1
    }
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-D06`

Při stejné četnosti a předchází z; rozdílný poražený HR se počítá jako konflikt.

```json
{
  "inputs": [
    {
      "timestamp": "2031-02-03T04:05:00+00:00",
      "heart_rate": 80,
      "source": "z"
    },
    {
      "timestamp": "2031-02-03T04:05:00+00:00",
      "heart_rate": 70,
      "source": "a"
    }
  ],
  "expected": {
    "rows": [
      [
        "2031-02-03T04:05:00+00:00",
        70,
        "a"
      ]
    ],
    "stats": {
      "total": 2,
      "kept": 1,
      "exact_duplicates": 0,
      "conflicts": 1
    }
  },
  "actual": {
    "rows": [
      [
        "2031-02-03T04:05:00+00:00",
        70,
        "a"
      ]
    ],
    "stats": {
      "total": 2,
      "kept": 1,
      "exact_duplicates": 0,
      "conflicts": 1
    }
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-D07`

Trim bez casefold nechává dva názvy; lexikální velké G předchází malému g.

```json
{
  "inputs": [
    {
      "timestamp": "2031-02-03T04:05:00+00:00",
      "heart_rate": 70,
      "source": "garmin"
    },
    {
      "timestamp": "2031-02-03T04:05:00+00:00",
      "heart_rate": 80,
      "source": "Garmin"
    }
  ],
  "expected": {
    "rows": [
      [
        "2031-02-03T04:05:00+00:00",
        80,
        "Garmin"
      ]
    ],
    "stats": {
      "total": 2,
      "kept": 1,
      "exact_duplicates": 0,
      "conflicts": 1
    }
  },
  "actual": {
    "rows": [
      [
        "2031-02-03T04:05:00+00:00",
        80,
        "Garmin"
      ]
    ],
    "stats": {
      "total": 2,
      "kept": 1,
      "exact_duplicates": 0,
      "conflicts": 1
    }
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-D08`

Pojmenovaný zdroj vyhraje společný čas; obě poražené70 se od vítěze 80 liší, tedy dva conflicts a žádná exact duplicita mezi poraženými.

```json
{
  "inputs": [
    {
      "timestamp": "2031-02-03T04:05:00+00:00",
      "heart_rate": 70,
      "source": null
    },
    {
      "timestamp": "2031-02-03T04:05:00+00:00",
      "heart_rate": 70,
      "source": null
    },
    {
      "timestamp": "2031-02-03T04:06:00+00:00",
      "heart_rate": 71,
      "source": null
    },
    {
      "timestamp": "2031-02-03T04:05:00+00:00",
      "heart_rate": 80,
      "source": "A"
    }
  ],
  "expected": {
    "rows": [
      [
        "2031-02-03T04:05:00+00:00",
        80,
        "A"
      ],
      [
        "2031-02-03T04:06:00+00:00",
        71,
        null
      ]
    ],
    "stats": {
      "total": 4,
      "kept": 2,
      "exact_duplicates": 0,
      "conflicts": 2
    }
  },
  "actual": {
    "rows": [
      [
        "2031-02-03T04:05:00+00:00",
        80,
        "A"
      ],
      [
        "2031-02-03T04:06:00+00:00",
        71,
        null
      ]
    ],
    "stats": {
      "total": 4,
      "kept": 2,
      "exact_duplicates": 0,
      "conflicts": 2
    }
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-D09`

Stejný zdroj i okamžik: první vstupní hodnota 70 je vítěz.

```json
{
  "inputs": [
    {
      "timestamp": "2031-02-03T04:05:00+00:00",
      "heart_rate": 70,
      "source": "A"
    },
    {
      "timestamp": "2031-02-03T04:05:00+00:00",
      "heart_rate": 80,
      "source": "A"
    }
  ],
  "expected": {
    "rows": [
      [
        "2031-02-03T04:05:00+00:00",
        70,
        "A"
      ]
    ],
    "stats": {
      "total": 2,
      "kept": 1,
      "exact_duplicates": 0,
      "conflicts": 1
    }
  },
  "actual": {
    "rows": [
      [
        "2031-02-03T04:05:00+00:00",
        70,
        "A"
      ]
    ],
    "stats": {
      "total": 2,
      "kept": 1,
      "exact_duplicates": 0,
      "conflicts": 1
    }
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-D10`

Opačné vstupní pořadí mění vítěze na 80; nejde o garanci nezávislosti na pořadí v této shodě.

```json
{
  "inputs": [
    {
      "timestamp": "2031-02-03T04:05:00+00:00",
      "heart_rate": 80,
      "source": "A"
    },
    {
      "timestamp": "2031-02-03T04:05:00+00:00",
      "heart_rate": 70,
      "source": "A"
    }
  ],
  "expected": {
    "rows": [
      [
        "2031-02-03T04:05:00+00:00",
        80,
        "A"
      ]
    ],
    "stats": {
      "total": 2,
      "kept": 1,
      "exact_duplicates": 0,
      "conflicts": 1
    }
  },
  "actual": {
    "rows": [
      [
        "2031-02-03T04:05:00+00:00",
        80,
        "A"
      ]
    ],
    "stats": {
      "total": 2,
      "kept": 1,
      "exact_duplicates": 0,
      "conflicts": 1
    }
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-D11`

Všechny tři zdroje jsou nepojmenované; první 70 vyhraje, další 70 je exact a80 je konflikt.

```json
{
  "inputs": [
    {
      "timestamp": "2031-02-03T04:05:00+00:00",
      "heart_rate": 70,
      "source": null
    },
    {
      "timestamp": "2031-02-03T04:05:00+00:00",
      "heart_rate": 70,
      "source": "  "
    },
    {
      "timestamp": "2031-02-03T04:05:00+00:00",
      "heart_rate": 80,
      "source": ""
    }
  ],
  "expected": {
    "rows": [
      [
        "2031-02-03T04:05:00+00:00",
        70,
        null
      ]
    ],
    "stats": {
      "total": 3,
      "kept": 1,
      "exact_duplicates": 1,
      "conflicts": 1
    }
  },
  "actual": {
    "rows": [
      [
        "2031-02-03T04:05:00+00:00",
        70,
        null
      ]
    ],
    "stats": {
      "total": 3,
      "kept": 1,
      "exact_duplicates": 1,
      "conflicts": 1
    }
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-D12`

Tři unikátní okamžiky se vrátí v časovém pořadí, nikoli podle pořadí vstupního seznamu.

```json
{
  "inputs": [
    {
      "timestamp": "2031-02-03T04:07:00+00:00",
      "heart_rate": 72,
      "source": "Z"
    },
    {
      "timestamp": "2031-02-03T04:05:00+00:00",
      "heart_rate": 70,
      "source": "Z"
    },
    {
      "timestamp": "2031-02-03T04:06:00+00:00",
      "heart_rate": 71,
      "source": "Z"
    }
  ],
  "expected": {
    "rows": [
      [
        "2031-02-03T04:05:00+00:00",
        70,
        "Z"
      ],
      [
        "2031-02-03T04:06:00+00:00",
        71,
        "Z"
      ],
      [
        "2031-02-03T04:07:00+00:00",
        72,
        "Z"
      ]
    ],
    "stats": {
      "total": 3,
      "kept": 3,
      "exact_duplicates": 0,
      "conflicts": 0
    }
  },
  "actual": {
    "rows": [
      [
        "2031-02-03T04:05:00+00:00",
        70,
        "Z"
      ],
      [
        "2031-02-03T04:06:00+00:00",
        71,
        "Z"
      ],
      [
        "2031-02-03T04:07:00+00:00",
        72,
        "Z"
      ]
    ],
    "stats": {
      "total": 3,
      "kept": 3,
      "exact_duplicates": 0,
      "conflicts": 0
    }
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-D13`

Bez offsetu není okamžik určen; nízkoúrovňový helper má odmítnout, nikoli dosadit lokální zónu.

```json
{
  "inputs": [
    {
      "timestamp": "2031-02-03T04:05:00",
      "heart_rate": 70,
      "source": "A"
    }
  ],
  "expected": {
    "exception": "ValueError"
  },
  "actual": {
    "exception": "ValueError"
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-D14`

Nečíselný text není převoditelný na int; schema/HTTP zde nejsou součást zkoušky.

```json
{
  "inputs": [
    {
      "timestamp": "2031-02-03T04:05:00+00:00",
      "heart_rate": "bad-number",
      "source": "A"
    }
  ],
  "expected": {
    "exception": "ValueError"
  },
  "actual": {
    "exception": "ValueError"
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-T01`

Bez jména a explicitního fallbacku očekáváme kanonickou pražskou zónu.

```json
{
  "inputs": {
    "name": null
  },
  "expected": {
    "key": "Europe/Prague"
  },
  "actual": {
    "key": "Europe/Prague"
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-T02`

Neplatná IANA identita má vrátit explicitní UTC fallback, ne skončit chybou.

```json
{
  "inputs": {
    "name": "Invalid/Not_A_Real_Zone",
    "default": "UTC"
  },
  "expected": {
    "key": "UTC"
  },
  "actual": {
    "key": "UTC"
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-T03`

Platné jméno po trimu má přednost před explicitním defaultem.

```json
{
  "inputs": {
    "name": "  Europe/Prague  ",
    "default": "UTC"
  },
  "expected": {
    "key": "Europe/Prague"
  },
  "actual": {
    "key": "Europe/Prague"
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-T04`

Od 9:50 odečteme5h45m a dostaneme4:05 UTC.

```json
{
  "inputs": {
    "timestamp": "2031-02-03T09:50:00+05:45"
  },
  "expected": "2031-02-03T04:05:00+00:00",
  "actual": "2031-02-03T04:05:00+00:00",
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-T05`

Bez offsetu očekáváme chybu, žádný odhad času.

```json
{
  "inputs": {
    "timestamp": "2031-02-03T04:05:00"
  },
  "expected": {
    "exception": "ValueError"
  },
  "actual": {
    "exception": "ValueError"
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-T06`

Zimní půlnoc je 23UTC předchozího dne; konec je 22:59:59 UTC s microsecond0, nikoli celý poslední zlomkový úsek. Toto není SQL test.

```json
{
  "inputs": {
    "start_date": "2026-01-15",
    "end_date": "2026-01-15",
    "probe": "2026-01-15T22:59:59.500000+00:00"
  },
  "expected": {
    "start": "2026-01-14T23:00:00+00:00",
    "end": "2026-01-15T22:59:59+00:00",
    "duration_seconds": 86399,
    "end_microsecond": 0,
    "probe_after_end": true
  },
  "actual": {
    "start": "2026-01-14T23:00:00+00:00",
    "end": "2026-01-15T22:59:59+00:00",
    "duration_seconds": 86399,
    "end_microsecond": 0,
    "probe_after_end": true
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-T07`

Jarní den má 23 hodin; mezi 00:00:00 a23:59:59 je 23h minus 1s.

```json
{
  "inputs": {
    "start_date": "2026-03-29",
    "end_date": "2026-03-29"
  },
  "expected": {
    "start": "2026-03-28T23:00:00+00:00",
    "end": "2026-03-29T21:59:59+00:00",
    "duration_seconds": 82799,
    "end_microsecond": 0
  },
  "actual": {
    "start": "2026-03-28T23:00:00+00:00",
    "end": "2026-03-29T21:59:59+00:00",
    "duration_seconds": 82799,
    "end_microsecond": 0
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-T08`

Podzimní den má 25 hodin; konec 23:59:59 je o1s před 25hodinovým intervalem.

```json
{
  "inputs": {
    "start_date": "2026-10-25",
    "end_date": "2026-10-25"
  },
  "expected": {
    "start": "2026-10-24T22:00:00+00:00",
    "end": "2026-10-25T22:59:59+00:00",
    "duration_seconds": 89999,
    "end_microsecond": 0
  },
  "actual": {
    "start": "2026-10-24T22:00:00+00:00",
    "end": "2026-10-25T22:59:59+00:00",
    "duration_seconds": 89999,
    "end_microsecond": 0
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-T09`

Půlnoc přiUTC+5:45 je 18:15 UTC předchozího dne; volitelná zóna musí přebít název Prague.

```json
{
  "inputs": {
    "start_date": "2026-01-15",
    "end_date": "2026-01-15",
    "zone": "Asia/Kathmandu"
  },
  "expected": {
    "start": "2026-01-14T18:15:00+00:00",
    "end": "2026-01-15T18:14:59+00:00",
    "duration_seconds": 86399,
    "end_microsecond": 0
  },
  "actual": {
    "start": "2026-01-14T18:15:00+00:00",
    "end": "2026-01-15T18:14:59+00:00",
    "duration_seconds": 86399,
    "end_microsecond": 0
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-T10`

První 02:30 je ještěCEST UTC+2, fold 0.

```json
{
  "inputs": {
    "timestamp": "2026-10-25T00:30:00+00:00"
  },
  "expected": {
    "iso": "2026-10-25T02:30:00+02:00",
    "fold": 0
  },
  "actual": {
    "iso": "2026-10-25T02:30:00+02:00",
    "fold": 0
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-T11`

Druhé 02:30 jeCET UTC+1, fold 1; jde o jiný skutečný okamžik.

```json
{
  "inputs": {
    "timestamp": "2026-10-25T01:30:00+00:00"
  },
  "expected": {
    "iso": "2026-10-25T02:30:00+01:00",
    "fold": 1
  },
  "actual": {
    "iso": "2026-10-25T02:30:00+01:00",
    "fold": 1
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-T12`

Explicitní UTC přebíjí výchozí pražský výstup a zachová stejný okamžik.

```json
{
  "inputs": {
    "timestamp": "2031-02-03T09:50:00+05:45",
    "zone": "UTC"
  },
  "expected": {
    "iso": "2031-02-03T04:05:00+00:00",
    "fold": 0
  },
  "actual": {
    "iso": "2031-02-03T04:05:00+00:00",
    "fold": 0
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-T13`

Převod do lokální zóny musí přenést odmítnutí naivního vstupu.

```json
{
  "inputs": {
    "timestamp": "2031-02-03T04:05:00"
  },
  "expected": {
    "exception": "ValueError"
  },
  "actual": {
    "exception": "ValueError"
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-T14-R2`

Dvě různé podzimní 02:30 se bez offsetu formátují stejně; formát sám není jednoznačný časový identifikátor.

```json
{
  "inputs": {
    "timestamps": [
      "2026-10-25T00:30:00+00:00",
      "2026-10-25T01:30:00+00:00"
    ]
  },
  "expected": {
    "ha": [
      "2026-10-25 02:30:00",
      "2026-10-25 02:30:00"
    ],
    "display": [
      "25.10.2026 02:30",
      "25.10.2026 02:30"
    ]
  },
  "actual": {
    "ha": [
      "2026-10-25 02:30:00",
      "2026-10-25 02:30:00"
    ],
    "display": [
      "25.10.2026 02:30",
      "25.10.2026 02:30"
    ]
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-T15-R2`

ZimníUTC+1 a minutový formát vynechají sekundy i mikrosekundy, nikoli zaokrouhlení do další minuty.

```json
{
  "inputs": {
    "timestamp": "2026-12-01T00:59:59.999999+00:00"
  },
  "expected": "01.12.2026 01:59",
  "actual": "01.12.2026 01:59",
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-T16`

Syntetické now poskytuje přesně 22:30 UTC; skutečné nástěnné hodiny nejsou oracle.

```json
{
  "inputs": {
    "fixed_utc": "2026-06-30T22:30:00+00:00"
  },
  "expected": "2026-06-30T22:30:00+00:00",
  "actual": "2026-06-30T22:30:00+00:00",
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-T17`

Při 22:30 UTC je v Praze v létě00:30 dalšího kalendářního dne.

```json
{
  "inputs": {
    "fixed_utc": "2026-06-30T22:30:00+00:00"
  },
  "expected": "2026-07-01",
  "actual": "2026-07-01",
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-T18`

Se stejnými RAM hodinami má explicitní UTC stále datum 30.6.

```json
{
  "inputs": {
    "fixed_utc": "2026-06-30T22:30:00+00:00",
    "zone": "UTC"
  },
  "expected": "2026-06-30",
  "actual": "2026-06-30",
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-T19`

Helper bez validačního guardu vrátí obrácené meze; to neříká nic o API validátoru.

```json
{
  "inputs": {
    "start_date": "2026-07-02",
    "end_date": "2026-07-01"
  },
  "expected": {
    "start": "2026-07-01T22:00:00+00:00",
    "end": "2026-07-01T21:59:59+00:00",
    "duration_seconds": -1,
    "end_microsecond": 0
  },
  "actual": {
    "start": "2026-07-01T22:00:00+00:00",
    "end": "2026-07-01T21:59:59+00:00",
    "duration_seconds": -1,
    "end_microsecond": 0
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-E01`

Prázdný seznam má přesnýJSON[]; žádný nulový placeholder řádek.

```json
{
  "inputs": {
    "events": []
  },
  "expected": {
    "rows": [],
    "unicode_preserved": true,
    "empty_raw": "[]"
  },
  "actual": {
    "rows": [],
    "unicode_preserved": true,
    "empty_raw": "[]"
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-E02`

Nenulové nuly zůstávají čísla, neznámé hodnoty null; UTF8 český text a původní iso offset se zachovají. Neprovádí se nutriční přepočet.

```json
{
  "inputs": {
    "events": [
      {
        "id": 7,
        "timestamp": "2031-02-03T04:05:06+05:45",
        "meal_name_snapshot": "Žluťoučké, \"menu\"",
        "category_snapshot": null,
        "portion_value": 0.0,
        "portion_unit": "ks",
        "note": null,
        "source": "manual",
        "nutrition_carbs_g": 0.0,
        "nutrition_kcal": null,
        "nutrition_protein_g": 2.5,
        "nutrition_fat_g": null,
        "nutrition_fiber_g": 0.0,
        "nutrition_source": ""
      }
    ]
  },
  "expected": {
    "rows": [
      {
        "id": 7,
        "timestamp": "2031-02-03T04:05:06+05:45",
        "meal_name": "Žluťoučké, \"menu\"",
        "category": null,
        "portion_value": 0.0,
        "portion_unit": "ks",
        "note": null,
        "source": "manual",
        "nutrition_carbs_g": 0.0,
        "nutrition_kcal": null,
        "nutrition_protein_g": 2.5,
        "nutrition_fat_g": null,
        "nutrition_fiber_g": 0.0,
        "nutrition_source": ""
      }
    ],
    "unicode_preserved": true,
    "empty_raw": null
  },
  "actual": {
    "rows": [
      {
        "id": 7,
        "timestamp": "2031-02-03T04:05:06+05:45",
        "meal_name": "Žluťoučké, \"menu\"",
        "category": null,
        "portion_value": 0.0,
        "portion_unit": "ks",
        "note": null,
        "source": "manual",
        "nutrition_carbs_g": 0.0,
        "nutrition_kcal": null,
        "nutrition_protein_g": 2.5,
        "nutrition_fat_g": null,
        "nutrition_fiber_g": 0.0,
        "nutrition_source": ""
      }
    ],
    "unicode_preserved": true,
    "empty_raw": null
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-E03`

I bez dat musíCSV obsahovat všech 14 hlaviček v původním pořadí včetně šesti nutričních dodatků.

```json
{
  "inputs": {
    "events": []
  },
  "expected": {
    "columns": [
      "id",
      "timestamp",
      "meal_name",
      "category",
      "portion_value",
      "portion_unit",
      "note",
      "source",
      "nutrition_carbs_g",
      "nutrition_kcal",
      "nutrition_protein_g",
      "nutrition_fat_g",
      "nutrition_fiber_g",
      "nutrition_source"
    ],
    "rows": [],
    "header": "id,timestamp,meal_name,category,portion_value,portion_unit,note,source,nutrition_carbs_g,nutrition_kcal,nutrition_protein_g,nutrition_fat_g,nutrition_fiber_g,nutrition_source",
    "ends_crlf": true,
    "quoted_name": false
  },
  "actual": {
    "columns": [
      "id",
      "timestamp",
      "meal_name",
      "category",
      "portion_value",
      "portion_unit",
      "note",
      "source",
      "nutrition_carbs_g",
      "nutrition_kcal",
      "nutrition_protein_g",
      "nutrition_fat_g",
      "nutrition_fiber_g",
      "nutrition_source"
    ],
    "rows": [],
    "header": "id,timestamp,meal_name,category,portion_value,portion_unit,note,source,nutrition_carbs_g,nutrition_kcal,nutrition_protein_g,nutrition_fat_g,nutrition_fiber_g,nutrition_source",
    "ends_crlf": true,
    "quoted_name": false
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-E04`

None se zapíše prázdně a0.0 zůstane text 0.0; CSV quoting zachová čárku, uvozovky a newline uvnitř polí.

```json
{
  "inputs": {
    "events": [
      {
        "id": 7,
        "timestamp": "2031-02-03T04:05:06+05:45",
        "meal_name_snapshot": "Žluťoučké, \"menu\"",
        "category_snapshot": null,
        "portion_value": 0.0,
        "portion_unit": "ks",
        "note": "řádek1\nřádek2",
        "source": "manual",
        "nutrition_carbs_g": 0.0,
        "nutrition_kcal": null,
        "nutrition_protein_g": 2.5,
        "nutrition_fat_g": null,
        "nutrition_fiber_g": 0.0,
        "nutrition_source": ""
      }
    ]
  },
  "expected": {
    "columns": [
      "id",
      "timestamp",
      "meal_name",
      "category",
      "portion_value",
      "portion_unit",
      "note",
      "source",
      "nutrition_carbs_g",
      "nutrition_kcal",
      "nutrition_protein_g",
      "nutrition_fat_g",
      "nutrition_fiber_g",
      "nutrition_source"
    ],
    "rows": [
      {
        "id": "7",
        "timestamp": "2031-02-03T04:05:06+05:45",
        "meal_name": "Žluťoučké, \"menu\"",
        "category": "",
        "portion_value": "0.0",
        "portion_unit": "ks",
        "note": "řádek1\nřádek2",
        "source": "manual",
        "nutrition_carbs_g": "0.0",
        "nutrition_kcal": "",
        "nutrition_protein_g": "2.5",
        "nutrition_fat_g": "",
        "nutrition_fiber_g": "0.0",
        "nutrition_source": ""
      }
    ],
    "header": "id,timestamp,meal_name,category,portion_value,portion_unit,note,source,nutrition_carbs_g,nutrition_kcal,nutrition_protein_g,nutrition_fat_g,nutrition_fiber_g,nutrition_source",
    "ends_crlf": true,
    "quoted_name": true
  },
  "actual": {
    "columns": [
      "id",
      "timestamp",
      "meal_name",
      "category",
      "portion_value",
      "portion_unit",
      "note",
      "source",
      "nutrition_carbs_g",
      "nutrition_kcal",
      "nutrition_protein_g",
      "nutrition_fat_g",
      "nutrition_fiber_g",
      "nutrition_source"
    ],
    "rows": [
      {
        "id": "7",
        "timestamp": "2031-02-03T04:05:06+05:45",
        "meal_name": "Žluťoučké, \"menu\"",
        "category": "",
        "portion_value": "0.0",
        "portion_unit": "ks",
        "note": "řádek1\nřádek2",
        "source": "manual",
        "nutrition_carbs_g": "0.0",
        "nutrition_kcal": "",
        "nutrition_protein_g": "2.5",
        "nutrition_fat_g": "",
        "nutrition_fiber_g": "0.0",
        "nutrition_source": ""
      }
    ],
    "header": "id,timestamp,meal_name,category,portion_value,portion_unit,note,source,nutrition_carbs_g,nutrition_kcal,nutrition_protein_g,nutrition_fat_g,nutrition_fiber_g,nutrition_source",
    "ends_crlf": true,
    "quoted_name": true
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-E05`

Chybějící povinné ORM-like atributy nemají lokální catch; nízkoúrovňová metoda není schema validátor.

```json
{
  "inputs": {
    "events": [
      {}
    ]
  },
  "expected": {
    "exception": "AttributeError"
  },
  "actual": {
    "exception": "AttributeError"
  },
  "tolerance": 0
}
```

### `CHECK-HCTE-RAM-20261024-E06`

CSV formatter rovněž není obecný fail-open dekodér cizích objektů.

```json
{
  "inputs": {
    "events": [
      {}
    ]
  },
  "expected": {
    "exception": "AttributeError"
  },
  "actual": {
    "exception": "AttributeError"
  },
  "tolerance": 0
}
```

Očekávání byla odvozená před vykonáním;rovnost je přesná bez číselné tolerance. Datum,prostředí a rozsah uvádí technická stránka. Testy používají syntetické objekty mimo schema validaci,proto z chybového vstupu neplyne běžně dosažitelná chyba přes HTTP. Žádný případ není klinickým nebo telefonním průchodem.
