## Analyseren

Bij het analyseren van advanced layout 1 zag ik dat er kolommen leeg gelaten moesten worden.

## Ontwerpen

Bekijk hieronder mijn breakdown schets met code: 
![IMG_20221021_142457 2475](https://user-images.githubusercontent.com/101579892/197195376-cab2d86a-0171-44e2-b5d4-c251aba5d692.jpg)


## Bouwen

Het bouwen was een uitdaging omdat ik nog niet wist hoe ik een kolom leeg kon laten. Dit heb ik nu geleerd. Je kan dit aangeven bij grid-template-areas met een punt. bekijk de code hieronder:

```CSS
   grid-template-areas: 
          " .  header  header"
          "nav  nav  . "
          " .  main main "
          " .  footer  footer";
```
## Integreren

Ik heb de code gecommit en gepushed naar github.

## Testen

[Advanced layout 1](https://r20222.github.io/the-client-layout-in-css/src/advanced/advanced-layout-1.html)