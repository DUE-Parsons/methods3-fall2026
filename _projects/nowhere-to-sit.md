---
layout: project-page
title: "Nowhere to Sit"
linkname: nowhere-to-sit
author: "Ben Ferlo"
tagline: "A spatial analysis of NYC neighborhood bench density and the neighborhood's racial, economic, and social characteristics."
location:
    - place: New York, USA
project-link:
    - href: https://pub-1c6989f267a94adb923af2f22b8a1080.r2.dev/nowhere-to-sit/index.html#9.88/40.7394/-73.891
tags:
    - tag: Public infrastructure, mobility, wealth inequality
thumbnail-path: img/nowhere-to-sit/jZLjcpA.jpeg
img-folder: ../../img/nowhere-to-sit/
timestamp: undefined
---
Nowhere to Sit

The Unequal Distribution of Benches in New York City

Please Be Seated, If You Can


Jane Jacobs in The death and life of great American cities wrote extensively about the role that our streets play in urban life. Well-designed streets are those that efficiently and safely move people through their interior, and Jacobs spends a lot of time describing the great importance of sidewalks in street design (Jacobs, 1961). They must be wide to accommodate not just through-traffic but to allow people to exist there. Wide sidewalks provide enough space for children to play, people to stand for conversation, and area to install the most important infrastructure necessary for spending quality time there on the sidewalk: the humble bench. 

Benches should be recognized as wonders of public infrastructure. They can be mass-produced and installed on-site for a lifetime cost of only $700 - $1,200 each (Urban Benches, 2026). For what’s essentially pocket change to most American city budgets, the installation of tens of thousands of benches along our sidewalks would radically change the urban experience: for the 19% of American adults who struggle to walk (CDC, 2026); for the 18% of American adults that are over 65 years old (FRED, 2026); for the office worker needing a place to sit after the long subway ride home on a hot summer evening; for the child waiting for their friend to arrive; for the countless urban residents who just want to exist on the sidewalk without having to always be in transit!

What Makes a Good Bench?

A bench is worth the taxpayer money if it is comfortable and accessible; not one or the other. The best benches accomplish this with the extra bonuses of good aesthetics, neighboring benches, and special placement under trees and shade. A comfortable bench is usually made of soft wood, a material that not only feels good to sit on but absorbs water well and in many climates allows for lichen to grow, giving it an aesthetic bonus. Just as important these benches should have side handles that assist elderly or physically infirm people sitting down or getting up. Notably these should not nor need to be made with anti-homeless design. While the bench as a place of rest cannot undo the systemic economic forces that by policy choice create homelessness, nonetheless, benches in abundance should not be prevented from extending their comfort to the homeless – or from anyone, for that matter.


![]({{ page.img-folder }}UW1lB3H.jpeg)

![]({{ page.img-folder }}WxyOgrj.jpeg)

![]({{ page.img-folder }}RmyLNIG.jpeg)


These are great benches. Comfortable material, accessible, covered by shade, lots of neighboring benches, and aesthetically beautiful. For $240 million you could build 220,000 of them and 10x the number of these that NYC currently has. The current City budget is $116 billion. You do the math. 

![]({{ page.img-folder }}neizzr8.png)

![]({{ page.img-folder }}yK1Ib9F.png)

![]({{ page.img-folder }}xW3y26c.png)

These are shameful. Embarrassing displays of how our cities’ state capacity has been sabotaged by reactionaries and fools alike. No one is comfortably sitting here for more than ten minutes. The elderly and physically disabled can not with dignity and ease use these. They occupy just as much space as a regular, even shoddily-designed sitting bench, so why bother with mediocrity? For the sake of saving material costs? The mere consideration of shaving off costs on something as simple as a bench is reflective of, what is in my view, the very rot at the heart of American civic life. No one who suggests we cut corners on bench design has the public interest, and for that matter their very own, at heart. We will never advance so long as these people have any say over the use of public resources.

The Research Goal

Benches are political. Which parks and streets receive more attention from city planners is informed by biases baked into the planning process (Uehara & Sato, 2016; Klinenberg & Shapiro, 2018; Noon & Ayalon, 2026). Just as with other public infrastructure, American cities tend to prefer investment in neighborhoods that are wealthier, more educated, and Whiter since these areas have larger tax bases, higher voter turnout, and reflect the racial biases of many planners, respectively. Therefore, my thesis is that the distribution of benches in New York City is influenced by a neighborhood’s desirability and/or its ability to advocate for bench investment. 

What I am particularly interested in is the density of benches in a given neighborhood. Bench density is sufficiently high when we don’t need to go looking for benches; that is, I should be able to walk in any general direction for five minutes or so and walk past at least several benches. To see if this is related to neighborhood desirability, I will need to compare neighborhood bench density against racial population characteristics, education, income, and property wealth. Finally, I should check bench density against population density to determine if area need is a better fitting determinant for bench distribution than my hypothesized alternative explanations. 

Data and Methodology

First, I downloaded census tract data using IPUMS NHGIS datasets (Schroeder et al., 2026). These had data on race, education, income-to-poverty level ratios, median income, and median property value for each census tract in New York City. After installing the 2024 Census Tigerline shapefile for NY, I joined the Census data to the tracts. Bench data was a bit trickier. I got my first list of bench points from NYC’s DOT, which has a shapefile of 5,702 benches maintained by the DOT (New York City Department of Transportation, 2026). However, these are mostly limited to bus stops and do not include park benches nor the non-transit-oriented benches along our streets. Using QuickOSM I was able to get an additional 18,688 benches from Openstreetmap (OpenStreetMap contributors, 2026). 

To avoid double counting benches between OSM and DOT, I created 5 meter, 10 meter, and 20 meter buffers from the DOT benches to grab OSM benches in hopes of finding overlapping duplicates. After visual inspection it appeared that 20m was the best choice that grabbed the most amount of overlapping surplus OSM benches without accidentally grabbing OSM benches not in the DOT data. The 447 duplicate benches were deleted from the OSM import, which was then merged with the DOT bench layer into one final layer. Out of the 23,943 combined benches 22,517 had backrest data (‘yes’ or ‘no’). After visual inspection of the 6% of benches without backrest data and finding no clear spatial bias, I chose to exclude these features. I also excluded bench points that were labeled as leaning benches since, after all, these are not functionally benches and their shameful existence will play no part in this analysis.

At this point I need a measure of “area bench density”. As mentioned before, a five minute walkshed is my rule of thumb metric for “can I find benches in this area after a reasonable, short discovery period?”. Census tracts vary in size, and most do not evenly conform to a five minute walkshed, or approximately 400 meters of walking. To standardize areas I created a grid layer with 400 x 400 meter hexagon features. I then clipped the hexagon layer using borough boundary polygons to make the hexagon layer share the same shape as boroughs as well as to adjust border hexagons to have a more accurate area (rather than spilling into the sea, where there are neither benches nor people… probably.). Then I used join by location (selecting intersect as join method) to join intersecting census tract attributes with the hexagon layer. Finally, I used count points in polygons to both count the total number of benches in each hexagon, and to count the number of backrest/no backrest benches in each hexagon as well.

<iframe title="Nowhere to Sit: NYC bench map" aria-label="Map" src="https://pub-1c6989f267a94adb923af2f22b8a1080.r2.dev/nowhere-to-sit/index.html#9.88/40.7394/-73.891" style="width: 0; min-width: 100% !important; border: none;" height="600" frameborder="0" scrolling="no" loading="lazy" allowfullscreen></iframe>

Results

![]({{ page.img-folder }}J4c39WX.jpeg)

When we look at where benches are distributed a few general trends become clear. First, Manhattan is disproportionately bench-dense compared to the other boroughs but especially The Bronx. Manhattan has about 8,754 benches across its 58 km2 of area while The Bronx has only 2,393 benches across its nearly double 109 km2 – that is almost 7x as many benches per km2 of area. Second, bench density is at its peak of >100 per km2 in Lower Manhattan, Williamsburg, and Downtown Brooklyn. There are a few pockets here and there outside of these three – mostly due to parks – but undeniably these are the neighborhoods where bench density is the highest. Third, the distribution of bench quality is also heavily skewed, again, towards Manhattan and against The Bronx: 

![]({{ page.img-folder }}c2WkbmI.jpeg)

This disparity between the boroughs, but especially Manhattan and The Bronx, shows up throughout the data even when relationships between other variables and bench density are non-existent. This is most apparent for race: there is almost no relationship between the percentage of an area’s population that is White, Asian, or non-White Hispanic and its bench density (see Appendix A). But when we sort areas based on which borough they are in, unequal distribution of benches between the boroughs becomes apparent. The one exception to this is the portion of an area’s population that is Black, which is noisy at the lower end, but bench density tightens and trends negative as an area’s Black population increases:

![]({{ page.img-folder }}xXo3vAj.jpeg)

![]({{ page.img-folder }}S4orIfj.png)

Similarly, the role of median income:poverty (MIP, which is the ratio between an area’s median income and 200% of the federal poverty level) is largely noisy. I compared three different MIP ratios: the percent of the population under a MIP of 0.5, 1.00 – 1.24, and MIP greater than 2.00. In all three, the relationship is better explained by which borough the area is in rather than how much of its population is close to poverty level income (see Appendix B). 

The real explanation, it turns out, can be found in an area’s housing wealth. The relationship between these two variables is the clearest out of the rest examined in this project. The relationship is consistently positive as median home value rises. Most areas in The Bronx are of course on the lower end of median home value and have relatively low bench density. Manhattan is in the complete opposite end. Queens, Brooklyn, and Staten Island are spread out across the middle of the range but here there are interesting results, too. Notably, Brooklyn has the strongest intra-borough relationship between home value and bench density of any of the boroughs, while Queens has the weakest with most of its areas clustered in a flatter cloud. 

![]({{ page.img-folder }}tNpjjSg.jpeg)

![]({{ page.img-folder }}AjM0CB7.png)

The role of housing wealth outperforms similar alternative explanations. Area median income displays a slight u-shape across the income range (see Appendix C). An area’s education is noisy for most of the range save for the tail end (>60% of population with a bachelor’s or higher), suggesting that the relationship might have an endogenous explanation since more educated people have more mobility to live in areas with more amenities (see Appendix C). Population density is the only alternative that offers another significant relationship with bench density: 

![]({{ page.img-folder }}qwzFaUK.jpeg)

![]({{ page.img-folder }}884uYO3.png)

Like median home values it is consistently positive and with far less of a spread in bench densities across the range of population densities. The population density results suggest two things. First, that because home values are influenced by population density (higher density means higher demand for housing, which is capitalized into higher prices), some of the relationship between home values and bench density are endogenous to that area’s population density. Second, the disparity in bench densities between Manhattan and The Bronx for similar levels of population density (some areas are as much as 20x more bench dense) clearly show that some other factor is influencing the difference in bench density. In the home value graph we see this clearly: The Bronx clustered at the lower end of housing wealth and bench density, and Manhattan clustered around the higher end of both. 

Finally, I check to see how much of an area’s bench density could be explained in the opposite direction. That is, what makes an area have less benches, and specifically is anti-homeless ideology the culprit? I measure this by using NYC’s 311 homelessness service requests, which the agency divides into three categories: encampments, person assistance, and street condition (NYC 311, 2026). The first has only 193 points between 2020 and 2026, virtually all in Manhattan, and the second is less relevant to homeless people sleeping on benches leaving the third as our measure. Interestingly, the results show a positive log relationship between 311 call density and bench density. Obviously, this relationship is not causal and is likely explained by the fact that more populous areas make more calls, but it does at least demonstrate that bench distribution is not influenced by anti-homeless ideology as much as it is by area housing wealth and population density.

![]({{ page.img-folder }}I58kHBb.png)

Where Do We Stand?

The location and motivation of bench placement throughout New York City is complicated. Manhattan, particularly Lower Manhattan, has far more benches in a given area than anywhere else in the city. With the exception of Downtown Brooklyn, Williamsburg, and homes near parks, most city residents live in areas with less than 10 benches per km2. Whether or not your area is bench dense is largely a function of the median home value and population density; and, crucially, whether or not you’re in Manhattan or The Bronx. 

The state of affairs of our bench infrastructure is abysmal. The areas that are truly bench dense are largely concentrated in the wealthiest few neighborhoods or in areas directly adjacent to parks. Neighborhoods in The Bronx that are just as dense as Manhattan have an order of magnitude fewer benches than the population density warrants. Of the benches we do have, a pitiful two-thirds have a backrest and in The Bronx that figure is only one-third. 

Regardless of the motivations behind the current arrangement of benches, the task ahead of us is clear. For $240 million – 0.2% of the city’s annual budget – we could 10x the bench stock of this city and radically transform our streets for the betterment of all who use them. 
Many will call me a radical for suggesting we spend millions of dollars on something like benches. Let them. I am just as radical as those who suggested we remove car parking in Washington Square Park or the pedestrianizing of Times Square. Eventually, I will be vindicated. Then I can sit in peace. 




APPENDIX A: Race
![]({{ page.img-folder }}ZCH0mbi.jpeg)

![]({{ page.img-folder }}2q1GUNO.png)

![]({{ page.img-folder }}BUXrxAw.jpeg)

![]({{ page.img-folder }}fRqDjJ1.png)

![]({{ page.img-folder }}xMVd0JX.jpeg)

![]({{ page.img-folder }}Mac1KqB.png)

![]({{ page.img-folder }}xXo3vAj.jpeg)

![]({{ page.img-folder }}S4orIfj.png)

APPENDIX B: Significant Explanations
![]({{ page.img-folder }}61Grx56.png)

![]({{ page.img-folder }}F7rQz0c.png)

![]({{ page.img-folder }}oNn3YGq.png)

APPENDIX C: Alternative Explanations
![]({{ page.img-folder }}tNpjjSg.jpeg)

![]({{ page.img-folder }}AjM0CB7.png)

![]({{ page.img-folder }}7JIRyNQ.jpeg)

![]({{ page.img-folder }}dPofEdg.png)

![]({{ page.img-folder }}Fjxdmib.jpeg)

![]({{ page.img-folder }}pCbvcAH.png)

![]({{ page.img-folder }}qwzFaUK.jpeg)

![]({{ page.img-folder }}884uYO3.png)

![]({{ page.img-folder }}BsroMhl.jpeg)

![]({{ page.img-folder }}I58kHBb.png)


Sources:

Ben Noon, R., & Ayalon, L. (2026). A bench is just a bench: A spatial justice analysis of older adults' needs based on municipal hotline data. Urban Studies, 00420980261492905.

FRED. (2026). Population ages 65 and above for the United States (SPPOP65UPTOZSUSA) . FRED, Federal Reserve Bank of St. Louis. Retrieved November 2026, from https://fred.stlouisfed.org/series/SPPOP65UPTOZSUSA

Jacobs, J. (1961). The death and life of great American cities. Random House.

Klinenberg, E. (2018). Palaces for the people: How social infrastructure can help fight inequality, polarization, and the decline of civic life. Crown.

CDC. (2026, September 29). FastStats: Disabilities or limitations. Centers for Disease Control and Prevention. https://www.cdc.gov/nchs/fastats/disability.htm

New York City Department of Transportation. (2026). Seating locations . NYC Open Data. Retrieved October 26, 2026, from https://data.cityofnewyork.us/d/esmy-s8q5

NYC 311. (2026). 311 service requests from 2020 to present . NYC Open Data. Retrieved December, 2026, from https://data.cityofnewyork.us/d/erm2-nwe9

OpenStreetMap contributors. (2026). OpenStreetMap . OpenStreetMap Foundation. Retrieved November, 2026, from https://www.openstreetmap.org

Schroeder, J., Van Riper, D., Manson, S., Cooper, G., Krause, Z., Kugler, T., Zhu, T., & Ruggles, S. (2026). IPUMS National Historical Geographic Information System: Version 21.0; 2020–2024 American Community Survey 5-year estimates, Tables B02001, B15003, C17002, B19013, B25077]. IPUMS. https://doi.org/10.18128/D050.V21.0

Uehara, K., & Sato, H. (2016). A study on walking pathway for elderly people focusing on the continuity of pedestrian space seen at the Shinsui Park. Journal of the City Planning Institute of Japan, 51(3).

Urban Benches. (2026, July 22). How much does a typical street bench cost, including delivery and installation? https://www.urbanbenches.com/knowledge/17650.html

