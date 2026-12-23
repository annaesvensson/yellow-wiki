# Wiki 1.0.2

Wiki för din webbplats. Tillägg för Yellow. Utvecklad av Anna Svensson.

<p align="center"><img src="screenshot.png" alt="Skärmdump" /></p>

## Hur man installerar ett tillägg

[Ladda ner ZIP-filen](https://github.com/annaesvensson/yellow-wiki/archive/refs/heads/main.zip) och kopiera den till din `system/extensions` mapp. [Läs mer om tillägg](https://github.com/annaesvensson/yellow-update/tree/main/readme-sv.md).

## Hur man använder en wiki

Wikin finns på din webbplats som `http://website/wiki/`. För att skapa en ny wikisida, lägg till en ny fil i wiki-mappen. Ställ in `Title` och andra [sidinställningar](https://github.com/annaesvensson/yellow-core/tree/main/readme-sv.md#inställningar-page) högst upp på en sida. Använd `Tag` för att gruppera liknande sidor.

Om du vill redigera wikisidor i en [webbläsare](https://github.com/annaesvensson/yellow-edit/tree/main/readme-sv.md) kan du göra detta på din webbplats på `http://website/edit/wiki/`. Om du vill redigera wikisidor i en [textredigerare](https://github.com/annaesvensson/yellow-core/tree/main/readme-sv.md), ta en titt på `content/2-wiki` mappen. Här är några tips. Högst upp på en sida kan du ändra `Title` och andra [sidinställningar](https://github.com/annaesvensson/yellow-core/tree/main/readme-sv.md#inställningar-page). Nedan kan du ändra text och bilder. [Läs mer om textformatering](https://github.com/annaesvensson/yellow-markdown/tree/main/readme-sv.md).

## Hur man anpassar en wiki

Du kan anpassa utseendet på din webbplats med HTML och CSS. HTML för wikistartsidan kan anpassas i filen `system/layouts/wiki-start.html`, CSS kan anpassas i det aktuella temat. [Läs mer om HTML och CSS](https://github.com/annaesvensson/yellow-core/tree/main/readme-sv.md#hur-man-anpassar-html-och-css).

## Hur man visar wikiinformation

Du kan använda förkortningar för att visa information om wikin:

`[wikiauthors]` för en lista över författare  
`[wikitags]` för en lista med taggar  
`[wikipages]` för en lista med sidor, alfabetisk ordning  

Följande argument är tillgängliga:

`StartLocation` = plats för wikistartsida, `auto` för automatisk detektering  
`ShortcutEntries` = antal inlägg att visa per förkortning, 0 för obegränsad  
`FilterTag` = visa sidor med en specifik tagg, endast `[wikipages]`  

## Exempel

Innehållsfil för wikin:

    ---
    Title: Wiki exempelsida
    Layout: wiki
    Tag: Exempel
    ---
    Detta är en exempelsida.

    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut 
    labore et dolore magna pizza. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris 
    nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit 
    esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt 
    in culpa qui officia deserunt mollit anim id est laborum.

Innehållsfil för wikin:

    ---
    Title: Kaffe är bra för dig
    Layout: wiki
    Tag: Exempel, Kaffe
    ---
    Kaffe är en dryck gjord av rostade bönor från kaffeplanten.
    
     1. Börja med färskt kaffe. Kaffebönor börjar tappa kvalitet direkt efter
        rostning och malning. Du får det bästa kaffe när de nymalda bönorna 
        bearbetas omedelbart.
     2. Brygg en kopp kaffe. Kaffe kan tillagas med olika metoder och 
        ytterligare smakämnen som mjölk och socker. Det finns espresso, 
        filterkaffe, fransk press, italiensk moka, turkiskt kaffe och många 
        fler. Hitta din favoritsmak,
     3. Njut. 

Innehållsfil med wikiinformation:

    ---
    Title: Översikt
    ---
    ## Sidor

    [wikipages]

    ## Taggar

    [wikitags]

Visa lista med sidor, olika antal inlägg:

    [wikipages /wiki/ 0]
    [wikipages /wiki/ 3]
    [wikipages /wiki/ 10]

Visa lista med sidor, med en specifik tagg:

    [wikipages /wiki/ 0 kaffe]
    [wikipages /wiki/ 0 mjölk]
    [wikipages /wiki/ 0 exempel]

Skapa länkar till wikin:

    [Se alla sidor](/wiki/special:pages/)
    [Se senaste ändringarna](/wiki/special:changes/)
    [Se sidor av Anna Svensson](/wiki/author:anna-svensson/)
    [Se sidor om kaffe](/wiki/tag:kaffe/)
    [Se wiki exempelsida](/wiki/wiki-exempelsida)

Konfigurera wikiadress i systeminställningar, URL identifieras automatiskt:

    WikiStartLocation: auto
    WikiNewLocation: @title

Konfigurera wikiadress i systeminställningar, URL med undermapp för författare:

    WikiStartLocation: /wiki/
    WikiNewLocation: /wiki/@author/@title

Konfigurera wikiadress i systeminställningar, URL med undermapp för kategorisering:

    WikiStartLocation: /wiki/
    WikiNewLocation: /wiki/@tag/@title

## Inställningar

Följande inställningar kan konfigureras i filen `system/extensions/yellow-system.ini`:

`WikiStartLocation` = plats för wikistartsida, `auto` för automatisk detektering  
`WikiNewLocation` = plats för nya wikisidor, [stödda platshållare](#inställningar-placeholders)  
`WikiShortcutEntries` = antal inlägg att visa per förkortning, 0 för obegränsad  
`WikiPaginationLimit` = antal inlägg att visa per sida, 0 för obegränsad  

<a id="inställningar-placeholders"></a>Följande platshållare för nya wikisidor stöds:

`@title` = namn på sidan  
`@author` = sedans författare  
`@tag` = taggar för kategorisering av sidan  

<a id="inställningar-files"></a>Följande filer kan anpassas:

`content/shared/page-new-wiki.md` = innehållsfil för ny wikisida i [webbläsaren](https://github.com/annaesvensson/yellow-edit/tree/main/readme-sv.md)  
`system/layouts/wiki-start.html` = layoutfil för wikistartsida  
`system/layouts/wiki.html` = layoutfil för enskild wikisida  
