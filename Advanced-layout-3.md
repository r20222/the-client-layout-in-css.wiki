## Analyseren

Bij het analyseren van advanced layout 3 zag ik dat de header, nav en footer over de main heengaat.

## Ontwerpen

Bekijk hieronder mijn breakdown schets met code: 
![IMG_20221021_165118 2479](https://user-images.githubusercontent.com/101579892/197225271-b86c8371-7915-43a2-9aaa-08ce85bd7b65.jpg)


Deze code klopte niet helemaal. Zoals ik het bedacht had werkt helaas niet. Dus heb er uiteindelijk 2 kolommen van gemaakt.

## Bouwen

Het bouwen was een uitdaging omdat het niet lukte zoals ik dacht dat het zou gaan werken. Dus heb toen besloten om weer transform en dan translate(70px) te gebruiken voor de header, nav en footer. Hierdoor kan je deze elementen opzij schuiven over de main heen. Bekijk de code hieronder: 

```CSS
 header {
        grid-area: header;
        transform: translate(70px);
      }
```

Ik ben best wel tevreden met het resultaat, maar er is nu een te grote ruimte ontstaan aan de linkerkant. Ben benieuwd hoe de juiste code er precies uitziet.

## Integreren

Ik heb de code gecommit en gepushed naar github.

## Testen

[Advanced layout 3](https://r20222.github.io/the-client-layout-in-css/src/advanced/advanced-layout-3.html)