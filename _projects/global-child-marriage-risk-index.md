---
layout: project-page
title: "Global Child Marriage Risk Index"
linkname: global-child-marriage-risk-index
author: "Julie Murray"
tagline: "This is an index of structural risk factors (legality, instability, and income) that may lead to child marriage compared to real rates. "
location:
    - place: Global
project-link:
    - href: https://studio.foursquare.com/map/public/9ad8ad9e-f5b2-4713-9197-f636cb59241c 
tags:
    - tag: Child marriage
    - tag:  composite index
    - tag:  structural risk factors
    - tag:  coping mechanism in crisis
thumbnail-path: img/global-child-marriage-risk-index/6lDBhSC.png
img-folder: ../../img/global-child-marriage-risk-index/
timestamp: undefined
---
Child marriage refers to marriage under the age of eighteen (the global legal age of majority). Child marriage disproportionately impacts girls and has negative impact on their agency, health, education, and other human rights: UNICEF reports that “most childbearing (76%) among girls under age 18 occurs within the context of marriage” and “married girls rarely remain in school (87% out of school).” Child marriage is a coping mechanism for families in crises. For example, UNICEF finds that “in fragile countries, child marriage is nearly twice as common,” and “public-health crises, armed conflicts and climate change all contribute to a more precarious world in which families may seek 'refuge' for their girls in marriage.” I decided to map child marriage rates and create a composite index of risk factors for child marriage. **Rather than pathologizing countries with high rates of child marriage, with this project I intend to highlight how structural drivers might enable child marriage.**

**Limitations** 

Despite the importance of child marriage as a potential rights violation, there are clear limitations in the data. UNICEF’s data on the most recent date of child marriage rates ranges across 20 years (2006-2024). It is not standardized and reported in every country. The messiness of the data can be for a few reasons: 

 - Difficult to find data, particularly in conflict-affected and fragile countries (e.g., birth registration or identity documentation may be unreliable or governments may have limited capacity or ability to collect updated data)
 - Politically sensitive to acknowledge a high rate of child marriage so governments may not be incentivized to report
 - Child marriage may not be the highest priority political topic to collect data and report on 

<video width="100%" controls>
  <source src="{{ page.img-folder }}P7ddTKT.mp4" type="video/mp4">
  Your browser does not support HTML video.
</video>

While the actual reported rates of child marriage range, the factors for my index are snapshots of one year, so I used the year of the legal environment database I found (2023 / WB FY24).

I was cautious to note the limitations of global maps as a visualization. In particular, I wanted to navigate the tension between a clear reading of map and its visual trends while avoiding reiterating stereotypes and international hierarchy. While “traffic light” colors can be clear symbology, where these colors are on the map may reinforce racialized and colonial assumptions. Additionally, the missing child marriage rates for many of the countries in the Global North could skew the map to look like child marriage does not occur there. Furthermore, a chloropleth could make it hard to spot smaller countries that have high rates of child marriage. 

**Structural Factors and Composite Index**

I created a composite index to highlight the structural drivers: 

Factor 1: Legal environment (source: UCLA World Policy Analysis Center)

- Marriage under 18 is legal (/including loopholes) = 1 
- Marriage under 18 not legal = 0

Factor 2: Conflict/fragility (source: World Bank)

- Conflict = 1 
- Institutional and social fragility = 0.5
- Not on conflict/fragility list = 0 

Factor 3: Poverty (source: World Bank) 

- Low income country = 1 
- Middle income country = 0.5 
- High income country = 0 (WB ranking)

The addition of these 3 factors created the new composite risk score 0-3 (where 0 = lowest risk, 3 = highest risk). With this index, I expected to see similar trends of higher numbers / darker colors in the places where risk factors and theoretically, actual child marriage rates, are highest.

![]({{ page.img-folder }}2BR8I4M.png)

I also created two versions of the index to account for the difference between the legal age of marriage and the age of marriage when religious or customary laws and parental or court consent creates loopholes to allow younger ages of marriage. I expect that where loopholes allow the legal age of marriage to be younger, this will correlate to a higher rate of child marriage. 

![]({{ page.img-folder }}78wQTd7.png)

Examining individual factors, the rates of child marriage appear to correlate with sites of conflict and fragility as well as lower income countries. 

![]({{ page.img-folder }}lNMqW3u.png)

![]({{ page.img-folder }}JpzPiSU.png)

All the map layers (each risk factors, both versions of the composite index, and actual rates and totals of child marriage) can be toggled for more comparisons in the webmap. 

<iframe width="100%" height="500px" src="https://studio.foursquare.com/map/public/9ad8ad9e-f5b2-4713-9197-f636cb59241c/embed" frameborder="0" allowfullscreen></iframe>

When the composite index is calculated using the loophole age of marriage, risk appears higher and more widespread. However, neither composite index perfectly correlates with the actual rates of child marriage. Both indices look somewhat but not fully explanatory of the actual rates. 

![]({{ page.img-folder }}91ARZlA.png)

Despite the appearance of correlation in the structural factors, composite risk index, and actual rates of child marriage, these may not tell the whole story. There are clearly other factors that make up the difference between the estimated composite risk index and actual rates of child marriage that are left out. For example, the index cannot capture underlying social and gender norms (though perhaps they may be somewhat captured in the legal environment); not all social factors can be distilled or quantified. 

**Implications**

Even the reported rates of child marriage, provided by national statistics offices and compiled by UNICEF, obscure issues in child marriage: They do not capture informal unions, unregistered marriages, or child marriages where exact ages are unknown (e.g., in settings where birth registration may be limited due to conflict or fragility). They also make it appear that countries who avoid reporting do not have instances of child marriage. 

Indices and visualizations like these can be useful tools, but policymakers must be aware of pitfalls that could come from an overreliance on them, e.g. focusing too much on legal pathways to address child marriage and ignoring root causes like poverty, conflict, gender norms; over-emphasizing countries with high national rates and ignoring domestic inequalities or gross numbers of married children. The risk index and actual rates (normalized to the population) may obscure which countries have greater numbers of child marriage, as displayed in the maps below. 

![]({{ page.img-folder }}5LYKyNK.png)

However, at the end of the day we have to work with the data that's available and it is worth drawing attention to the issue of child marriage and where girls are at highest risk of this violation. 


**Sources:**

Broome, A., and Quirk, J. (2015). The politics of numbers: the normative agendas of global benchmarking. Review of International Studies, (41), 813-818. doi:10.1017/S0260210515000339

Mignolo, W. D. (2009). Epistemic disobedience, independent thought and decolonial freedom. Theory, Culture & Society, 26(7–8), 159–181. https://doi.org/10.1177/0263276409349275

UNICEF. (2026). The Marriage Data Portal. https://childmarriagedata.org/

World Bank Group. (2026). Fragility, conflict, and violence: Country classifications. https://www.worldbank.org/en/brief/2026/07/01/classification-of-fragile-and-conflict-affected-situations

WORLD Policy Analysis Center. (2023). World child marriage laws 2023 [Data set]. DataFirst. https://doi.org/10.25828/V8S6-JZ31
