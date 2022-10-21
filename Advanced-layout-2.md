## Analyseren

Bij het analyseren van advanced layout 2 zag ik dat de header en nav over elkaar heen gaan.

## Ontwerpen

Bekijk hieronder mijn breakdown schets met code: 
![IMG_20221021_152926 2477](https://user-images.githubusercontent.com/101579892/197207642-d0a61313-631e-4f28-821c-a2beeddc3196.jpg)

Deze code heb ik wel iets moeten aanpassen.

## Bouwen

Het bouwen was een uitdaging omdat ik nog nooit in grid dingen over elkaar heen heb laten gaan. Ik had wel al het idee om transform: rotate(30deg) te gaan gebruiken. Omdat ik wilde dat ze precies in het midden over elkaar heen gaan heb ik de volgende code gebruikt zodat de nav en header op elkaar kwamen te staan:

```CSS
  header {
        grid-row: 2;
      }
```

Ik ben best wel tevreden met het resultaat, maar vind het wel vervelend dat het bovenste gedeelte verdwijnd. Ik vraag mij af hoe de juiste code eruit ziet zodat ik daar van kan leren.

## Integreren

Ik heb de code gecommit en gepushed naar github.

## Testen

[Advanced layout 2](https://r20222.github.io/the-client-layout-in-css/src/advanced/advanced-layout-2.html)