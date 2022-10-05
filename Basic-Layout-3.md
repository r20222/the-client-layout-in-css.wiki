* Analyseren

Bij het analyseren van basic layout 3 was ik een beetje verbaasd. Ik vond het apart dat de header onder de footer is geplaatst. Ik vraag mij nu af of dit gebruikelijk is.

* Ontwerpen

Bekijk hieronder mijn breakdown schets: 
![IMG_20221004_135552 2431](https://user-images.githubusercontent.com/101579892/193813947-bfc7501a-bec7-4fe4-af12-789e78cba2fd.jpg)

Ik heb onder de schets ideeën geschreven over hoe de code eruit zou moeten komen te zien. 

* Bouwen

Ik heb de ideeën die ik hierboven in de breakdown schets had geschreven in vscode gezet. Helaas klopte dit niet helemaal. Bij grid-template-areas moet je als je meerdere kolommen hebt dit ook duidelijk maken door bijv. 2 keer main te schrijven. 1 keer main schrijven is dan niet voldoende ook al is de hele row main. 

```CSS
grid-template-areas:
                  "main main"
                  "footer footer"
                  "header nav"
```

Ik weet het niet helemaal zeker of ik het nu snap maar ik denk dat ik grid-template-columns nu beter begrijp. In de breakdown schets had ik dit eerst verkeerd opgeschreven omdat ik nog in de war was over of ik hier ook rekening moest houden met de rows. Dat hoeft niet en je kan dus de rows negeren.

* Integreren

Ik heb mijn code gecommit en gepushed naar github.

* testen

[Basic Layout 3](https://r20222.github.io/the-client-layout-in-css/src/basic/basic-layout-3.html)