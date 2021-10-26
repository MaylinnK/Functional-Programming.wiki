# Dag 1  (25 augustus)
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

# Dag 2 (26 augustus)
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