# New project
This week was a wild ride. I had to tackle a bunch of stuff within a short time frame – animations, scroll snap, update functionalities, join (enter, update, and exit) on clicks or moves, mouseovers, mouseouts, and crafting filters for different time periods. Plus, dealing with geojson and my data was also on the list.

After checking out the assignment and assessment details, I realized the barChart I had wasn't cutting it. It was time for something bigger and better, and it had to happen fast. Weeks 5 and 6 demanded a brand-new project, and I had to implement everything I'd learned so far.

The pressure was on, but it was also exciting to take on this challenge. I had to think fast and come up with a fresh chart or graph that nailed all these aspects. It was a sprint to the finish line, but I was ready to push my limits and make it happen.

## Worldmap version 1 
That was my starting point. Initially, I was enthusiastic and had this great idea. But, as soon as I began, I hit my first roadblock. My data needed to go through an API that provided coordinates based on country or city names. Once I got that up and running, I realized I needed more information on how to plot these coordinates onto a screen. I found an example on CodePen that helped me understand this better, and after some perseverance, I finally grasped the concept through the resources I utilized.

Getting the coordinates to work was just the beginning; these coordinates were represented as circles on the map. I experimented with small chunks of data in CodePen to understand how it all functioned. Then came the challenge of determining the circle radius based on the number of launches in each city. Once I managed to make that work, I moved on to using the larger dataset.

However, that's when I encountered a major hurdle—the dataset was too large. As a result, the circles representing the launches were enormous, covering the entire screen. It was a moment of realization that I had overlooked earlier, and it made me feel a bit foolish.

At that point, I felt like all my efforts had been futile, and I needed to pivot to a different approach for utilizing a world map. It was a setback, but it pushed me to explore alternative methods for achieving my goal.

## Worldmap version 2
After giving it some thought, I decided to explore the D3 gallery for inspiration. That's where I stumbled upon a world map where countries were outlined. I finally had a clear idea of how I wanted this to pan out. Instead of needing an API for coordinates, I required geojson of the world to create the map. So, I sought advice from ChatGPT on where to find this, and it provided me with a link. Clicking on the link revealed a wealth of data—geometries, country names, country codes, and more. It was incredibly helpful. I realized I could discard the function I created for the city and revert to the original function that extracted country names. Fortunately, my data was already transformed, and all I needed to do was compare the country names in my data with the geojson. If a match was found, I wanted those countries on the map to be marked in a different color. Getting this to work felt incredibly rewarding, it was finally coming together.

Next on the agenda was transforming the data further for different time periods within the Cold War. I divided the Cold War dates into three time periods and added an option to display the entire Cold War period. Consequently, I integrated four buttons corresponding to these different time zones. Following this, I needed a function that could alter the period based on a click event. These buttons provided the start and end dates of the selected period as parameters for the function. This function, in turn, triggered other functions that tallied the participating countries and counted their launches within that specific time frame. All these functions manipulated the actual object and array necessary for the D3 data.

With the functionality sorted, I moved on to creating an update function to transition between each period smoothly. Once that was in place, I focused on adding a custom tooltip. When hovered over a country, this tooltip displayed the country name along with the number of launches. Finally, I had a solid working foundation to build upon.

### More Features
With the world map functioning smoothly, I aimed to create an information screen for each country. However, given the time constraints, I decided to focus solely on America for now. That's when I started writing new code to identify which rockets were most frequently launched. I needed the family name of these rockets, so I developed yet another function to extract the first name of the rocket.

My plan included an information section detailing the two most prominent rockets and a section displaying the actual rockets. To accomplish this, I used Figma to create these sections. I sourced an image from the internet and used it as a reference to trace over elements in Figma. Once completed, I exported the sections as SVG files. I'll touch more on this later.

Now, the challenge was getting these screens to function. Instead of using mouseover events, I opted for an onclick event within the same update functions. Although the data for the American rockets and launches wasn't filtered yet, I proceeded with implementing the onclick feature. Following this, I wrote an if statement to verify if the clicked country matched the geojson data's name for the "United States of America." If it aligned, I wanted it to console log "it's working" to verify its functionality. If successful, the screen should appear.

### GSAP
As I mentioned earlier, I created an SVG file for the two most frequently used rockets. Since I had skipped the GSAP and animation classes in week 4, I now had the chance to delve into this topic, especially with everything else now functioning smoothly.

When the USA is clicked, I wanted to incorporate an animation. So, I visited the GSAP website and delved into their documentation on timelines. Thanks to my prior exposure to some GSAP tutorials, I found certain terms familiar. With this knowledge, I animated the entire information section, including the rockets. Witnessing it all come together was incredibly fulfilling, and I'm genuinely proud of the outcome.

### Scroll snap
There was one final touch I wanted to add: scroll snapping. It's a simple concept but adds a really cool touch. Surprisingly, it didn't take me long to implement. Watching a YouTube video by Adam Argyle about CSS snapping helped me grasp it even better. While it's a small and maybe not immediately noticeable feature, I think it adds a pretty cool factor to my website and elevates it a notch.