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
We hebben vandaag een uitleg gehad over async/await en promises. Dit heb ik geprobeerd toe te passen met het ophalen van de LastFM API, maar met enorm veel geklooi is het niet gelukt. Mijn teamgenoot die dezelfde API gebruikt, gebruikt Node dus dit kan ik niet nadoen. Ik hoorde tijdens het klooien over iemand die een openbare Pokemon API heeft gebruikt, namelijk PokeAPI. Ik heb deze even bekeken en het zag er erg leuk uit (ik ben een grote Pokemon fan).   
Het ophalen van de data ging supermakkelijk bij deze API. Ik ga proberen de data van de berries op te halen en te laten zien in de HTML.  
Tot nu toe heb ik de namen van de berries op kunnen halen, maar het ophalen van de informatie per berry gaat moeilijker. De link die ik nu gebruik om de data op te halen bevat de namen van alle berries + een link per berry naar de details van deze berry. Ik moet dus door deze links zien te loopen en de informatie eruit ophalen. Hoe ik dit ga doen weet ik nog niet precies, maar ik heb wel al een begin gemaakt.

~~~js
function getData() {
  // Fetch Pokemon berries dataset
  fetch("https://pokeapi.co/api/v2/berry/")
    .then((response) => {
      return response.json();
    })
    .then((data) => {
      getUrls([], [], data.results); // Pushes berry URL's into an array
      getBerryData([]); // Loops through urls and extracts data from them
    });
}

getData();

function getUrls(berries, urls, data) {
  berries = Object.keys(data);
  //   console.log(berries)
  berries.map(function (berry) {
    urls.push(data[berry].url);
  });
  return urls
}

function getBerryData(urls) {
    urls = getUrls;
    console.log(urls)
}

~~~

# Dag 8 (3 november)
Vandaag ben ik verder gegaan met de data uit de linkjes halen. Met de hulp van Suus heb ik de urls door kunnen geven aan andere functies. Ik heb uit de linkjes de name, firmness en flavour per berry opgehaald. De eerste twee waren relatief makkelijk, maar de flavour was ingewikkelder. De dataset geeft flavour aan door per flavour een potency aan te geven. Achter deze potency staat een getal dat aangeeft hoe sterk de smaak is, dus ik moest door deze smaken loopen, de hoogste waarde eruitpakken en de smaak die eraan gekoppeld was meegeven. Dit zorgde voor best veel gedoe en ik heb dit nog steeds niet helemaal opgelost, aangezien sommige berries dezelfde hoogste waarden hebben op verschillende smaken. Voor nu overschrijft mijn code deze smaken waardoor alleen de laatste smaak met de hoogste potency te zien is.

~~~js
// Loopt door de detail pagina urls en haalt de data per url op.
function getBerryData(urls) {
  urls.map(function (url) {
    fetch(url)
      .then((response) => {
        return response.json();
      })
      .then((data) => {
        // Haalt de name en firmness op uit de urls.
        let berryData = {
          id: url,
          name: data.name,
          firmness: data.firmness.name,
        };
        const flavors = data.flavors;
        // Loopt door de verschillende flavors en pakt de flavor met de hoogste potency eruit.
        for (let i = 0; i < flavors.length; i++) {
          const potency = Math.max(
            flavors[0].potency,
            flavors[1].potency,
            flavors[2].potency,
            flavors[3].potency,
            flavors[4].potency
          );
          // Neemt de hoogste potency en voegt de bijpassende flavour aan de array toe.
          if (potency == flavors[i].potency) {
            berryData.flavour = flavors[i].flavor.name;
          }
        }
        console.log(berryData);
        // showData(berryData);
      });
  });
}
~~~
![Terminal berries](https://raw.githubusercontent.com/MaylinnK/Functional-Programming/main/enquete_opdracht/images/berry%20data.PNG)

Verder heb ik ook geprobeerd deze data in HTML weer te geven maar dit is nog niet gelukt. Ik wil per berry de data in een apart element weergeven, maar ik weet nog niet hoe ik een object aanroep met de url (aangezien dat de makkelijkste manier is om ze te onderscheiden).

~~~js
function showData(berryData) {
  const url = "https://pokeapi.co/api/v2/berry/";
  for (let i = 0; i < berryData.length; i++) {
    if (berryData.url == url + i) {
      let newArticle = document.createElement("article");
      let addData = document.createTextNode(berry);
      newArticle.appendChild(addData);
      let currentArticle = document.getElementById("test");
      document.section.insertBefore(newArticle, currentArticle);
    }
  }
}
~~~

# Dag 9 (4 november)
Ik ben vandaag doorgegaan met de data in de HTML weergeven. Ik had echter een probleem dat de data allemaal objecten waren per berry en dit stond in nog een object. Elke loop methode die ik kende werkte niet of gaf alleen "id, name, firmness, flavour, id, name, firmness, flavour" etc. Daarom probeerde ik de objecten in een array te zetten, toen kwam ik erachter dat een groot deel van mijn errors werden veroorzaakt door de `map()`, die per url, 20x dus, de `showData()` functie aanriep. Dit heb ik kunnen fixen door de data naar een array buiten de `map()` te pushen en zo door te geven aan de `showData()` functie.
~~~js
function getBerryData(urls) {
  let berryData = [];
  urls.map(function (url) {
    fetch(url)
      .then((response) => {
        return response.json();
      })
      .then((data) => {
        // Haalt de name en firmness op uit de urls.
        let berryDataLoop = {
          id: url,
          name: data.name,
          firmness: data.firmness.name,
        };
        const flavors = data.flavors;
        // Loopt door de verschillende flavors en pakt de flavor met de hoogste potency eruit.
        for (let i = 0; i < flavors.length; i++) {
          const potency = Math.max(
            flavors[0].potency,
            flavors[1].potency,
            flavors[2].potency,
            flavors[3].potency,
            flavors[4].potency
          );
          // Neemt de hoogste potency en voegt de bijpassende flavour aan de array toe.
          if (potency == flavors[i].potency) {
            berryDataLoop.flavour = flavors[i].flavor.name;
          }
        }
        // Pusht de data in een array om mee te geven aan volgende functie
        berryData.push(berryDataLoop);
      });
  });
  showData(berryData);
}
~~~
Nu had ik eindelijk een array met alle objecten, dus probeerde ik weer de eerder weergegeven functie uit te voeren om de data in de HTML te zetten. Dit lukte natuurlijk niet. :'D  
De `map()` functie werkte simpelweg niet en een for-loop lukte niet, omdat berryData.length undefined was.  
Samen met Christiaan heb ik deze functie geschreven om te kijken wat er misging, maar de console maakte het niet erg duidelijk.
~~~js
function showData(berryData) {
  const url = "https://pokeapi.co/api/v2/berry/";
  berryData.push({
    name: "blueberry",
    cheese: "yes",
  });
  console.log(berryData);
  console.log(berryData.length)
}
~~~

![Console berrydata array](https://raw.githubusercontent.com/MaylinnK/Functional-Programming/main/enquete_opdracht/images/Berrydata%20probleem.PNG)  

De 'blueberry' die we hebben toegevoegd wordt gezien in berryData.length, maar de andere objecten niet. Omdat ik helemaal vastliep op dit probleem ben ik maar verder gegaan aan de documentatie. 

Ik heb later om hulp gevraagd met het probleem aan Robert en hij zei dat het een async probleem was. Hij heeft het opgelost met `Promise.all()`. Dit zegt dat de code in deze promise pas wordt uitgevoerd als de `.then`'s klaar zijn. Dit heeft het probleem opgelost, dus kon ik weer verder met het weergeven van de data in de HTML.  
Oplossing:
~~~js
// Wacht tot de fetch resultaten in de array zijn gepushed en geeft vervolgens berryData mee aan showData()
  Promise.all(berryData).then((data) => {
    showData(data);
  });
~~~

De HTML code werkte dit keer wel, omdat alle problemen met loopende functies en async waren opgelost.
~~~js
// Loopt door alle berries, maakt per berry een nieuwe article aan met de data en insert deze in het section-element.
function showData(berryData) {
  berryData.map((berry) => {
    let newArticle = document.createElement("article");
    let addData = document.createTextNode(
      berry.name + "\n" + berry.firmness + "\n" + berry.flavour
    );
    newArticle.appendChild(addData);
    let currentArticle = document.getElementById("test");
    document.querySelector("section").insertBefore(newArticle, currentArticle);
  });
}

~~~
Ik ben blij met dit resultaat. Ik had het wel kunnen verbeteren met wat meer werk, door per berry 1 < article > aan te maken en elke variabele in een < p > te zetten, maar dit laat ik wel over voor de volgende opdracht met D3.  

![](https://raw.githubusercontent.com/MaylinnK/Functional-Programming/main/enquete_opdracht/images/HTML%20Berries.PNG)

Voor de D3 opdracht heb ik ook al een idee voor het visualiseren van berry smaken. De smaken zijn namelijk aangegeven met een potency nummer per smaak, dus dit kan ik weergeven in een soort skillgraph.

![](https://raw.githubusercontent.com/MaylinnK/Functional-Programming/main/enquete_opdracht/images/skill%20grafiek.jpg)