* Analyseren

Tijdens het analyseren heb ik de instructie van de opdracht doorgenomen, en deze repository naar mijn eigen Github account geforked. Ik heb om te beginnen voor de eerste layout gekozen om te gaan maken. Ik vond en vind grid best moeilijk dus ik heb ook nog een youtube filmpje met uitleg gekeken om zo de begrippen iets beter te snappen.

* Ontwerpen

Bij het ontwerpen heb ik een schets gemaakt van layout-1. Ik vind het nog moeilijk om te zeggen wat hier precies de columns zijn. De rows snap ik iets beter. In deze schets heb ik dus maar 1 column lijn gezet.
![IMG_20221004_125819 2427](https://user-images.githubusercontent.com/101579892/193802524-6373b49f-4c8b-4528-9bc3-103405071932.jpg)


* Bouwen

Het bouwen vond ik heel erg moeilijk dus ik heb een beetje gespiekt. Doordat ik heb gespiekt denk ik wel dat ik nu grid-template-areas beter snap. Kijk naar de onderstaande code: 

```CSS
grid-template-areas:
        ".. header header .."
        ".. nav main .."
        ".. footer footer .."
      }

      header {
        grid-area: header;
      }
      nav {
        grid-area: nav;
      }
      main {
        grid-area: main;
      }
      footer {
        grid-area: footer;
      }
```

Met grid-template-areas geef je eigenlijk duidelijk aan welk onderdeel waar op de pagina moet komen te staan, en ook hoe groot deze onderdelen zijn.
Het enige wat ik nu nog niet goed snap aan mijn huidige code is grid-template-columns. Aangezien ik in mijn schets ook maar 1 column lijn heb aangebracht snap ik niet waarom er 4 fr's nodig zijn zoals in de code hieronder:

```CSS
 grid-template-columns:  1fr 1fr 3fr 1fr;
```

* Integreren

Ik heb de code die ik heb geschreven gecommit en gepushed naar github. 

* Testen
Ik ben erachter gekomen dat de link naar het resultaat dit is:
[Basic Layout 1](https://r20222.github.io/the-client-layout-in-css/src/basic/basic-layout-1.html)