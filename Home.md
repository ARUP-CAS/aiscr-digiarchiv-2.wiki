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
[server_config](https://github.com/ARUP-CAS/aiscr-digiarchiv-2/blob/main/web/src/main/resources/cz/inovatika/arup/digiarchiv/web/server_config.json)  

Nekolik konfiguracnich klicu:
      `

      "solrhost": "http://localhost:8983/solr/",   // URL adresa SOLRu   
      "solrRels" : "http://localhost:8983/solr/", // URL adresa SOLRu pro core soubor. Dava moznost rozdelit na dva servery   
    
      "OAI": {  // Tady jsou grupovane vlastno pro indexace   
         "url": "https://api.aiscr.cz/dapro/oai",  // URL adresa OAI service v AMCR API serveru   
         "sets": ...   
       },  
  
       "imagesDir": "/home/alberto/Projects/ARUP/data/",   // Slozka obsahujuci originalni soubory   
       "thumbsDir": "/home/alberto/.amcr/thumbs/",  // Slozka obsahujuci generovane nahledy    
       "thesauriDir": "/home/alberto/.amcr/thesauri/",  // Slozka obsahujici csv soubory pro preklady      
       "dynamicThumbs": false,  // Maji li se generovat nahledy dynamicky, v pripade ze nexistuje. Muze zpusobit zpomaleny serveru pro moc velke soury   
       "thumbWidth": 100, // Sirka nahledu v seznamu vysledku   
       "thumbHeight": 100, // Vyska nahledu v seznamu vysledku   
       "mediumHeight": 1000,  // Vyska nahledu v dialogu prochazeni souboru   
       "watermark.alpha": 0.5, // Uroven pruhlednosti generovaneho watermark  
       "sessionTimeout": 300, // Timeout ve vterinach pro odhalseni uzivatele  
       "indexSecLevel": "E",  // Minimalni pristupnost prihlaseneho uzivatele pro indexaci  

  "translations": {  
    "jazyk_dokumentu": {  
      "heslar": "jazyk_dokumentu",  
      "label": "caption"  
    },  
    "typ_dokumentu": {  
      "heslar": "typ_dokumentu",  
      "label": "caption"  
    },  
    ...
  },

  "amcrapi": {
    "url":"http://api.archeologickamapa.cz/xmlrpc/0/?t=600",
    "user": "",
    "pwd": ""
  },
  "indexFieldsByType": {
    "dokument": [
      "ident_cely",
      
        "typ_dokumentu",
        "material_originalu",
        "rada",
        "autor",
        "rok_vzniku",
        "organizace",
        "datum_zverejneni",
        "jazyk_dokumentu",
      
        "ulozeni_originalu",
        "child_soubor",
        "kategorie",
        "soubor_nazev",
        "soubor_uzivatelske_oznaceni",
        "jednotka_dokumentu_ident_cely",
        "jednotka_dokumentu_vazba_akce",
        "komponenta_parent",
        "komponenta_ident_cely",
        "komponenta_areal",
        "nalez_druh_nalezu",
        "nalez_kategorie",
        "nalez_specifikace",
        "f_aktivita",
        "pian_id",
      "popis",
      "poznamka", "typ_dokumentu_posudek","oznaceni_originalu", "extra_data_region"
      
    ],

    "akce": [
      "ident_cely",
      "poznamka",
      "okres",
      "katastr",
      "dalsi_katastry",
      "vedouci_akce",
      "organizace",
      "organizace_ostatni",
      "vedouci_akce_ostatni",
      "hlavni_typ",
      "vedlejsi_typ",
      "datum_zahajeni_v",
      "datum_ukonceni_v",
      "lokalizace",
      "ulozeni_nalezu"
    ],
    "lokalita": [
      "ident_cely",
      "okres",
      "katastr",
      "dalsi_katastry",
      "typ_lokality",
      "vedouci_akce",
      "vedlejsi_typ",
      "vedouci_akce_ostatni",
      "organizace_ostatni",
      "nazev",
      "druh",
      "popis",
      "poznamka"
    ],
    "projekt": [
      "ident_cely",
      "typ_projektu",
      "okres",
      "katastr",
      "dalsi_katastry",
      "podnet",
      "lokalita",
      "parcelni_cislo",
      "planovane_zahajeni",
      "vedouci_projektu",
      "organizace_prihlaseni",
      "uzivatelske_oznaceni",
      "kulturni_pamatka",
      "nkp_cislo",
      "nkp_popis"
    ],
    "samostatny_nalez": [
      "ident_cely",
      "inv_cislo",
      "okres",
      "hloubka",
      "nalezove_okolnosti",
      "obdobi",
      "presna_datace",
      "druh",
      "specifikace",
      "poznamka",
      "nalezce",
      "predano_organizace",
      "katastr",
      "lokalizace",
      "projekt_id"
    ]
  },
  "kategoriet": {
    "nálezová zpráva": "texty",
    "příloha NZ/ZAA": "texty",
    "expertní posudek": "texty",
    "restaurátorská zpráva": "texty",
    "investorská zpráva": "texty",
    "hlášení/ZAA": "texty",
    "text jiný": "texty",
    "kresba předmětu": "texty",
    "data analytická": "ddata",
    "data geodetická": "ddata",

    "data geofyzikální": "ddata",
    "data GPS": "ddata",
    "data terénního výzkumu": "ddata",
    "data vektorového plánu": "ddata",
    "foto krajiny": "foto",
    "foto lokality": "foto",
    "foto výzkumu/sondy": "foto",
    "foto osobní": "foto",
    "foto osobní (mimo ter. výzkum)": "foto",
    "foto pracovní": "foto",
    "foto objektu": "foto",
    "foto předmětu": "foto",
    "foto mikro": "foto",
    "foto konzervace": "foto",
    "foto události": "foto",

    "letfoto krajiny": "lfoto",
    "letfoto lokality": "lfoto",
    "letfoto výzkumu": "lfoto",
    "letfoto vegetačních příznaků": "lfoto",
    "letfoto půdních příznaků": "lfoto",
    "letfoto sněžných příznaků": "lfoto",
    "letfoto stínových příznaků": "lfoto",

    "plán regionu": "mplany",
    "plán lokality": "mplany",
    "plán výzkumu": "mplany",
    "plán sondy": "mplany",
    "plán objektu": "mplany",
    "mapa": "mplany",
    
    "3D – textura": "ddata3d",
    "3D – rekonstrukce": "ddata3d",
    "3D – dokumentace": "ddata3d",
    
    "-": "neuvedeno"
  },
  
  "pasSecuredFields": ["lokalizace", "katastr"]
}
`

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
