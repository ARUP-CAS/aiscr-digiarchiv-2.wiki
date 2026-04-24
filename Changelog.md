Tato stránka popisuje změny provedené v aplikaci v rámci jednotlivých nasazených verzí.

Jednotlivé verze odpovídají oficiálním release v: https://github.com/ARUP-CAS/aiscr-digiarchiv-2/releases

Aktuální verze aplikace je vždy evidována v: https://github.com/ARUP-CAS/aiscr-digiarchiv-2/blob/main/web/src/main/ng/src/app/components/footer/footer.component.html

# v4.0.3
- Nová funkce pro uvedení systému do stavu řízené odstávky.
- Doplnění filtrační facety "Nález - kategorie"
- Doplnění možnosti stáhnout CSV s přehledem obsažených záznamů (funkce pro uživatele s oprávněním archiváře).
- Úprava nastavení oprávnění při přístupu k nálezům přes API (příprava pro novou integraci se systémem Museion).
- Doplnění copyright informací k mapovým podkladům.
- Oprava varovných hlášek v mapovém okně při použití Open Street Maps
- Oprava chyby při načítání napojených externích zdrojů.
- Oprava výchozího zobrazení statistik.
- Oprava chyby při sledování data poslední indexace.
- Oprava chyby, kdy mapa načítala obsah bez indikace aktivity.
- Přechod na pevné verze nastavení systémových závislostí a aktualizace knihoven.
- Úpravy README a dokumentace.
- Doplnění instrukcí pro AI asistenty.

# v4.0.2
- Úprava chování automatických aktualizací, doplnění automatizace release procesu a průběžná aktualizace knihoven.
- Doplnění statistik o počtech záznamů pro archiváře a administrátory.
- Oprava exportu z mapového prostředí.
- Oprava chování stránkování ve čtečce dokumentů.
- Oprava chyby filtrace ve statistikách.

# v4.0.1
- Oprava chyby v uplatnění anglických překladů pro heslář krajů.
- Oprava chyby v načítání souvisejících záznamů pro externí zdroje.
- Doplnění chybějícího data poslední změny pro PIAN, dokumentační jednotky, komponenty a části dokumentů.
- Oprava chyby zobrazení odkazů na persistentní stránku u některých typů záznamů.
- Opravy chyb responsivního chování.
- Odstranění duplicitního nastavení stránky ve čtečce a optimalizace chování na první a poslední stránce dokumentu.
- Oprava chyb grafiky při zobrazení souvisejících záznamů u některých persistentních stránek.
- Oprava chyby indexačního skriptu, způsobující neúplnou indexaci v důsledku nekonzistentního chování repozitáře Fedora.
- Navrácení informačního sdělení o neexistujícím záznamu na persistentní stránce.
- Oprava formátování datumů používaných ve filtracích.
- Oprava ovládání domovské stránky na dotykových zařízeních.
- Oprava posunu seznamu výsledků při přechodu z domovské stránky na dotykových zařízeních.
- Oprava problémů s exportem PIAN.
- Oprava nefunkční filtrace ve facetách podle názvu hesla.
- Oprava indexace pro neodeslané projekty a smazané záznamy.
- Úprava chování statistik, nastavení výchozí filtrace a odstranění minimálního data pro dostupnost dat.
- Oprava skrývání katastrů, kdy se místo prázdné hodnoty vypisovalo "undefined".


# v4.0.0
- Kompletní aktualizace Angular, Solr a všech souvisejících komponent (vč. backend) na aktuální verze.
- Zcela revidovaný design uživatelského rozhraní s využitím nejnovějších knihoven a standardů.
- Dokumenty nově rozlišovány ikonami podle kategorie, a to v souladu s kategorizací na homepage.
- Rozšíření popisu zobrazených výsledků v mapě pro snazší orientaci.
- Doplnění zobrazení aktivních filtrů v seznamu výsledků v mapě.
- Optimalizace stability aplikace v souvislosti s aktivním vytěžováním a sklízením obsahu.
- Oprava chyby při mazání aktivních filtrů při využití filtrů z menu Obvyklé dotazy.
- Oprava chyby v načítání náhledů souvisejících samostatných nálezů v projektech.
- Oprava chyb v indexaci záznamů, způsobující neaktuálnost některých záznamů.
- Oprava chyby v zobrazení souvisejících externích zdrojů v mapovém zobrazení, způsobující duplikaci zdroje.
- Oprava chyby při opakovaném zapnutí a vypnutí zobrazení záznamů v mapě.
- Oprava chyb vazeb mezi externími zdroji a záznamy, způsobující zobrazování nesprávných údajů.
- Oprava chyby zabezpečení pro skrývání polohy samostatných nálezů.
- Početné drobné úpravy a opravy.

**OAI-PMH API (více viz https://api.aiscr.cz/)**
- Pokud není specifikován konkrétní endpoint, nově vždy přesměrovává na nejnovější (aktuálně v2.2).
- Opravy a doplnění údajů o verzi metadatového schématu v Identify a ListMetadataFormats.
- Doplnění subsetů pro dílčí hesláře.

# v3.1.3
- Změny OAI-PMH API (v2.2), indexace a zobrazení záznamů spojené s novou verzí AMČR (v1.1.5). Více viz: https://api.aiscr.cz/
- Oprava chyby exportu z mapy, která vedla k prázdnému exportu.
- Oprava chyby zobrazení popisků horizontální osy ve statistikách.
- Oprava chyby zobrazení PIAN s přesností na katastr (skrytí polygonů; viditelný je pouze centroid).
- Oprava chyby uložení výchozího řazení záznamů.
- Optimalizace chování mapy při opětovném otevření s již nastaveným mapovým filtrem.
- Oprava chyby zobrazení PIAN na stránce persistentního odkazu.
- Skrytí primárního EPSG pro dokumenty, pokud nejsou k dispozici data geometrie.
- Oprava chyby zobrazení katastrů u projektů.
- Oprava rozlišování null a false hodnot při vyhledávání.
- Oprava facety Kraj pro samostatné nálezy.
- Drobné optimalizace konfiguračních souborů.

# v3.1.2
- Aplikace si nyní pro přihlášené uživatele pamatuje poslední nastavení řazení a počet záznamů na stránce pro daný typ záznamu.
- Nově je dostupná faceta "Obvyklé dotazy", kde budou postupně přibývat časté dotazy, které vyžadují komplexnější zadání.
- Optimalizace a úpravy serverové komunikace pro zamezení časté nedostupnosti aplikace.
- Oprava chybného překryvu nastavení vrstev v mapě při otevřeném detailu záznamu.
- Oprava chyby zobrazení navázaných záznamů při zobrazení detailu v mapě.
- Oprava chyby vyhledávání fulltextem v dalších vedoucích akce.
- Oprava chyby zobrazení náhledů pro některé dokumenty.
- Oprava chyby tisku u některých záznamů.
- Oprava chyby exportu při nedefinovaném typu záznamu.

# v3.1.1
- Celkové odladění chování mapy a odstranění nedostatků předchozí verze.
- Revize vyhledávání (chování facet i fulltextu).
- Změny OAI-PMH API (v2.1), indexace a zobrazení záznamů spojené s novou verzí AMČR (v1.1.0). Více viz: https://api.aiscr.cz/
- Oprava problémů s načítáním většího počtu souvisejících záznamů a jejich řazením.
- Ladění zobrazovaní a chování statistik.
- Zpětné doplnění statistik od listopadu 2024.
- Oprava chyby listování v API při využití parametru from.
- Oprava zobrazení komponent.
- Oprava filtrace podle vedoucího neidentifikované akce.
- Opravy zabezpečení a aktualizace knihoven.
- Revize fungování indexeru a jeho nastavení.

# v3.1.0
- Doplněna lišta pro nastavení nepovinných cookies.
- Přidána možnost zobrazit základní statistické údaje o jednotlivých záznamech (počty zobrazení a stažení).
- Komplexní optimalizace mapy a jejího chování.
- Přidána možnost přístupu ke všem dokumentům pro vybrané organizace (zejména Národní památkový ústav).
- Doplněna možnost vypsat textovou citaci pomocí tlačítka u každého záznamu.
- Doplněno automatické vyplňování údajů u komentáře pro přihlášené uživatele.
- Výstupy OAI-PMH API nově formátovány pomocí šablony do HTML pro snadnější čtení uživatelem.
- Oprava a sjednocení názvů stránek v prohlížeči.
- Opraven export prostorových dat.
- Oprava setů dokument a knihovna_3 v OAI-PMH API.
- Odstraněny problémy načítáním externích zdrojů s mnoha napojenými záznamy.
- Sjednocení zobrazených ovládacích tlačítek při zobrazení landing page persistentních odkazů.
- Oprava zobrazení chybného náhledu, pokud má dokument více souborů.
- Opravy OAI-PMH API spojené s jeho registrací a validací.
- Opravy drobných chyb ve vyhledávání.
- Opravy responzivity a zobrazení webu na mobilních zařízeních.
- Opravy číslování stránek při stahování přes API endpoint.
- Oprava stahování souborů přes API endpoint pro Knihovnu 3D.
- Drobné opravy zobrazení záznamů a údajů o nich.
- Oprava řazení ve facetě Nález - druh tak, aby byly odlišeny dílčí hesláře pro objekty a předměty.
- Úpravy backend a indexace dat.

# v3.0.2
- Doplněn endpoint pro stahování souborů na základě odkazů dostupných v OAI-PMH API. Podrobnější dokumentace bude doplněna na web https://api.aiscr.cz/.
- Odstraněno zpoždění při otevření mapy z konkrétního záznamu a chyba načtení všech prvků mapy až po prvním pohybu.
- Doplněn progress bar při přípravě exportu pro lepší indikaci aktivity.
- Opravena chyba zobrazení některých katastrů ve facetové filtraci.
- Opraven problém s odlišnou aplikací prostorového filtru v mapě a mimo ni.
- Opravena chyba při otevření mapy přímo z homepage.
- Vylepšené chování aplikace rychlých filtrů ze seznamu výsledků u mapy.
- Doplněna informace o nedostupném přihlášení, pokud probíhá odstávka AMČR či je z jiných důvodů přihlášení nefunkční.
- Do menu doplněn přímý odkaz do správy uživatelského účtu v AMČR pro přihlášeného uživatele.
- Lepší znázornění směru řazení v nabídce.
- Oprava chování pro záznamy s velkým množstvím připojených dokumentů.
- Oprava výpisu citací pro externí zdroje.
- Aktualizace používaných knihoven a zabezpečení.

# v3.0.1
- Úprava nástroje pro generování náhledů a doplnění všech chybějících náhledů
- Doplnění správného načítání okresů pro další katastry záznamů
- Při chybném dotazu nyní aplikace vrátí chybovou hlášku místo nekonečného načítání
- Možnost reindexovat data od zvoleného data a času
- Doplnění prokliku na changelog přes číslo verze v zápatí stránky
- Opravy rozhraní a zobrazení údajů v záznamech
- Opravy aktualizace navázaných záznamů po editaci v AMČR
- Oprava odkazu pro reset hesla
- Opravy filtrů bez bez hesláře
- Opravy exportů (vč. prostorových dat z mapy)
- Opravy chování heatmapy
- Oprava chyby při stahování velkých souborů
- Oprava chybného zobrazení překladů ve filtrech
- Oprava chyby zobrazení dokumentů 3D v mapě
- Opravy zabezpečení

# v3.0.0
- Kompletní přepracování aplikace v souvislosti s nasazením webové AMČR
- Přepracovaná indexační služba nově využívající repozitář Fedora
- Integrace OAI-PMH API (viz https://api.aiscr.cz/) nahrazující starší samostatné řešení
- Přemapování názvů polí v indexu SOLR tak, aby lépe odpovídala zdrojovým datům
- Nová autentizační služba napojená na autentizační API AMČR
- Drobné úpravy a vylepšení v souvislosti se změnami AMČR
- Přesun nápovědy pod https://amcr-help.aiscr.cz/digiarchiv/
- Opravy chyb zobrazení a zabezpečení
- Aktualizace užívaných knihoven

# v2.1.6
- Oprava umístění kódu Google Analytics
- Aktualizace adres mapových podkladů ČÚZK
- Oprava fungování aktivního prostorového filtru při zavření mapy
- Oprava zobrazení počtu souvisejících záznamů

# v2.1.5b
- Zajištění archivace v Zenodo a doplnění DOI.

# v2.1.5a
- Doplněna preferovaná citace zdrojového kódu.

# v2.1.5
- Opraveno chybné zobrazení souvisejících záznamů pro ADB a PIAN.
- Opraveno chybné zobrazení roku dokumentu u souvisejících záznamů.
- Opravena chyba zalamování v prohlížečích Chrome a Edge.
- Optimalizace zabezpečení citlivých dat.
- Optimalizace pozicování tooltipů pro facety.
- Provedena aktualizace vybraných knihoven.

# v2.1.4
- Opraveno nekonečné načítání stránky, pokud je související záznam nepřístupný.
- Opraveno zobrazení souvisejících záznamů při zobrazení záznamu z mapového prostředí.
- Opravena chyba zobrazení při nevyplněném roku vzniku dokumentu.
- Optimalizace nastavení pro generování náhledů.

# v2.1.3
- Opraveno zabezpečení při zobrazování katastrů.
- Opraveno zobrazení poznámky a hloubky u samostatných nálezů.

# v2.1.2
- Zajištěno bezproblémové načítání položek s velkým množstvím souvisejících záznamů.
- U záznamů se nově vypisují pouze unikátní názvy katastrálních území a duplicity jsou skryté.
- Vyřešen problém s chybějícími náhledy u některých dokumentů.
- Opraveny některé chyby zobrazení persistentních stránek záznamů.
- Doplněny anglické překlady pro názvy vrstev mapy.
- Opravena chyba způsobující problémy s vyhledáváním podle některých ID.
- Opraveno chybné zobrazení nepotvrzených PIAN.
- Aktualizace systémových součástí (přechod na Angular v14).
- Oprava překladů při užití některých in-line filtrů.
- Skryta faceta kulturní památka z důvodu nerelevantních hodnot pro uživatele.

# v2.1.1
- Opraveny chyby v překladech hesláře posudků.
- Opravena doporučená citace při stahování foto samostatného nálezu.
- Opraveny oddělovače jmen v doporučené citaci.
- Opravena indexace dokumentačních jednotek a komponent na základě viditelnosti nadřazeného záznamu.
- Odstraněn problém v poli "Vyhledejte pojem v heslářových filtrech", kdy nedocházelo k resetu výběru při smazání vloženého textu.
- U dokumentů bez náhledu nově zobrazována ikona, aby byl umožněn proklik na stažení souboru, který nemá náhledy.

# v2.1.0
**Úprava mapového prostředí**
- Došlo k zásadní optimalizaci rychlosti načítání a odezvy mapy.
- Mapa se nově zobrazuje ve třech úrovních podle počtu záznamů - heatmapa, clustering a plné zobrazení.
- Při zobrazení heatmapy a clusteringu nejsou na mapě přímo zvýrazněné jednotlivé záznamy z menu s výsledky (lze na ně přejít kliknutím na daný záznam) a listování nijak neovlivňuje zobrazení dat.
- Při plném zobrazení jsou zobrazeny nejen bodové prvky a středy linií/ploch, ale též tvary geometrií, které reprezentují.
- Nově je možno volit podkladové vrstvy mapy (Základní mapy, Ortofoto, DMR 5G), vč. překryvů katastrální a parcelní mapou.
- Došlo k reorganizaci umístění ovládacích prvků (nově organizovány v záhlaví mapy).
- Bylo optimalizováno responsivní chování tak, aby mapu bylo možné efektivně používat i na mobilních zařízeních.
- V souvislosti s úpravou responsivity je ve výchozím režimu skryto menu Filtrace/Výsledky. Menu nově překrývá mapu, proto při procházení mohou být v menu zobrazeny i výsledky viditelné až po skrytí menu či posunu mapy.
- Obsah mapy jde nově exportovat ve formátech GeoJSON, WKT a GML, a to pomocí příslušeného tlačítka "Exportovat seznam" u mapy.
- V tooltipu PIAN se zobrazuje počet navázaných záznamů.
- Pokud je na z mapy zvolený prvek připojen jediný záznam, automaticky se otevře jeho detail.
- Byla výrazně zvýšeno maximální měřítko pro přiblížení mapy.

**Úpravy zobrazení záznamů**
- U každého záznamu je nově možné poslat zpětnou vazbu. Je tak možné upozorňovat správce na chyby či potřebu doplnění konkrétních záznamů.
- Tlačítko “Odkaz” u každého záznamu bylo doplněno o možnost prokliku do API AIS CR. Upozorňujeme, že plné zobrazení všech záznamů obsahuje pouze nativní formát AMČR (oai_amcr).
- Každý záznam je nově opatřen v pravém horním rohu informací o datu poslední změny. Výchozí řazení je nastaveno nově podle tohoto atributu sestupně.
- U samostatného nálezu se nyní zobrazuje též kategorie nálezu a souřadnice (pokud jsou danému uživateli přístupné).
- Při přechodu na persistentní odkaz a při tisku přes odpovídající tlačítka je nyní zachován zvolený jazyk rozhraní a nedochází k přepnutí na výchozí jazyk.
- Na cílové stránce persistentního odkazu se nyní zobrazují nadřazené záznamy u všech typů entit (tj. včetně komponent, ADB apod.).
- Bylo optimalizováno řádkové zobrazení záznamů.

**Úpravy vyhledávání**
- Ve facetové filtraci je nyní možno jednotlivá hesla řadit podle četnosti, abecedně nebo podle pořadí v hesláři.
- Byl sjednocen princip vyhledávání přes pole "Zadejte vyhledávací dotaz" a "Filtrovat podle pole bez hesláře". Za oddělovače slov jsou nyní považovány pouze mezery, lze proto např. identifikátory záznamů vyhledávat i bez užití uvozovek.
- Byla zrušena nestandardní faceta "Kategorie dokumentu" a nahrazena běžnými facetami "Dokument - kategorie" a "Dokument - typ"

**Dílčí úpravy uživatelského prostředí**
- Organizace jsou nyní na všech relevantních místech zobrazovány plnými oficiálními názvy.
- V zápatí nově referujeme na záznam o Digitálním archivu v indexu re3data provozovaným v rámci DataCite.
- Každá volba typu záznamu (Dokumenty, Projekty, Akce…)  je nyní na úvodní stránce i na stránce s výsledky opatřena vysvětlujícím textem v tooltipu (zobrazí se po najetí myši).
- Došlo k ladění grafického rozhraní (sjednocení výšek záhlaví, zmenšení zbytných mezer apod.).

**Úpravy backend**
- Externí zdroj byl pro účely indexace rozdělen na jednotlivá pole.
- Byly důsledně odděleny klíče pro tvorbu překladů interface.
- Byl změněn algoritmus indexace pro fulltextové vyhledávání ze StandardTokenizerFactory na WhitespaceTokenizerFactory.

**Opravy chyb**
- Byly opraveny oddělovače ve výpisu zahrnutých externích posudků u dokumentů.
- Byla odstraněna chyba, kdy mohlo docházet k neočekávanému chování při vyhledávání podle přesného datumu.
- Bylo opraveno generování náhledů pro obrázky s průhledným pozadím.
- Byly odstraněny dílčí problémy v konfiguračních souborech.

# v2.0.7
- Byl opraven response header pro stahované soubory.

# v2.0.6
- U samostatných nálezů byla doplněna faceta pro filtraci podle orhanizace.
- Byla vyřešena chyba, kdy se nezobrazovala třetí fotografie u samostatných nálezů.

# v2.0.5
- Byl vyřešen problém s chybným ořezem náhledů dokumentů.
- V mobilním zobrazení byla doplněna chybějící položka "Registrovat uživatele".
- Byl odstraněna chyba, kdy se u samostatných nálezů indexovala pouze první fotografie.
- Byl vyřešen problém s grafickým chováním facet při zobrazení dlouhých názvů a rolování.
- Byly odstraněny dílčí nedostatky v responsivním chování.
- Byl vyřešen problém, kdy docházelo k zacyklení přihlašovací obrazovky při zadání nesprávných údajů.
- Byla změněna ikona pro filtraci.
- Došlo ke grafickému sjednocení nadpisů.
- Byla vyřešena chyba v indexaci projektů.

# v2.0.4
- Byla odstraněna chyba, kdy nebylo zobrazeno tlačítko "Zobrazit v mapě" u samostatných nálezů.
- Byla odstraněna chyba způsobující problém s přihlášením na stránce persistentního odkazu.
- Byly odstraněny problémy se zobrazováním náhledů u samostatných nálezů.

# v2.0.3
- Byla odstraněna chyba, která způsobovala opakované zobrazení neidentifikovaných akcí.

# v2.0.2
- Byla odstraněna chyba v přístupnosti samostatných nálezů.

# v2.0.1
- Byla odstraněna chyba v syntaxi výstupů ve formátu BibTeX.