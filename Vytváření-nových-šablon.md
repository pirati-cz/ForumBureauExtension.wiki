Šablony jsou definovány jako textové soubory. Takový textový soubor je načten do pole pro nový příspěvek a první řádek je použit jako předmět příspěvku.

**Šablony jsou plně funkční, pokud jsou psány v jazyce [XML](https://cs.wikipedia.org/wiki/Extensible_Markup_Language) podle pokynů níže.**

_Momentálně jsou všechny šablony umístěny na [Padu](https://pad.pirati.cz/), kde klikněte na tlačítko "New Pad". Otevře se vám textový editor, kde šablonu vytvoříte._

0. **Příprava šablony**     
Zkopírujte si do Padu následující text:     
>`<sablona>`    
` `    
`</sablona>`    
     
***

1. **Předmět příspěvku**    
Mezi `<sablona>` a `</sablona>` přidejte `<predmet>`,`</predmet>` a mezi ně napište předmět příspěvku:     
>`<predmet>Předmět příspěvku</predmet>`       

***

2. **Obsah příspěvku**     
Pod `<predmet>Předmět příspěvku</predmet>` přidejte:     
>`<obsah>Obsah příspěvku</obsah>`     
      
***

3. **Anketa**    
Šablony umožňují předvyplnit anketu na fóru. Pro použití ankety přidejte blok: 
>`<anketa>`      
` `        
`</anketa>`     
    
Dovnitř bloku `<anketa></anketa>` můžete vložit následující pole:    
>`<otazka>O navrženém usnesení hlasuji:</otazka>`     
![](https://github.com/pirati-cz/ForumBureauExtension/raw/master/docs/templates_compose_anketa1.png)    
     
>`<moznost>PRO</moznost>`    
`<moznost>PROTI</moznost>`    
`<moznost>Zdržuji se</moznost>`    
![](https://github.com/pirati-cz/ForumBureauExtension/raw/master/docs/templates_compose_anketa2.png)    
    
>`<max-pocet-moznosti>1</max-pocet-moznosti>`     
![](https://github.com/pirati-cz/ForumBureauExtension/raw/master/docs/templates_compose_anketa3.png)    
    
>`<delka-trvani>2</delka-trvani>`    
![](https://github.com/pirati-cz/ForumBureauExtension/raw/master/docs/templates_compose_anketa4.png)    
    
>`<povolit-zmenu-hlasu>ano</povolit-zmenu-hlasu>`    
![](https://github.com/pirati-cz/ForumBureauExtension/raw/master/docs/templates_compose_anketa5.png)    
    
>`<zobrazit-prubezne-vysledky>ne</zobrazit-prubezne-vysledky>`    
![](https://github.com/pirati-cz/ForumBureauExtension/raw/master/docs/templates_compose_anketa6.png)    
     
**Výsledek:**    
    
    <sablona>
        <predmet>[hlasování] Záměr na pořízení vesmírné lodi</predmet>
        <anketa>
            <otazka>O navrženém usnesení hlasuji:</otazka>
            <moznost>PRO</moznost>
            <moznost>PROTI</moznost>
            <moznost>Zdržuji se</moznost>
            <max-pocet-moznosti>1</max-pocet-moznosti>
            <delka-trvani>2</delka-trvani>
            <povolit-zmenu-hlasu>ano</povolit-zmenu-hlasu>
            <zobrazit-prubezne-vysledky>ne</zobrazit-prubezne-vysledky>
        </anketa>
        <obsah>Ahoj jihomoravští Piráti,
    
    zahajuji hlasování ve věci schválení záměru pořízení pirátské vesmírné lodi, jakožto ústředního reklamního nástroje pro kontaktní kampaň v rámci předvolební kampaně.
    
    [b]Návrh usnesení:[/b]
    [teze]Krajské fórum Jihomoravského kraje 
    
    [b]s c h v a l u j e [/b]
    záměr pořízení pirátské vesmírné lodi v maximální hodnotě [b]bambilion Picoinů[/b] z rozpočtové položky 220600112,
    
    [b]u k l á d á[/b]
    předsednictvu KS JmK zajistit vypsání otevřeného výběrového řízení na dodavatele bezodkladně.[/teze]
    
    Rozprava probíhala zde: https://forum.pirati.cz/
    
    Hlasování potrvá 48 hodin a pro přijetí usnesení je třeba souhlas alespoň poloviny hlasujících. Hlasuje se jmenovitě, přípisem v tomto vlákně. Hlasovat můžete [b]PRO[/b], [b]PROTI[/b], nebo se hlasování [b]ZDRŽET[/b].
        </obsah>
    </sablona>


***

4. **Inteligentní formuláře**    
Šablony umožňují práci ještě více zjednodušit za použití inteligentního formuláře, který dovoluje přenést hodnoty z něj do předepsaného předmětu a těla příspěvku. Pro použití inteligentního formuláře přidejte blok: 
>`<formular>`      
` `        
`</formular>`   
     
Dovnitř bloku `<formular></formular>` můžete vložit blok `<pole></pole>`.    
`<pole></pole>` **musí mít definovaný typ**. Typ může nabývat hodnot jako [html input](https://www.w3schools.com/html/html_form_input_types.asp).    
>`<pole typ="text">Zástupná značka</pole>`    

`<pole></pole>` _může mít definovaný formát_. Formát bude předvyplněn v políčku inteligentního formuláře.    
>`<pole typ="text" format="__/201_">Číslo schůze</pole>`    
    
Příklad:    

    <sablona>
        <predmet>Zasedání MS Brno {Číslo schůze}</predmet>
        <formular>
            <pole typ="text" format="__/201_">Číslo schůze</pole>
            <pole typ="datetime-local">Datum a čas</pole>
            <pole typ="text">Místo konání</pole>
            <pole typ="url">Odkaz na místo konání</pole>
        </formular>

        <obsah>Ahoj brněnští Piráti,
    
    Svolávám zasedání místního fóra, které proběhne [b]{Datum a čas} v [url="{Odkaz na místo konání}"]{Místo konání}[/url][/b].
    
    Zde můžete navrhovat body programu: https://pad.pirati.cz/p/ms_brno_{Číslo schůze:url}
        </obsah>
    </sablona>

<a href="https://github.com/pirati-cz/ForumBureauExtension/raw/master/docs/templates_empty_form.png"><img src="https://github.com/pirati-cz/ForumBureauExtension/raw/master/docs/templates_empty_form.png" width="600px"></a>    
    
**Hodnoty z formuláře** lze použít v bloku `<predmet></predmet>` a `<obsah></obsah>`.
Pro hodnotu pole >`<pole typ="text">Zástupná značka</pole>` na určitém místě použijte zástupnou značku `{Zástupná značka}`. Použijeme příklad výše a doplníme si hodnoty z formuláře do těla a předmětu: 

    <predmet>Zasedání MS Brno {Číslo schůze}</predmet>   
    <obsah>Ahoj brněnští Piráti,
    
    Svolávám zasedání místního fóra, které proběhne [b]{Datum a čas} v [url="{Odkaz na místo konání}"]{Místo konání}[/url][/b].
    
    Zde můžete navrhovat body programu: https://pad.pirati.cz/p/ms_brno_{Číslo schůze:url}
    </obsah>
    
**Modifikátor :url**    
V příkladu výše je na konci použita zástupná značka s modifikátorem `:url`.   
Přidání tohoto modifikátoru zabezpečí, že bude doplněna hodnota ořezaná o nebezpečné znaky pro url adresy.
>`{Číslo schůze}` = 02/2018    
`{Číslo schůze:url}` = 02_2018    
    

***

**Zveřejnění šablony:**    
Pro zveřejnění šablony prosím kontaktujte mě, [Ondřeje Kotase](https://forum.pirati.cz/memberlist.php?mode=viewprofile&u=3817). Je to tak pouze při testovacím režimu, kdy jsou šablony umístěny na [Padu](https://pad.pirati.cz/).