# The data
While working on my website focusing on space missions during the Cold War, I went through various stages to determine what I wanted and what kind of data I needed for my data visualization. Let me walk you through each phase:

## Invisioning the Bar chart
I started with a basic bar chart to understand the basic. It became clear that I needed functions to help transforming the code. First, my plan for the first bar chart was about showcasing the correlation between location and launches. I was focused on gaining a basic overview of the number of missions each country had particapeted in space misions and how many rockets they launched during that period.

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
First thing I noticed was that the location names contained to much information, much more than necessary. All I needed was the country name. This realization allowed me to create a function to extract the country name. Here's the function I developed after gathering information from various sources, including online research and assistance from ChatGPT:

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

This function, when triggered with the parameter d.location, processes the entire JSON. It checks if d.location is a string and contains commas. In our case, for instance, "Location": "LC-39A, Kennedy Space Center, Florida, United States of America", it creates a new array named locationParts. Then, it isolates the country part within this new array using trim(). Finally, it returns the country part containing the string of the country name. If the initial condition returns false, it simply returns the original location.

``` Javascript
      missiesColdWar.forEach(item => {
        const country = extractCountryName(item.Location);
        launchesByCountry[country] = (launchesByCountry[country] || 0) + 1;
      });
```

To count each launch per country, I had to iterate through the data. I invoked the function to extract the country name from the location string. Subsequently, I counted all the country names in the array. If a country hadn't appeared previously, it was initialized with 0. For subsequent occurrences, the count was incremented accordingly.

