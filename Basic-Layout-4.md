* Analyseren

Nadat ik layout 1, 2 en 3 gemaakt had leek layout 4 mij niet heel moeilijk meer. Ik heb het idee dat ik het een klein beetje door begin te krijgen.

* Ontwerpen

Bekijk hieronder mijn breakdown schets met eronder code ideeën:
![IMG_20221004_142909 2433](https://user-images.githubusercontent.com/101579892/193820307-a5668a87-30c8-409f-af75-d10597daa1d4.jpg)


* Bouwen

Tijdens het ontwerpen had ik al opgemerkt dat er maar 1 flowline en 1 columnlijn is. 
Omdat de rows even lang zijn heb ik gekozen voor grid-template-rows: 1fr 1fr. Omdat main en footer een stuk breder zijn dan nav en header heb ik gekozen voor grid-template-columns: 3fr 1fr. D.m.v. grid-template-areas kon ik de main en header naast elkaar zetten, en ook de footer en nav. 

```CSS
grid-template-columns: 3fr 1fr;
grid-template-rows: 1fr 1fr;
grid-template-areas:
              "main header"
              "footer nav"
```
Het enige wat ik eventueel nog zou willen verbeteren aan mijn huidige code van layout 4 is hoe het veranderd als je de breedte van het scherm aanpast. Als je het namelijk op een kleiner scherm hebt lijkt main soms kleiner dan header en dat is niet de bedoeling.

* Integreren

Ik heb mijn code gecommit en gepushed naar github.

* Testen

[Basic Layout 4](https://r20222.github.io/the-client-layout-in-css/src/basic/basic-layout-4.html)