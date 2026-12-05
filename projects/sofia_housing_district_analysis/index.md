---
layout: default
title: Comparing Housing Prices and Infrastructure Across Sofia's Districts
---

[← Back to Portfolio](../../)

# Comparing Housing Prices and Infrastructure Across Sofia's Districts

---

## Project Context:

I struggled with identifying best districts to rent an apartment in Sofia. This project’s main goal is to help people make a decision on where they want to reside in the Bulgarian capital. It may also be beneficial for real estate investors or simply residents seeking to purchase an apartment or house.

---

## Questions Set Out to Answer:

- Which Sofia districts offer the most infrastructure for rent and sale?
- Which Sofia districts offer the best real estate investments?
- Which real estate agencies are the biggest market players?
- Is renting or purchasing an apartment from a private seller cheaper than from an agency (beyond saving on a fee)?

---

## Data Used:

This project uses data from the two primary sources: websites [imoti.info](https://imoti.info/en) – Real Estate Portal and [urbandata.sofia.bg](https://urbandata.sofia.bg/) – Sofia Municipality Urban Data Platform.

Two datasets have been scraped from imoti.info: **for-rent** and **for-sale** listings.

Eight Sofia infrastructure datasets have been taken from urbandata.sofia.bg:

1. [Neighborhoods of the Sofia Municipality](https://urbandata.sofia.bg/dataset/districts)
2. [Districts of the Sofia Municipality](https://urbandata.sofia.bg/dataset/districts-of-sofia-municipality)
3. [Kindergartens – points](https://urbandata.sofia.bg/dataset/kindergarten-locations-point)
4. [Schools – points](https://urbandata.sofia.bg/dataset/school-locations-points)
5. [Parking spaces](https://urbandata.sofia.bg/tl/dataset/parking-space)
6. [Access to parks (400, 800, 1200, 2000 m)](https://urbandata.sofia.bg/tl/dataset/access-to-parks-400-800-1200-2000-m)
7. [Access to Public Transport](https://urbandata.sofia.bg/tl/dataset/accessibility-to-public-transport)
8. [Concentration of health infrastructure by urban planning units](https://urbandata.sofia.bg/tl/dataset/concentration-of-healthcare-infrastructure-by-urban-planning-units)

And also, a [Sofia population table](https://www.sofia.bg/bg/web/guest/d/census2021-population-sof) from the pdf file linked.

---

## Key findings:

1. **Infrastructure predicts sale prices more strongly than rents (r = 0.68 vs. r = 0.42).** However, some districts deviate from the trend. **Oborishte**, the top district on my infrastructure index, is cheaper than the trend predicts for both rent and sale price. **Triaditsa** charges a premium on both, and **Pancharevo** on rent only, while **Izgrev** and **Lozenets** for-sale prices are far above what infrastructure alone would suggest.

   ![Infrastructure Index & Price Correlations](../../assets/photos/sofia_housing_district_analysis/graph_1.png)
   Graph 1: *Infrastructure Index & Price Correlations*

2. **The districts that offer the best price-to-infrastructure value are the ones below the trendline** on “Infrastructure Index vs Median 1-bedroom Apartment Rent” and “Infrastructure Index vs Median 1-bedroom Apartment Sale” graphs. With the districts higher on y-axis for a higher budget and lower for a lower budget. This isn’t to say that the districts above the trendline are unreasonably overpriced. The data used in the project isn’t exhaustive: more measuring points could improve the results (air quality index, crime index etc).

   ![Best districts below are the trendline](../../assets/photos/sofia_housing_district_analysis/graph_2.png)
   Graph 2: *Best districts are below the trendline*

3. **Renting or purchasing from a private seller does not directly offer a significantly better deal.** Renting from a private seller may be only marginally cheaper but this finding still does not bear out in the median price comparison. 1-bedroom apartments bought through an agency are only cheaper by **3.8%** by median price by **5.5%** by average price.

   ![Prices from private sellers do not vary significantly from agencies' prices](../../assets/photos/sofia_housing_district_analysis/graph_3.png)
   Graph 3: *Prices from private sellers do not vary significantly from agencies' prices*

---

## Main Tools Used:

1. **Python libraries:**
   - **BeautifulSoup**: scraping listing data from imoti.info.
   - **Pandas and GeoPandas**: transforming and matching the datasets resulting from scraping and files from urbandata.sofia.bg.
   - **cyrtranslit**: transliterating Bulgarian names in Cyrillic into Latin.
   - **re (Regular Expressions)**: handling edge-cases in data cleaning and mapping
2. **SQL**: table joining and aggregation.
3. **Power BI**: visuals.

---

## Process:

1. **Collecting the listings.** I scraped every for-rent and for-sale listing on imoti.info for Sofia, apartments and houses, looping over each location on the site and every results page. Each listing page gave me price, area, floor, heating, listing type, location, agency and publish date. I removed duplicates by `ad_id` and kept the latest scrape of each ad.

2. **Matching listings to the official maps.** Listings only give neighborhood names which do not always match directly to the neighborhood names in the official file. Moreover, neighborhoods do not fall cleanly inside districts, so I:
   - transliterated the Cyrillic neighborhood names into Latin and standardized them with cyrtranslit and regular expressions
   - folded locations that don't exist as separate neighborhoods in the official file into the larger one that contains them (for example, Musagenitsa into Mladost 1)
   - dropped duplicate or non-residential entries, such as a park listed as a neighborhood
   - created a `neighborhoods_share_in_districts.csv` file with the percentages of how much of each neighborhood is contained in the district it overlaps with. For example, the Oborishte district is primarily covered by Tsentar (68%) and Poduyane (32%), according to data from urbandata.sofia.bg. This file is further used in SQL for median rent calculation on the district level.

3. **Measuring infrastructure per district.** I converted all map layers to a metric coordinate system and counted, per district:
   - schools, kindergartens and parking spaces located inside it
   - public transport stops reaching it, counting each stop once however many walking-distance bands it has, and including stops whose catchment only touches the district
   - healthcare facilities, split evenly when a facility is shared between districts
   - the share of the district's area within 800 m of a park

   I then used 2021 census population and district area to express every measure per 1,000 residents and per km². The per-km² version is what makes districts of very different sizes comparable.

4. **From neighborhood prices to district prices.** Listings are priced at neighborhood level, so I first took the median price for each neighborhood and listing type. I then rolled those up to districts, weighting each neighborhood by the share of the district's area it covers (`neighborhoods_share_in_districts.csv`). The shares are rescaled to sum to 100% so that non-urban land doesn't dilute the result. This is an **area-weighted average of neighborhood medians**, not a true district median.

5. **Comparing districts.** I focused on 1-bedroom apartments, since they're the most comparable unit across districts. For each district I compared:
   - median rent price
   - median sale price
   - the sale-to-rent ratio, which I call **rent payback in months**
   - the infrastructure measures above

6. **Putting it altogether.** The cleaned tables went into SQL, where I joined and aggregated them into several single district-level reporting views.

7. **Creating visuals.** SQL views feed the Power BI dashboard. Combining all infrastructure measures an Infrastructure Index was developed.
   - **Infrastructure Index** is the average of six equally weighted infrastructure categories, scaled from 0 to 100: schools, kindergartens, parking spaces, accessible public transport stops, healthcare facilities and park coverage. Each of the first five is measured twice, per 1,000 residents and per km2. Park coverage is the share of the district's area within 800 m of a park. Every measure is min-max normalized across Sofia's districts (lowest district = 0, highest = 1), so the score shows a district's standing *relative to the others*, not an absolute level of quality.

---

## Other Takeaways

1. **Population density is very uneven across districts.** This is due to the fact that some districts include non-living nature areas (for example, Pancharevo and Vitosha).

   ![Significant difference between population density](../../assets/photos/sofia_housing_district_analysis/graph_4.png)
   Graph 4: *Significant difference between population density*

2. **Top 10 real estate agencies constitute 31.21% of all for-rent listings and 26.35% of all for-sale listings.** With the total number of agencies sharing listings 1309 and 1836 respectively and a median number listing for an agency of only 4.

   ![Top 10 agencies occupy a substantial posting share](../../assets/photos/sofia_housing_district_analysis/graph_5.png)
   Graph 5: *Top 10 agencies occupy a substantial posting share*

   ![Total number of agencies](../../assets/photos/sofia_housing_district_analysis/graph_6.png)  
   Graph 6: *Total number of agencies*

   ![Median listing count by agencies is only 4](../../assets/photos/sofia_housing_district_analysis/graph_7.png)  
   Graph 7: *Median listing count by agencies is only 4*

3. **Median 1-bedroom apartment prices for sale have a significantly bigger range than prices for rent.** Prices fluctuated 78% and 40% respectively relative to the average prices. (Percentage range = (Range / Average Value) \* 100)

   ![Much larger range in sale prices than rent](../../assets/photos/sofia_housing_district_analysis/graph_8.png)
   Graph 8: *Much larger range in sale prices than rent*

5. **The previous finding supports the discrepancy on average rent payback periods.** Nadezhda has the lowest rent payback period: 202 months, whereas Izgrev takes the top with 385 months; 62% percentage range relative to the average value.

   ![Payback period in months](../../assets/photos/sofia_housing_district_analysis/graph_9.png)
   Graph 9: *Payback period in months*

6. **Parking spaces available in the data are distributed unevenly** and are significantly more prevalent in central districts rather than in the periphery.

   ![Much more parking spaces in central districts](../../assets/photos/sofia_housing_district_analysis/graph_10.png)
   Graph 10: *Much more parking spaces in central districts*

---

## Outcomes:

**Districts that offer the best infrastructure value for price deals for rent:**

- **Low budget:** Ilinden, Kremikovtsi
- **Medium budget:** Krasno Selo, Vazrazhdane
- **High budget:** Oborishte, Sredets (slightly above the trendline)

**Districts that offer the best infrastructure value for price deals for sale:**

- **Low budget:** Kremikovtsi, Serdika
- **Medium budget:** Ilinden, Krasno Selo (slightly above the trendline)
- **High budget:** Oborishte, Vazrazhdane

---

## Caveats and Limitations:

1. **No price data** on Bankya and Novi Iskar from the scraped files.
2. **Postings on any particular websites should not be viewed as a definitive condition of a housing market** because of the following reasons:
   - Many postings can be agencies advertising themselves and be lower priced with the hope to rent out more expensive objects stored only in their databases, effectively “baiting” the customers.
   - Many apartments are posted on other websites or are not posted at all on imoti.info or are rented out through the word of mouth.
3. **Data from urbandata.sofia.bg dates back to 2017-2021, population data – to 2021.** Which means the datasets do not include recent developments.
4. **The infrastructure measures count facilities, not quality or capacity.**
5. **Per-km² measures divide by total district area,** including forests and farmland, which penalizes large districts like Vitosha and Pancharevo.

---

## Next Steps:

1. **Add measures beyond infrastructure**
   - **Air quality and noise.** I would add average annual air-quality readings per district, from the municipal or EEA monitoring stations or from a citizen-sensor network, plus Sofia's strategic noise maps. Both strongly affect where people want to live, and neither is captured by facility counts.
   - **Crime.** Crime rates also influence people’s choice of districts. It would be useful to add crime data from open records.
   - **Commute and transit quality.** The current transport measure counts stops. Distance to the nearest metro station and travel time to the city center would show how well a district connects.
2. **Move the analysis to the neighborhood level**
   - Prices are natively neighborhood-level, so analyzing neighborhoods directly would remove the area-weighting step used to roll them up to districts and show differences hidden inside large districts like Mladost or Lyulin.
3. **Deepen the price analysis**
   - **Price adjusted for the apartment.** A regression of price on area, floor, heating and construction year, with district as a factor. I would use this to check whether the over- and underpriced districts hold up.
   - **Rental yield.** Rent payback converts to a gross annual yield (202 months is about 5.9%, 385 months about 3.1%), which is the figure investors compare.
   - **Demand signals.** The listings include views, saves and publish dates, so I could check which districts and apartment types attract the most interest.
4. **Track change over time**
   - Re-scrape monthly to see price trends, price drops and how quickly listings disappear. This would turn a one-time snapshot into a tracker.
   - Update the 2017–2021 infrastructure datasets and the 2021 population data when newer versions are available.
5. **Make it usable for decision-making**
   - Add a Power BI what-if control where the user sets their budget and the importance of each infrastructure category, and the dashboard ranks districts accordingly. This would turn the findings into a personal recommendation tool.
6. **Cloud hosting**
   - Host the SQL database on a cloud storage provider, such as Azure, for smoother share and use across multiple devices.

---

## What I Learned:

This project took me from a question I had as a renter to a full pipeline, and it taught me a lot.

- **Web scraping.** I used BeautifulSoup to collect 17,748 for-rent and 34,496 for-sale listings from [imoti.info](https://imoti.info/en), handling pagination, duplicate ads and inconsistent page layouts along the way.
- **Cleaning and mapping messy data.** Matching listing locations to the official neighborhood names meant transliterating Cyrillic, writing regular expressions for edge cases and deciding what to do with locations that don't exist in the official file.
- **Working with geospatial data.** I learned to handle GeoJSON files, project them into a metric coordinate system and run spatial joins.
- **Making architectural decisions.** I chose which work belonged in Python, SQL and Power BI, and how to pass the data between them.
- **Building measures.** Creating the Infrastructure Index meant normalizing measures on different scales and making deliberate weighting choices.
- **Checking that the data is correct and relevant.** The project taught me to question my own results before trusting them. I also learned to ask whether a pattern comes from reality or from how I measured it, as with per-km² vs. per-resident figures.
- **Defining the scope.** I narrowed the analysis to 1-bedroom apartments by districts, chose which questions the data could actually answer, and decided what to leave for later.

---

## Links:

- [GitHub project repository](https://github.com/Andrii-Ostapchuk/sofia_housing_districts_analysis) with full source code and visuals.
- [My LinkedIn page](https://www.linkedin.com/in/andrii-ostapchuk-in/)

---

## Thank you for appreciating my project!😉
