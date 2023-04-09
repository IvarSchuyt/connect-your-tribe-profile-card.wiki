# Analyseren
Ik begon deze taak met het lezen van de uitleg op github. Het opzetten van mijn bestand ging opzich wel snel met het voorbeeld ernaast. Vervolgens keek ik naar mijn oude profile-card om te kijken welke aspecten ik wou behouden en welke ik kon vervangen. Uiteindelijk koos ik ervoor om de stijl vergelijkbaar te houden, maar alle inhoud (naast de spotify-link) te veranderen.
# Ontwerpen

# Bouwen
## De profile-card
![image](https://user-images.githubusercontent.com/112855849/220877995-38a0f5fb-041c-4afc-a6ed-5af960b8a77e.png)
![image](https://user-images.githubusercontent.com/112855849/220878206-1ea0bf41-09d0-49e9-aba5-30cc412ef0de.png)

Ik maakte als eerst het geraamte van de site; een grote vierkant in het midden van het scherm met wat tekst erin. Toen ik dat af had begon ik de pagina een beetje te stylen, ik voegde een achtergrond met een lichte gradient toe, een netter lettertype en een border radius aan sommige elementen. Eerst had ik de ballonnetjes met muzieksuggesties een witte achtergrond gegeven, maar ik had er toch voor gekozen om ze transparant te houden. Na het kleurcontrast gecheckt te hebben bleek het prima te zijn. 

De muzieksuggesties waren een spontaan idee na de presentatie van Justus over shouts. Ik had eigenlijk niet verwacht dat het zou lukken, maar het op het laatste moment toegevoegd en het werkt prima.

## Gegevens uit de API
![image](https://user-images.githubusercontent.com/112855849/220888466-eebdc60f-a417-4baa-a65b-10fdd1e05ca7.png)

``` js

app.post("/", function (request, response) {
  console.log(request.body);
  request.body.text = "Suggested song: " + request.body.text;
  const headers = {
    headers: {
      Accept: "application/json",
      "Content-Type": "application/json",
    },
    method: "POST",
    body: JSON.stringify(request.body),
  };
  const url = "https://whois.fdnd.nl/api/v1/shout";

  fetchJson(url, headers).then((data) => {
    response.redirect(303, "/");
  });
});

```


# Integreren
Ik heb de site online gezet met cyclic.sh.
# Testen
## Lighthouse-test
![image](https://user-images.githubusercontent.com/112855849/220885946-3fca0691-74d3-42f7-ba4c-9b13c238c3b1.png)

Naast de lighthouse-test heb ik ook gecheckt of de pagina navigeerbaar is met de tab-knop. Dat is het 100%.
