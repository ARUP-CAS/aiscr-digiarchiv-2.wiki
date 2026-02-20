# Výchozí konfigurace

Výchozí konfigurace:
- klienta: [config.json](https://github.com/ARUP-CAS/aiscr-digiarchiv-2/blob/main/web/src/main/ng/src/assets/config.json)
- serveru: [server_config.json](https://github.com/ARUP-CAS/aiscr-digiarchiv-2/blob/main/web/src/main/resources/cz/inovatika/arup/digiarchiv/web4/server_config.json)
- generátoru náhledů: [server_config.json](https://github.com/ARUP-CAS/aiscr-digiarchiv-2/blob/main/ThumbnailsGenerator/src/main/resources/cz/incad/arup/thumbnailsgenerator/server_config.json)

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

# Konfigurace serveru

## Obecné nastavení
- **`solrhost`**: URL adresa SOLRu  
  ```json
  "solrhost": "http://localhost:8983/solr/"
  ```

## OAI Konfigurace
```json
"OAI": {
    "baseUrl": "https://api.aiscr.cz",  // Základní část URL pro identifikátory v OAI response
    "metadataPrefixes": ["oai_dc", "oai_amcr"],  // Podporované metadata prefixy
    "recordsPerPage": 100,  // Počet záznamů na OAI stránce
    "orderField": "datestamp",  // Pole používané pro seřazení výsledků
    "orderDirection": "desc",
    "resumptionTokenExpires": 60,  // Doba validnosti resumptionToken v minutách
    "sets": [
        "dokument", "ext_zdroj", "pian", "akce", "lokalita",
        "archeologicky_zaznam", "archeologicky_zaznam:akce",
        "archeologicky_zaznam:lokalita", "projekt", "samostatny_nalez",
        "heslo", "ruian_kraj", "ruian_okres", "ruian_katastr",
        "organizace", "osoba", "uzivatel", "let", "adb", "knihovna_3d"
    ]  // Seznam validních setů
}
```

## Autentizace
- **`auth`**: URL serveru používaný pro přihlášení uživatelů  
  ```json
  "auth": "https://amcr.aiscr.cz/api/"
  ```

## Fedora
```json
"fedora": {
    "api.point": "https://fedora.aiscr.cz/rest/AMCR/",  // URL API Fedory
    "search.point": "https://fedora.aiscr.cz/rest/fcr:search?",  // URL search API Fedory
    "models": [
        "heslo", "ruian_kraj", "ruian_okres", "ruian_katastr", "organizace",
        "osoba", "uzivatel", "adb", "pian", "ext_zdroj", "let",
        "archeologicky_zaznam", "projekt", "samostatny_nalez",
        "dokument", "deleted"
    ],  // Seznam modelů
    "user": "",  // Uživatelské jméno ve Fedoře
    "pwd": "",  // Heslo ve Fedoře
    "search_fedora_id_prefix": "AMCR/"
}
```

## E-mailová konfigurace
```json
"mail": {
    "smtp.host": "xxx",
    "smtp.port": 1,
    "destMail": "info@amapa.cz",
    "subject": "Digitální archiv AMČR - komentář k záznamu",
    "smtp.user": "user",
    "smtp.pwd": "heslo"
}
```

---

## Složky
- **`imagesDir`**: Složka obsahující originální soubory  
  ```json
  "imagesDir": "/cesta_k_datum/"
  ```
- **`thumbsDir`**: Složka obsahující generované náhledy  
  ```json
  "thumbsDir": "/cesta_k_nahledum/"
  ```

## Nastavení náhledů
- **`dynamicThumbs`**: Generování náhledů dynamicky, pokud neexistují  
  ```json
  "dynamicThumbs": false
  ```
- **`thumbWidth`**: Šířka náhledů v seznamu výsledků  
  ```json
  "thumbWidth": 100
  ```
- **`thumbHeight`**: Výška náhledů v seznamu výsledků  
  ```json
  "thumbHeight": 100
  ```
- **`mediumHeight`**: Rozměr náhledu v dialogu procházení souborů  
  ```json
  "mediumHeight": 1000
  ```
- **`watermark.alpha`**: Úroveň průhlednosti watermarku  
  ```json
  "watermark.alpha": 0.5
  ```

## Uživatelské nastavení
- **`sessionTimeout`**: Timeout pro odhlášení uživatele (v sekundách)  
  ```json
  "sessionTimeout": 300
  ```
- **`indexSecLevel`**: Minimální přístupnost pro indexaci  
  ```json
  "indexSecLevel": "E"
  ```
- **`allowedIP`**: Seznam IP adres s povolením pro indexaci bez přihlášení  
  ```json
  "allowedIP": [""]
  ```
- **`requestInterval`**: Minimální povolená doba mezi stahováním souborů (v sekundách)  
  ```json
  "requestInterval": 30
  ```

---

## Další nastavení

### Chráněné facety podle úrovně přístupnosti
```json
"securedFacets": [
    "f_kategorie", "f_pian_zm10", "projekt_chu_lokalizace",
    "projekt_parcelni_cislo", "projekt_kulturni_pamatka_cislo",
    "projekt_kulturni_pamatka_popis", "akce_lokalizace_okolnosti",
    "lokalita_nazev", "f_uzivatelske_oznaceni",
    "adb_uzivatelske_oznaceni_sondy", "adb_trat", "adb_cislo_popisne",
    "adb_parcelni_cislo", "adb_poznamka", "f_okres", "f_katastr",
    "adb_vyskovy_bod_typ"
]
```

### Mapování subkategorií dokumentů na homepage
```json
"kategorie": {
    "HES-001075": "texty",
    "HES-001076": "texty",
    ...
}
```

### Konfigurace polí pro indexaci a zobrazení
```json
"fields": {
    "common": [
        "ident_cely", "datestamp", "entity", "stav", "pristupnost", "entity"
    ],
    "dokument": {
        "header": [...],
        "detail": [...],
        "facets": [...]
    }
}
```

---
# Nastavení klienta

## Sekce `mapOptions`
Obsahuje vlastnosti pro zobrazení mapy:

- **Výchozí zoom a poloha mapy** (odpovídá celé ČR):
  ```json
  "zoom": 8,
  "centerX": 49.803,
  "centerY": 15.496
  ```
- **Maximální zoom**: `"maxZoom": 19` (19 pro OpenStreetMap)
- **Zoom při otevření mapy na konkrétní záznam**: `"hitZoomLevel": 16`

## Sekce `heatmapOptions`
Kontroluje podobu heatmap, gradienty, průhlednost, průměr a další parametry.

## Sekce `sorts`
Definuje možnosti řazení výsledků podle entity.

## Další klíče:
- **Seznam počtu výsledků na stránce**: `"selRows": [10, 20, 50]`
- **Výchozí počet výsledků na stránce**: `"defaultRows": 50`
- **Maximální počet záznamů při exportu**: `"exportRowsLimit": 1000`

## Sekce `filterFields`
Definuje seznam volných filtrů a jejich typ. Klíč `"field"` označuje název pole v indexu. Typ může být:
- `"text"`
- `"number"`
- `"date"`
- `"boolean"`

## Sekce `facets`
Určuje pořadí facetů. Výchozí nastavení:
```json
["pristupnost", "f_areal", "f_obdobi", "f_aktivita", "f_kategorie", "f_druh_nalezu", "f_specifikace", "f_typ_nalezu", "f_okres", "f_katastr", "f_typ_vyzkumu", "f_dok_jednotka_typ", "f_adb_typ_sondy", "f_adb_podnet", "f_pian_typ", "f_pian_presnost", "f_pian_zm10"]
```

### Další facety:
- **Datumové facety (`dateFacets`)**:  
  Pořadí v UI: `"datum_zverejneni", "datum_provedeni", "extra_data_datum_vzniku", "let_datum", "datum_nalezu"`
- **Číselné facety (`numberFacets`)**:  
  Pole: `["hloubka"]`

## Sekce `uiVars`
Obsahuje různé vlastnosti UI:
- **Výška hlavičky karet** (např. u souvisejících záznamů):  
  `"panelHeightInCard": "36px"`

## Sekce `choiceApi`
Reflektuje seznam hodnot ve výběrech externích odkazů záznamů:
```json
"choiceApi": [
  {"label": "api_prefix", "url": "https://api.aiscr.cz/id/", "useParent": true},
  {"label": "show_in_AMCR", "url": "https://amcr.aiscr.cz/id/", "useParent": false}
]
```

## Sekce `exportFields`
Konfigurace polí pro export podle entity.

## Další klíče:
- **Maximální počet znaků pro zpětnou vazbu**: `"feedBackMaxLength": 4000`

---

