_Šablony jsou definovány jako textové soubory v jazyce [XML](https://cs.wikipedia.org/wiki/Extensible_Markup_Language)._

Momentálně jsou všechny šablony umístěny na [Padu](https://pad.pirati.cz/), kde klikněte na tlačítko "New Pad". Otevře se vám textový editor, kde šablonu vytvoříte.

0. **Příprava šablony**     
Zkopírujte si do Padu následující text:     
>`<xml version="1.0" encoding="UTF-8">`    
`<sablona>`    
` `    
`</sablona>`    
     
1. **Předmět příspěvku**    
Mezi `<sablona>` a `</sablona>` přidejte `<predmet>`,`</predmet>` a mezi ně napište předmět příspěvku:     
>`<predmet>Předmět příspěvku</predmet>`       

2. **Obsah příspěvku**     
Pod `<predmet>Předmět příspěvku</predmet>` přidejte:     
>`<obsah>Obsah příspěvku</obsah>`     
      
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
    
    <xml version="1.0" encoding="UTF-8">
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

