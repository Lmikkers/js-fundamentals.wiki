## Start course (trial)
> 📅 22 april

Ik ben begonnen aan de `Learn Programming`, nadat ik was begonnen aan de Learn JavaScript, omdat ik daar toch niet alles snapte. Dus leek het me handig om ook de `Learn Programming` te volgen.


### `Debugging`

Ik heb geleerd dat `console.log()` helpt met het vinden van bugs.

### Strings
Wanneer je namen gaat gebruiken bij voorbeeld voor een variable, moet dit in `""` anders leest hij dit uit als functie. 

``` js 
let name = "Larissa"
```


### Define variables
Ik heb geleerd hoe ik variables kan definiëren:

``` js 
let name = "Larissa"
let age = 24
```

### Operations (+, -, /, *)
Ik heb gewerkt met verschillende operations "+, -, /, *", die kun je op de volgende manieren toepassen (voorbeeldje). 

``` js
export function sum(a, b) {
    return a + b
}

export function subtract(a, b) {
    return a - b
}

export function multiply(a, b) {
    return a * b
}

export function divide(a, b) {
    return a / b
}
```



### Functions
Hier zie je dat ik functies heb aangemaakt om verschillende dingen uit te lezen, zoals lengte van naam, hoofdletters geven & kleine letters geven

``` js
/** @param {string} name */
export function getNumberOfChars(name) {
    // return the number of characters in: name
    return name.length
}


/** @param {string} name */
export function getLower(name) {
    // return name all in lower case (example: "ABC" becomes "abc")
    return name.toLowerCase()
}

/** @param {string} name */
export function getUpper(name) {
    // return name all in upper case (example: "abc" becomes "ABC")
    return name.toUpperCase()
}
```

### Complete functions
Hier zie je hoe ik in een functie meerdere variables gebruik en hier dan een nieuwe functie maak "average" om dit samen te voegen. Hieronder zie je een voorbeeldje:

``` js
let grades = [10, 20, 9]
let sum = 0
grades.forEach(function(grade){
    sum = sum + grade
})
let average = sum / grades.length

console.log(average)

```

### Course afgerond (trial)
Na deze course te volgen heb ik weer een opfrissing gekregen van JavaScript en zie je hierboven wat ik mee ga nemen in mijn project en wat ik heb geleerd.

Nu kan ik verder met de `Learn JavaScript`

<img width="1440" alt="Scherm­afbeelding 2024-04-22 om 20 36 21" src="https://github.com/Lmikkers/js-fundamentals/assets/94455811/842061bd-63bf-4e05-aba6-bafce6869b7d">
