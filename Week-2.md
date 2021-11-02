# Dag 6 (1 november)
We hebben vandaag uitleg gekregen over API's en als opdracht moeten we een API uitzoeken. Ik wilde echter eerst mijn code fixen, aangezien ik niet eens meer de data op kon halen. Suus heeft hierbij geholpen. Het probleem was uiteindelijk dat ik de functies twee keer aanriep, in de `.then()` en nog eens na de functie in het script.
~~~js
function getData() {
  // Fetch dataset
  fetch("./dataset.json")
    .then((response) => {
      return response.json();
    })
    .then((data) => {
      editKeys("Wat is je oogkleur?", "eyecolour", data),
      cleanData([], data);
    });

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
    return data;
  });
}

function cleanData(eyecolours, data) {
  // Removes whitespace and capitalization
  data.map(function (submit) {
    eyecolours.push(submit.eyecolour.replace(/\s/g, "").toLowerCase());
    document.getElementById("test").innerHTML = eyecolours;
  });
  return eyecolours;
}


// function filter() {
//   filterValue = document.forms["filterForm"]["colour"].value;
//   console.log(filterValue)
//   if (filterValue == "") {
//     console.log("Hey");
//   } else {
//     console.log("Ho");
//     cleanData.filter(function () {
//       return eyecolours == filterValue;
//     });
//     console.log(filter);
//   }
// }

// document.querySelector("input").addEventListener("click", filter);
~~~
Verder heb ik ook een poging gedaan om de oogkleuren te filteren, maar dit lukte nog niet helemaal. Ik wilde niet achterlopen op de rest die al bezig was met API's, dus heb ik dit nog even achterwege gelaten.

### API
Ik wil iets gaan doen met muziek, dus de eerste API waar ik aan dacht was de Spotify API. Ik kreeg echter het advies om met LastFM te werken of met Soundcloud. Uiteindelijk koos ik voor LastFM, omdat Soundcloud meer gefocused leek op het uploaden van audio bestanden naar de Soundcloud en ik wil meer iets doen met bestaande muziek/zangers.

# Dag 7 (2 november)
...