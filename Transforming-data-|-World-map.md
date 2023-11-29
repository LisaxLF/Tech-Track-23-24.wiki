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

This code takes a piece of information called d.location. If this information is a text and contains commas (like "LC-39A, Kennedy Space Center, Florida, United States of America"), it does something. It breaks this text into parts and grabs just the country name part from it. But if the information isn't in the expected format, it simply gives back the original information.


``` Javascript
function ChoosePeriodFilterMissions(startDate, endDate) {
  missiesColdwar = [];

  missiesData.forEach(missie => {
    const missionDate = moment(missie.Date, "ddd MMM DD, YYYY HH:mm UTC");
    if (
      (missionDate.isBetween(startDate, endDate, null, '[]')) || // Dit controleert de periode tussen startDate en endDate
      (missionDate.isSameOrAfter(startDate) && missionDate.isSameOrBefore(endDate)) // Dit controleert of de datum binnen de opgegeven periode ligt
    ) {
      missiesColdwar.push(missie);
    }
  });
}
```

Because i now had different timezones for a user to change to, i needed two new functions to add for transforming data. This one is for Choosing the correct time period and changing the array for this time zone. So what is happening is the missiesColdwar is emptied for a new time period, when this function is triggerd it gets a startDate en endDate, with these dates, the array is being looped and filtered based on the missions date. For this filter i needed a extra library who could transform the dates. So the string is the orginal `const missionDate = moment(missie.Date, "ddd MMM DD, YYYY HH:mm UTC");`
***

``` Javascript
function ChangeCountLaunchesPeriods() {
  lanceringenPerLand = {};

  missiesColdwar.forEach(missie => {
    const landNaam = extractCountryName(missie.Location);
    if (landNaam) {
      lanceringenPerLand[landNaam] = (lanceringenPerLand[landNaam] || 0) + 1;
    }
  });

  return lanceringenPerLand;
}
```
This function called ChangeCountLaunchesPeriods starts with an empty list. It goes through each mission in the missiesColdwar group. For every mission, it figures out the country's name using a function called extractCountryName() based on where the mission took place. If it finds a valid country name, it keeps track of the number of launches for that country. It counts how many times a country appears in the missions and stores this information. Finally, the function gives back a list showing how many launches each country had.




