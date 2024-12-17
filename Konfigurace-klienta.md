## Výchozí konfigurace

Výchozí konfigurace klienta se nachází zde:  
[https://github.com/ARUP-CAS/aiscr-digiarchiv-2/blob/main/web/src/main/ng/src/assets/config.json](https://github.com/ARUP-CAS/aiscr-digiarchiv-2/blob/main/web/src/main/ng/src/assets/config.json)

Každý klíč lze přepsat v konfiguračním adresáři mimo aplikaci pomocí souboru `config.json`. Konfigurační adresář lze definovat následujícími způsoby:

- **Přidání proměnné prostředí při startování Tomcatu**:  
  Např.: `-Damcr_app_dir=/var/lib/digiarchiv`
- **Nastavení kontextové vlastnosti v META-INF aplikace**:  
  Např.: `<Parameter name="app_dir" override="false" value="/var/lib/digiarchiv"/>`
- **Výchozí adresář**: `~/.amcr`

Soubor `config.json` musí obsahovat dvě hlavní sekce:
- `server`
- `client`

Pro nastavení klienta se používá sekce `client`.

---

## Nastavení klienta

### Sekce `mapOptions`
Obsahuje vlastnosti pro zobrazení mapy:

- **Výchozí zoom a poloha mapy** (odpovídá celé ČR):
  ```json
  "zoom": 8,
  "centerX": 49.803,
  "centerY": 15.496
  ```
- **Maximální zoom**: `"maxZoom": 19` (19 pro OpenStreetMap)
- **Zoom při otevření mapy na konkrétní záznam**: `"hitZoomLevel": 16`

### Sekce `heatmapOptions`
Kontroluje podobu heatmap, gradienty, průhlednost, průměr a další parametry.

### Sekce `sorts`
Definuje možnosti řazení výsledků podle entity.

### Další klíče:
- **Seznam počtu výsledků na stránce**: `"selRows": [10, 20, 50]`
- **Výchozí počet výsledků na stránce**: `"defaultRows": 50`
- **Maximální počet záznamů při exportu**: `"exportRowsLimit": 1000`

### Sekce `filterFields`
Definuje seznam volných filtrů a jejich typ. Klíč `"field"` označuje název pole v indexu. Typ může být:
- `"text"`
- `"number"`
- `"date"`
- `"boolean"`

### Sekce `facets`
Určuje pořadí facetů. Výchozí nastavení:
```json
["pristupnost", "f_areal", "f_obdobi", "f_aktivita", "f_kategorie", "f_druh_nalezu", "f_specifikace", "f_typ_nalezu", "f_okres", "f_katastr", "f_typ_vyzkumu", "f_dok_jednotka_typ", "f_adb_typ_sondy", "f_adb_podnet", "f_pian_typ", "f_pian_presnost", "f_pian_zm10"]
```

#### Další facety:
- **Datumové facety (`dateFacets`)**:  
  Pořadí v UI: `"datum_zverejneni", "datum_provedeni", "extra_data_datum_vzniku", "let_datum", "datum_nalezu"`
- **Číselné facety (`numberFacets`)**:  
  Pole: `["hloubka"]`

### Sekce `uiVars`
Obsahuje různé vlastnosti UI:
- **Výška hlavičky karet** (např. u souvisejících záznamů):  
  `"panelHeightInCard": "36px"`

### Sekce `choiceApi`
Reflektuje seznam hodnot ve výběrech externích odkazů záznamů:
```json
"choiceApi": [
  {"label": "api_prefix", "url": "https://api.aiscr.cz/id/", "useParent": true},
  {"label": "show_in_AMCR", "url": "https://amcr.aiscr.cz/id/", "useParent": false}
]
```

### Sekce `exportFields`
Konfigurace polí pro export podle entity.

### Další klíče:
- **Maximální počet znaků pro zpětnou vazbu**: `"feedBackMaxLength": 4000`

---

