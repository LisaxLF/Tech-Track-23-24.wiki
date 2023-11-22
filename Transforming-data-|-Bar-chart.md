# The data
For my website about **space missions** during the coldwar, i kept going trough different stages for what i wanted with it. And what kind of data i need for my data visualisation. I will guide you through all of phases: 

## Invisioning the Bar chart
So first i began with my most basic bar chart, just to get the hang of it. I noticed that i needed functions to help me transform the code. First all show you my data. For my first bar chart, my plan was to go with location and Launches. To get a basic overview of how many misions each country had, how many rocket theve send in this timezone.

### data example

``` JSON
  {
    "id": 0,
    "Unnamed: 0": 0,
    "CompanyName": "SpaceX",
    "Location": "LC-39A, Kennedy Space Center, Florida, United States of America",
    "Date": "Fri Aug 07, 2020 05:12 UTC",
    "RocketName": "Falcon 9 Block 5 | Starlink V1 L9 & BlackSky",
    "Status": "StatUnited States of Americactive",
    "Costs": 50,
    "StatusMission": "Success"
  }
```

### Functions to transform
The first thing ive noticed, was the location names, contained too much information. I didnt need the whole string, except for the country named. So thats when i knew i had to make a function to cut the country name. Thats when i came up with this function. With help of the internet and chatgpt i gathered enough information to exactly make this function.

``` Javascript
    function extractCountryName(location) {
        if (typeof location === 'string' && location.includes(',')) {
          const locationParts = location.split(",");
          const CountryPart = locationParts[locationParts.length - 1].trim();
          return CountryPart;
        } else {
          return location;
        }
    }
```

Met deze code kan wanneer de functie "geactiveerd" word met de parameter d.location meegeven worden. Waarmee dus de gehele json word meegestuurd. Daarna checkt de code of deze d.location een string is en of dat hij komma's heeft. Als dit correct is en wat in ons geval zo is: `"Location": "LC-39A, Kennedy Space Center, Florida, United States of America",` dan word er een nieuwe array aangemaakt die locationParts heet. Dan word er een nieuwe variabele aangemaakt die er dus voor zorgt dat het de country gedeelte heeft, en dat word dus gedaan met de trim. Hij kijkt in deze nieuwe array, hoelang deze is en daarna geef ik aan dat hij bij het laatste item, deze moet trimmen. Daarna return ik de country part die dus de string van de landnaam bevat. En als de eerste voorwaarde false terug gaf dan weer gewoon de orginele location teruggestuurd.

``` Javascript
      missiesColdWar.forEach(item => {
        const country = extractCountryName(item.Location);
        launchesByCountry[country] = (launchesByCountry[country] || 0) + 1;
      });
```

Voor het tellen van elke launch per land, moest ik dus door de data loopen, Waarbij dus eerst de functie word aangeroepen van het pakken de landnaam van de location string. Waarbij deze dus in een variabele word gestopt. Hierna word er een alle landnamen in de array gestopt en geteld waarbij dus als er een land nog niet voor is gekomen deze en 0 krijgt, aangezien dit bijvoorbeeld de eerste is. Maar wanneer deze er dus nog een keer voorkomt word hij er bij geteld.



