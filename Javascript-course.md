## Werkwijze
Volg wekelijks verschillende lessen ven [learnjavascript.online](https://learnjavascript.online/). (De eerste 77 lessen zijn gratis, er is studentenkorting voor als je meer lessen wil volgen)

Hou in een leerlog bij wat je zoal leert. Dit kun je ook gebruiken om iets terug te lezen en anderen uit te leggen hoe Javascript werkt. Je kan het bijhouden in de wiki van deze deeltaak, maar ook in je we-love-web blog.

Probeer wat je hebt geleerd toe passen in de leertaak. Noteer dan in de leertaak wat je hebt toegepast en verwijs naar je leerlog.

## Week 1 
> 📅 22 april

Ik ben begonnen met de `Learn JavaScript`, ik begon met het uitlezen van strings en van alleen bepaalde characters uitlezen. Ik kwam daarna uit op `substring`, dit kan ik mooi toepassen in mijn project, zie uitleg hieronder. Ik kwam erachter dat ik niet meer zoveel basis kennis weet van `JavaScript`, dus ga ik nu beginnen aan `Learn Programming`.

### Toepassen in project:
Dit kan ik gebruiken voor het uitlezen van de datums, nu wordt het zo uitgelezen: 2024-04-04 | 2024-07-05, alleen ik vind dit te lang. Ik wil dat de jaartal er niet bij staat, dus zou ik dit kunnen gebruiken

Voorbeeld uit JavaScript learning:

``` js
const language = "JavaScript";
language.substring(1, 4); //"ava"

```

Hoe ik het zelf zou kunnen toepassen:

``` js
// 2024-07-05 > 07-05

function skipFirstCharacter(text) {
    return text.substring(6, 10 ) // 07-05
}

// Of 2024-07-05 > 24-07-05

function skipFirstCharacter(text) {
    return text.substring(4, 10 ) // 24-07-05
}

```