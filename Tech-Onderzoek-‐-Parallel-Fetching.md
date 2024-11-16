#### Ik had het probleem dat de NASA API alleen data per week gaf. Om een maand aan data op te halen, moest ik vier aparte requests sturen, wat veel tijd kostte. Ik wilde onderzoeken of dit sneller kon door de requests in parallel uit te voeren.

<br>

## Onderzoeksfase
Om deze vraag te beantwoorden, heb ik doormiddel van Community Research onderzocht wat ik kon gebruiken om mijn probleem op te lossen. Ik was op verschillende plekken zoals Stack Overflow en Medium en ik vond hier dat ze de Promise.all() methode gebruikte, Promise.all() voert meerdere promises tegelijk uit en geeft alle resultaten terug, tenzij er één faalt.

***Met deze kennis heb ik mijn code aangepast:***

<img width="892" alt="image" src="https://github.com/user-attachments/assets/e6fd385d-8a1a-411d-8076-7caf75e41dc7">

<br>

### Gebruik van async in de .map functie
Later kwam ik het voorbeeld hieronder tegen, waarin geen gebruik werd gemaakt van async en await binnen de .map() functie. Ik heb toen onderzocht of er een belangrijk verschil was, maar dat bleek niet het geval. De map() methode retourneert al automatisch een belofte (promise), waardoor de extra async niet nodig is.

```javascript
Promise.all(
    user.map(user =>
      sendUserData(user.anme, user.name)
))
.then(response => {
    console.log('All userData has been sent', response)
})
.catch(error => {
    console.error('An error occurred', error)
})
```

<br>

### Op basis van al mijn bevindingen is dit de code geworden
```javascript
// Fetch all asteroids data in parallel
const allAsteroidsData = await Promise.all(
    dateRanges.map(range => fetchNeo(range.start, range.end))
)
```

<br>

## Testen van het resultaat
Er werd vaak gezegd dat Promise.all ervoor zorgde dat de fetches tegelijkertijd werden uitgevoerd, maar ik vroeg me af of dit daadwerkelijk invloed had op de performance, daarom heb ik een test uitgevoerd:

### Oude methode
Met de oude methode duurde het laden van de 4 fetch requests ca. **2,7 s** met een totale pagina load time van **8,95 s**
![image](https://github.com/user-attachments/assets/0933b590-ca41-43ab-bb05-99992d50f423)


### Nieuwe methode
Met de nieuwe methode duurde het laden van de 4 fetch requests ca. **1,5 s** met een totale pagina load time van **4,57 s**
![image](https://github.com/user-attachments/assets/08080277-2b2e-403f-8dd3-be08f0d43eba)

<br>

## Conclusie
Ik heb gekozen voor Promise.all() om API-data op te halen in mijn project. Het verbeterde de performance merkbaar doordat requests gelijktijdig worden uitgevoerd, en het was eenvoudig te implementeren. Dit zorgt voor snellere data fetching en een betere gebruikerservaring. Wel is het belangrijk om te bedenken dat bij een groot aantal gelijktijdige requests de serverbelasting kan toenemen, maar voor mijn huidige geval is het goed te gebruiken.


In de toekomst moet ik wel voorzichtig zijn met het gebruik van Promise.all, omdat de volgorde waarin de data wordt opgehaald kan variëren. Dit kan leiden tot onvoorspelbare en ongewenste resultaten in sommige gevallen.
