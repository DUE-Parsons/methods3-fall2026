---
layout: project-page
title: "Community Gardens: Empowerment
Or Gentrification?"
linkname: community-gardens-empowerment-or-gentrification-
author: "Ellie Safran"
tagline: "My project aims to explore the local impact of community gardens on factors such as food security, median income, and displacement."
location:
    - place: New York, USA
project-link:
    - href: https://imgur.com/a/MAPyew3
    - href:  https://studio.foursquare.com/map/public/dbd8158d-3fee-4b8f-a6c6-dbc18d68a9a6
    - href:  https://studio.foursquare.com/map/public/a9523d61-4a8f-4ad2-bcba-17d55af735de 
tags:
    - tag: Community gardens
    - tag:  food insecurity
    - tag:  displacement
    - tag:  green gentrification
thumbnail-path: img/community-gardens-empowerment-or-gentrification-/dgPKAtc.png
img-folder: ../../img/community-gardens-empowerment-or-gentrification-/
timestamp: undefined
---
Introduction: 
Operation Greenthumb started in the 1970s in an effort to counter neighborhood disinvestment through reclaiming vacant lots and turning them into urban community gardens. In the 1990s, former mayor Giuliani tried to auction off over 100 the city’s community gardens. He faced resistance and from community members and activists. Ultimately there was a land trust, a non profit buyout, and a settlement which led to the preservation of hundreds of gardens, many of which are concentrated in the Lower East Side, sometimes called the LES Garden District. Today Greenthumb oversees over 500 community gardens.

I wanted to investigate the role that these gardens have had on community well-being. One area of inquiry was how gardens interact with socioeconomic status (SES) and levels of food insecurity. Another driving research question was whether community gardens have been agents of green gentrification, wherein green spaces price out low income residents. To determine some level of correlation, I collapsed time data to draw get a sense of how these factors had changed, and to make meaningful interpretations about the impact of community gardens. 


<iframe src="https://studio.foursquare.com/map/public/a9523d61-4a8f-4ad2-bcba-17d55af735de/embed" width="100%" height="500" frameborder="0" allowfullscreen></iframe>

For my Food Insecurity Map, I used the dataset "Emergency Food Supply Gap" from the Mayor's Office on Food policy (MOFP) which included the food insecurity percentage of each neighborhood tabulation area (NTA). My map in Foursquare studio is a side by side comparison of the years 2023 to 2025. There is a general trend of an increase in food insecurity in most of the NTAs. 

![]({{ page.img-folder }}NaC4drC.png)

In order to capture the change in food insecurity over several years and identify areas of most change, I used the formula food insecurity % 2025 minus food insecurity % 2023. Negative numbers (brown) mean the NTA has become more food secure. Positive numbers (green) mean it’s become more food insecure. Consistently with my Foursquare studio map, I overwhelmingly found that there was a general increase in food insecurity during this 2 year period, with a few notable NTA outliers (e.g. Brownsville). 

![]({{ page.img-folder }}m5mM8zF.jpeg)

For my median income map, I used IPUMS census data from two time periods: 2016-2020 and 2020-2024 and adjusted for inflation. The idea behind this map was to determine a general trend for change in median income over time in order to later interpret the relationship between wealthiness of the area and the presence of community gardens. Overall, the highest median income increase was around $150,000 while decrease topped out around $50,000. The map generally appears more purple than orange indicating a general trend of an increase in median income for NYC. This was consistent in the LES community garden district. 

I additionally used the dissolve feature in QGIS to identify the areas of greatest increase in food insecurity (anything greater than 3%). I then overlaid this onto the median income map. Out of the 13 census tracts in the dissolved area of greatest increase in food insecurity, 3 of the census tracts show a decrease in median income, while the other 13 census tracts each show a slight increase in median income from $8,000 to $55,000. 

Overall on the map, there seems to be some correlation between decrease in median income and increase in food insecurity, which is generally what I would expect to see. Interestingly, the areas that have most increased in food insecurity in the last couple of years includes the garden district of the lower east side (food insecurity has gone from around 18% to 21%, a 3% change). Meanwhile, this area saw a general increase in median income. Therefore in this area, increase in median income and food security are negatively correlated.

In comparison, Brownsville saw decrease in food insecurity from 31% to 28%; about a 3% increase in food security. The median income of the area also generally increased. For this area median income and food security are positively correlated. I began to look for other variables which may explain the difference in correlation of food security and change in median income for these 2 areas, LES and Brownsville.

My 2 running theories to explain the diverging patterns were:
1.) 
a) Presence of affordable housing (NYCHA residences) could be a 3rd variable keeping housing and income stable while food insecurity worsens
b) For people who receive welfare, slight increases in income put them at risk of losing benefits, e.g. leading to food insecurity
2.) Gentrification may price people out, resulting in a general increase of the income in the area while simultaneously making the remaining population more food insecure.

Using count points in polygons, I found that 580 NYCHA residences out of a total 2955 are within areas of greatest increase in food insecurity. 

![]({{ page.img-folder }}Qdhf5K0.png)

![]({{ page.img-folder }}ph368A0.png)

I decided to map NYCHA residences in QGIS to further investigate. 
Both areas show a high concentration of NYCHA residencies. This indicates counter evidence to the idea that a high concentration of NYCHA residences is tied to an increase in food insecurity. 

However, to evaluate the displacement theory, I also made a housing risk map in Foursquare studio using ANHD's housing risk chart.

<iframe src="https://studio.foursquare.com/map/public/dbd8158d-3fee-4b8f-a6c6-dbc18d68a9a6/embed" width="100%" height="500" frameborder="0" allowfullscreen></iframe>

This map showed that the LES has a medium displacement risk while Brownsville has a very high displacement risk. While both areas have slight increases in median income, Brownsville faces more displacement and a general decrease in food insecurity. One interpretation of this difference is that the most food insecure populations are being pushed out of the area, leading to a decrease in food insecurity. 

Future directions:
The comparison of Brownsville to the LES is intriguing but does not have quite enough variables integrated to make conclusions about the differences between the 2 neighborhoods. A more comprehensive comparison could be the topic of future research. Other potential directions for this research would be creating a model for green gentrification and/or creating a measure of how well community gardens effectively meet neighborhood food gaps.
