# Dag 1  (25 oktober)
### Uitleg over de aankomende 6 weken.  

**Schema aankomende 2 weken.**  
<table>
  <thead>
    <tr>
      <th><strong>Date</strong></th>
      <th><strong>Day</strong></th>
      <th><strong>Lectures</strong></th>
      <th><strong>Morning</strong></th>
      <th><strong>Afternoon</strong></th>
      <th><strong>Teachers</strong></th>
    </tr>
  </thead>
  <tbody>
  	<tr>
  		<td>Monday</td>
  		<td>25-Oct</td>
  		<td>Introduction, setting up Github</td>
  		<td>Start up</td>
  		<td>Check out</td>
  		<td>Robert & Suus</td>
  	</tr>
  	<tr>
  		<td>Tuesday</td>
  		<td>26-Oct</td>
  		<td>Recap: Block Tech & JavaScript Refresh</td>
  		<td>Check in</td>
  		<td>Check out</td>
  		<td>Robert</td>
  	</tr>
   	<tr>
  		<td>Wednesday</td>
  		<td>27-Oct</td>
  		<td>Functional Programming + korte intro Wiki/Readme</td>
  		<td>Check in</td>
  		<td>Check out</td>
  		<td>Suus</td>
  	</tr>
  	<tr>
  		<td>Thursday</td>
  		<td>28-Oct</td>
  		<td>Using the Terminal & Importing/Searching JSON</td>
  		<td>Check in</td>
  		<td>Check out</td>
  		<td>Robert</td>
  	</tr>
   	<tr>
  		<td>Friday</td>
  		<td>29-Oct</td>
  		<td>Strings, array's & objects & Chaining + Cleaning</td>
  		<td>Check in</td>
  		<td>Check out</td>
  		<td>Robert & Suus</td>
  	</tr>
  	<tr>
  		<td colspan="6" align="center"><strong>Weekend!</strong></td>
  	<tr>
  		<td>Monday</td>
  		<td>1-Nov</td>
  		<td>Recap Week 1 + Documentation gastcollege Deanna</td>
  		<td>Check in</td>
  		<td>Check out</td>
  		<td>Robert & Suus</td>
  	</tr>
  	<tr>
  		<td>Tuesday</td>
  		<td>2-Nov</td>
  		<td>API's & Async</td>
  		<td>Check in</td>
  		<td>Check out</td>
  		<td>Robert & Suus</td>
  	</tr>
   	<tr>
  		<td>Wednesday</td>
  		<td>3-Nov</td>
  		<td>Feedback sessions</td>
  		<td>Check in</td>
  		<td>Check out</td>
  		<td>Suus</td>
  	</tr>
  	<tr>
  		<td>Thursday</td>
  		<td>4-Nov</td>
  		<td>Feedback sessions</td>
  		<td>Check in</td>
  		<td>Check out</td>
  		<td>Robert</td>
  	</tr>
   	<tr>
  		<td>Friday</td>
  		<td>5-Nov</td>
  		<td>Assessment</td>
  		<td>Grading</td>
  		<td>Grading</td>
  		<td>Robert & Suus & Vincent</td>
  	</tr>
  </tbody>
</table>

### Werk
* Github repository aangemaakt.
* Enquête ingevuld.
* Vragen ingekort.
* Antwoorden ingekort/opgeschoond.

# Dag 2 (26 oktober)
Vandaag hebben we een recap gedaan van Project Tech. We zijn aan de slag gegaan met het schoonmaken van de dataset in JavaScript. Hierbij heb ik de dataset lokaal opgehaald in de index.js. Vervolgens heb ik een poging gedaan om de vragen (keys) uit de dataset per object op te halen met een forEach loop. Dit werkte bij één object in een console log, maar niet in de forEach loop. Robert heeft deze code hergeschreven om voor één object meteen de vraag op te halen, een nieuwe key aan te maken, de waarde uit de oude vraag hieraan te koppelen en de oude vraag te verwijderen.
Deze code heb ik in een loop gezet en vervolgens in lowercase gezet en de spaties weggehaald.

~~~js
const data = require("./dataset.json");
const old_key = "Wat is je oogkleur?";
const new_key = "oogkleur";
const oogkleuren = [];  

for (let i = 0; i < data.length; i++) {
  if (old_key !== new_key) {
    Object.defineProperty(
      data[i],
      new_key,
      Object.getOwnPropertyDescriptor(data[i], old_key)
    );
    delete data[i][old_key];
  }
}
for (let i = 0; i < data.length; i++) {
  oogkleuren.push(data[i].oogkleur.toLowerCase());
}

console.log(oogkleuren);
~~~

![Terminal](https://raw.githubusercontent.com/MaylinnK/Functional-Programming/main/images/Terminal.PNG)

# Dag 3 (27 oktober)

### Uitleg
Vandaag hebben we een uitleg gekregen over functional programming. Dit betekent kortom dat je je Javascript schrijft in pure functies. Een pure functie gebruikt geen global scope en mag geen informatie in de global scope aanpassen.  

### Werk  
Ik heb mijn code aangepast door het in een functie te zetten, aangezien we moeten werken met functional programming. Verder wilde ik vandaag ook de informatie in de console weergeven in de browser, maar ik liep tegen een aantal problemen aan.  
Ik had de dataset ingeladen met ``require()``, maar dit werkte niet in de browser, dus toen probeerde ik ``fetch()`` te gebruiken, maar hier had ik een package voor nodig die ik moest importeren met ``import fetch from node-fetch``, terwijl dit blijkbaar niet mogelijk is in Node. Ik kreeg als oplossing hiervoor ''You can use ``require()`` instead''. .    . dus toen heb ik besloten Node eruit te gooien en gewoon plain JavaScript te gebruiken. Het was nogal een gedoe om dit te doen (omdat ik niet goed begreep hoe Github Desktop en Node werkte).  
Vervolgens heb ik geprobeerd de array met oogkleuren in de browser weer te geven, maar dit werkte niet. Als ik handmatig iets in de array zette, dan werd dit weergegeven, maar de oogkleuren die in de array zijn gepushed werden niet weergegeven. Bas is later nog even langsgekomen om te vragen hoe hij iets van JS in HTML zet en toen bleek dat hij hetzelfde probleem had als ik. Hij liet mij zien dat mijn array eigenlijk een object is, maar we zijn er niet uitgekomen waarom dit zo is en waarom het niet wordt weergegeven in de browser.

```js
function loopEdit(old_key, new_key, eyecolours) {
  old_key = "Wat is je oogkleur?";
  new_key = "eyecolour";
  eyecolours = ['gsdf', 'test', 'waarom werkt dit niet'];

  fetch("./dataset.json")
    .then((response) => response.json())
    .then (function (data)
  {
    for (let i = 0; i < data.length; i++) {
      if (old_key !== new_key) {
        Object.defineProperty(
          data[i],
          new_key,
          Object.getOwnPropertyDescriptor(data[i], old_key)
        );
        delete data[i][old_key];
      }
    }
    for (let i = 0; i < data.length; i++) {
      eyecolours.push(data[i].eyecolour.replace(/\s/g, "").toLowerCase());
    }
  });

  console.log(eyecolours);
  document.getElementById('test').innerHTML = eyecolours;
}
loopEdit();
```

![Browser](https://raw.githubusercontent.com/MaylinnK/Functional-Programming/main/images/browser.PNG)

# Dag 4 (28 oktober)
Vandaag heb ik de for-loops omgezet naar map(), omdat dit minder code kost. Daarbij heb ik de array eindelijk in de HTML kunnen zetten door de `document.getElementById('test').innerHTML = eyecolours;` in de tweede map() te zetten.  
(Vroeg naar huis gegaan vandaag.)

# Dag 5 (29 oktober)
Vandaag heb ik om feedback gevraagd op mijn code. Hier kwam uit dat ik mijn code moet opsplitsen in verschillende functies in plaats van één lange functie. Ik heb zo elke actie in een functie gezet. Helaas werkt het nog niet, omdat ik een error krijg als ik twee functies in de `.then(data => ...`. Ik denk echter dat deze error gewoon een typo is.
Ook krijg ik een error als ik er één functie in zet, namelijk 'index.js:15 Uncaught TypeError: Cannot read properties of undefined (reading 'map')'. Ik heb hier nog geen oplossing voor kunnen vinden.

~~~js
function getData() {
  // Fetch dataset
  fetch("./dataset.json")
    .then(response => response.json())
    .then(data =>
      editKeys("Wat is je oogkleur?", "eyecolour", data),
      cleanData([], data)
      )
}

getData();

function editKeys(old_key, new_key, data) {
  // Add new key with old key's value, remove old key
  data.map(function (submit) {
    if (old_key !== new_key) {
      Object.defineProperty(
        submit,
        new_key,
        Object.getOwnPropertyDescriptor(submit, old_key)
      );
      delete submit[old_key];
    }
    console.log(data[0])
  });
}

editKeys("Wat is je oogkleur?", "eyecolour");

function cleanData(eyecolours, data) {
  // Removes whitespace and capitalization
  data.map(function (submit) {
    eyecolours.push(submit.eyecolour.replace(/\s/g, "").toLowerCase());
    document.getElementById("test").innerHTML = eyecolours;
  });
  // console.log(eyecolours)
  return eyecolours;
}

cleanData([]);

// async function filter() {
//   // const filterValue = document.forms["filterForm"]["colour"].value;
//   // await console.log(editLoop());
//   // loopEdit.filter(function () {
//   //     return eyecolours == filterValue;
//   // });
//   // console.log(filter);
// }
// filter();

~~~