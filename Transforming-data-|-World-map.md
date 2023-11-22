# The data
For my website about **space missions** during the coldwar, i kept going trough different stages for what i wanted with it. And what kind of data i need for my data visualisation.

## Invisioning the World map
After all the practise i had with making a basic bar chart, i wanted to create something cooler. I was inspired with example the teachers showed. Its was map of the netherlands, and you could filter through time periods. By filtering throuh these you could see a change in color based on numbers i guess. So nmow it was time to 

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
For making a world map it was still relevant to get country part of the string, so i also used this function for this one. 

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

> Met deze code kan wanneer de functie "geactiveerd" word met de parameter d.location meegeven worden. Waarmee dus de gehele json word meegestuurd. Daarna checkt de code of deze d.location een string is en of dat hij komma's heeft. Als dit correct is en wat in ons geval zo is: `"Location": "LC-39A, Kennedy Space Center, Florida, United States of America",` dan word er een nieuwe array aangemaakt die locationParts heet. Dan word er een nieuwe variabele aangemaakt die er dus voor zorgt dat het de country gedeelte heeft, en dat word dus gedaan met de trim. Hij kijkt in deze nieuwe array, hoelang deze is en daarna geef ik aan dat hij bij het laatste item, deze moet trimmen. Daarna return ik de country part die dus de string van de landnaam bevat. En als de eerste voorwaarde false terug gaf dan weer gewoon de orginele location teruggestuurd.
***


``` Javascript
    function ChoosePeriodFilterMissions(startDate, endDate) {
      // missiesColdwar-array leeg maken voor nieuwe gegevens
      missiesColdwar = [];
      
      missiesData.forEach(missie => {
        const missionDate = moment(missie.Date, "ddd MMM DD, YYYY HH:mm UTC");
        if (missionDate.isBetween(startDate, endDate, null, '[]')) {
          missiesColdwar.push(missie);
        }
      });
    }
```

Because i now had different timezones for a user to change to, i needed two new functions to add for transforming data. This one is for Choosing the correct time period and changing the array for this time zone. So what is happening is the missiesColdwar is emptied for a new time period, when this function is triggerd it gets a startDate en endDate, with these dates, the array is being looped and filtered based on the missions date. For this filter i needed a extra library who could transform the dates. So the string is the orginal `const missionDate = moment(missie.Date, "ddd MMM DD, YYYY HH:mm UTC");`
***




