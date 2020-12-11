# Digitální Archiv 2.x

## Instalace
Aplikace potrebuje nasledujici komponenty:
### JavaSDK 11. 
Pro beh tomcatu a SOLRu  
### SOLR 8.5 . 
Minimalne pozadovana verze SOLRu je 8.0. Je mozne aktualizovat SOLR v ramci jedne hlavni verze. Pri prechodu na dalsi je potreba reindexovat, pripadne zkontrolovat konfiguraci poli.    

[Konfigurovane cores](https://github.com/ARUP-CAS/aiscr-digiarchiv-2/tree/main/solr), kopirovat do solr_home adresare. Adresar se nachazi, pri vychozi instalace SOLRu v /solr_home/server/solr
SOLR bezi v standalone mode. Aplikace pouziva 5 cores:  
  - entities: hlavni index aplikace. Zde jsou indexovane vsechny entities, ktere lze dohledat v rozhrani.
  - soubor:  obsahuje informaci o souborech   
  - heslar: pomocni index s informaci heslaru z AMCR API 
  - translations: index prekladu dat z csv souboru  
  - favorites: drzi informaci o oblinenich polozkach uzivatelu   


### Tomcat 9  
 Aplikace bezi v JAVA kontaineru tomcat. Vyhozi konfigurace maven (pom.xml soubotu) projektu vytvori aplikace v kontextu /amcr, a port 8080. To znamena ze app bude dostupna jako http://localhost:8080/amcr. Toto lze zmenit pomoci "context.name" property v pom.xml

### Nodejs
https://nodejs.org/en/download/  
Minimalne pozadovana verze je 12.   
Nodejs je nutno instalovat pro vytvareni jiz renderovane stranek perzistetnich odkazu na serveru.  
Proces pro generovani renderovanych stranek se spusti, z adresarem webapp ('tomcathome/webapps/amcr') prikazem:
  node server/main.js http://localhost:8080/amcr/  
kde posledni parametr obsahuje lokalni url aplikace pod tomcatem

## Indexace  
Pro indexace prekladu aplikace pouziva generovane csv soubory dostupne na serveru  
/api/index/translations  

Pro indexace entit aplikace pouziva OAI API AMCR.
Full index:  
/api/index/full  

Indexace entit  
/api/index/entities  

Indexace urcite entity  
/api/index/nazev_entity (napriklad /api/index/dokument)  


## Konfigurace
### Server

### Client
`{
  "context": "",
  "isTest": false,
  "defaultLang": "cs",
  "serverUrl": "https://digiarchiv.aiscr.cz/",
  "amcr": "http://localhost:8080/amcr/",

  "mapOptions": {
    "zoom": 8,
    "centerX": 49.803,
    "centerY": 15.496,
    "heatmapOptions": {
      "radius": 0.05,
      "maxOpacity": 0.5,
      "minOpacity": 0.1,
      "scaleRadius": true,
      "useLocalExtrema": false,
      "latField": "lat",
      "lngField": "lng",
      "valueField": "count",
      "gradient": {
        "0.25": "rgb(0,0,255)",
        "0.45": "rgb(0,255,255)",
        "0.65": "rgb(0,255,0)",
        "0.95": "rgb(255,255,0)",
        "1.0": "rgb(255,0,0)"
      }
    }
  },

  "sorts": [
    { "label": "Dle idetifikátoru", "field": "ident_cely asc", "dir": "asc" },
    { "label": "Dle idetifikátoru", "field": "ident_cely desc", "dir": "desc" },
    { "label": "Dle okres + katastr", "field": "okres_sort asc", "dir": "asc", "entity": ["projekt", "akce", "lokalita"] },
    { "label": "Dle okres + katastr", "field": "okres_sort desc", "dir": "desc", "entity": ["projekt", "akce", "lokalita"] },
    { "label": "Dle autora", "field": "autor_sort asc", "dir": "asc", "entity": ["dokument", "knihovna_3d"] },
    { "label": "Dle autora", "field": "autor_sort desc", "dir": "desc", "entity": ["dokument", "knihovna_3d"] },
    { "label": "Dle nalezce", "field": "autor_sort asc", "dir": "asc", "entity": ["samostatny_nalez"] },
    { "label": "Dle nalezce", "field": "autor_sort desc", "dir": "desc", "entity": ["samostatny_nalez"] },
    { "label": "Dle datum nalezu", "field": "datum_nalezu asc", "dir": "asc", "entity": ["samostatny_nalez"] },
    { "label": "Dle datum nalezu", "field": "datum_nalezu desc", "dir": "desc", "entity": ["samostatny_nalez"] },
    { "label": "Dle vedouci akce", "field": "autor_sort asc", "dir": "asc", "entity": ["akce"] },
    { "label": "Dle vedouci akce", "field": "autor_sort desc", "dir": "desc", "entity": ["akce"] },
    { "label": "Dle vedouci projektu", "field": "autor_sort asc", "dir": "asc", "entity": ["projekt"] },
    { "label": "Dle vedouci projektu", "field": "autor_sort desc", "dir": "desc", "entity": ["projekt"] },
    { "label": "Dle data", "field": "rok_vzniku asc", "dir": "asc", "entity": ["dokument", "knihovna_3d"] },
    { "label": "Dle data", "field": "rok_vzniku desc", "dir": "desc", "entity": ["dokument", "knihovna_3d"] },
    { "label": "Dle nazev", "field": "nazev_sort asc", "dir": "asc", "entity": ["lokalita"] },
    { "label": "Dle nazev", "field": "nazev_sort desc", "dir": "desc", "entity": ["lokalita"] },
    { "label": "Dle organizace", "field": "organizace_sort asc", "dir": "asc", "entity": ["dokument", "projekt", "akce", "knihovna_3d"] },
    { "label": "Dle organizace", "field": "organizace_sort desc", "dir": "desc", "entity": ["dokument", "projekt","akce", "knihovna_3d"] }
  ],

  "selRows": [10, 20, 50],
  "defaultRows": 50,

  "entities": ["dokument", "projekt", "akce", "lokalita", "samostatny_nalez", "knihovna_3d"],
  "entityIcons": {
    "dokument": "description", 
    "samostatny_nalez": "location_on",
    "pian": "location_on",
    "knihovna_3d": "3d_rotation",
    "projekt": "dynamic_feed",
    "akce": "brush",
    "lokalita": "tour",
    "let": "flight",
    "ext_zdroj": "source",
    "texty": "subject",
    "foto":"camera",
    "lfoto":"flight",
    "mplany":"map",
    "ddata":"storage"
  },

  "exportRowsLimit": 1000,
  
  "aktivity": {
    "sídlištní": "sidlistni",
    "pohřbívání": "pohrebni",
    "výroba": "vyrobni",
    "těžba": "tezebni",
    "kult": "kultovni",
    "komunikace": "komunikace",
    "deponování": "deponovani",
    "boj": "boj",
    "jiný druh aktivity": "jina",
    "intruze": "intruze"
  },

  "filterFields": [
    {
      "type": "text",
      "field": "f_poznamka"
    },
    {
      "type": "text",
      "field": "f_popis"
    },
    {
      "type": "text",
      "field": "f_podnazev"
    },
    {
      "type": "number",
      "field": "hloubka"
    },
    {
      "type": "date",
      "field": "datum_zverejneni"
    },
    {
      "type": "date",
      "field": "datum_provedeni"
    },
    {
      "type": "date",
      "field": "extra_data_datum_vzniku"
    },
    {
      "type": "date",
      "field": "let_datum"
    },
    {
      "type": "date",
      "field": "datum_nalezu"
    },
    {
      "type": "rok",
      "field": "rok_vzniku"
    },
    {
      "type": "boolean",
      "field": "je_nz"
    },
    {
      "type": "boolean",
      "field": "dok_jednotka_negativni_jednotka"
    }
    
  ],
  
  "user": {
    "jmeno": "Jaroslava Svobodova",
    "prijmeni": ""
  },
  "facets": ["pristupnost", "f_areal", "f_obdobi", "f_aktivita",
    "f_kategorie", "f_druh_nalezu", "f_specifikace", "f_typ_nalezu",
    "f_okres", "f_katastr", "f_typ_vyzkumu", "f_dok_jednotka_typ",
    "f_adb_typ_sondy","f_adb_podnet", "f_pian_typ", "f_pian_presnost", "f_pian_zm10"],

  "dateFacets": ["datum_zverejneni", "datum_provedeni", "extra_data_datum_vzniku", "let_datum", "datum_nalezu"],
  "numberFacets": ["hloubka"],

  "heslarToPole": {
    "areal_druha": "f_areal",
    "druh_lokality_druha": "f_druh_lokality",
    "typ_dokumentu": ["f_typ_dokumentu", "kategorie_dokumentu"],
    "organizace": "f_organizace",
    "obdobi_druha": "f_obdobi",
    "aktivity" : "f_aktivita",
    "objekt_druh": "f_druh_nalezu",
    "predmet_druh":"f_druh_nalezu",
    "zachovalost": "f_zachovalost",
    "rada": "f_rada",
    "typ_nalezu": "f_typ_nalezu",
    "material_dokumentu": "f_material_dokumentu",
    "jazyk_dokumentu": "f_jazyk_dokumentu",
    "posudek": "f_typ_dokumentu_posudek",
    "ulozeni_originalu": "f_ulozeni_originalu",
    "typ_pian": "f_pian_typ",
    "kulturni_pamatka": "f_kulturni_pamatka",
    "typ_projektu": "f_typ_projektu",
    "typ_akce_druha": ["f_hlavni_typ", "f_vedlejsi_typ"],
    "typ_dj": "f_dok_jednotka_typ",
    "presnost": "f_pian_presnost",
    "tvar": "f_tvar",
    "pocasi": "f_let_pocasi",
    "objekt_kategorie": ["f_kategorie", "nalez_kategorie"],
    "podnet": "f_adb_podnet",
    "typ_sondy": "f_adb_typ_sondy",
    "typ_lokality": "f_typ_lokality",
    "specifikace_objektu_druha": "nalez_kategorie",
    "predmet_kategorie": "nalez_kategorie"
  },
  "urlFields": ["f_organizace", "f_rok_vzniku", "f_okres", "f_katastr", "f_obdobi",
      "f_areal", "f_aktivita", "f_druh_lokality", "f_druh_nalezu", "f_autor", "f_vedlejsi_typ", "f_hlavni_typ",
      "f_material_dokumentu", "f_jazyk_dokumentu", "rada", "kategorie_dokumentu",
      "pristupnost", "kategorie","f_typ_dokumentu", "pian_id", "obdobi_poradi",
      "extra_data_datum_vzniku", "datum_zverejneni", "rok_vzniku", "komponenta_dokument_obdobi",
      "vyskovy_bod.typ", "let_letiste_start", "let_letiste_cil", "extra_data_format", "let_organizace",
      "let_pocasi", "let_dohlednost", "tvar_tvar", "typ", "f_zachovalost", "f_nahrada", "f_zeme", "f_typ_lokality",
      "f_typ_projektu", "inv_cislo", "predano_organizace"
    ]
}
`
## Hledani
