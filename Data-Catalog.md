This is where we're organizing information about the data. When we're done, there will be a section for each data set that lists:

1. What the data is: a brief description, units, etc.;
1. Its source (either one or more URLs or the name and email address of whoever sent it to us);
1. A list of source columns;
1. Any geographical hierarchy contained in the data;
1. Any gotchas or other weirdnesses with the data.


## <a name="federal-revenue" href="https://useiti.doi.gov/explore/federal-revenue-by-location">Federal Revenue by Location</a>
_Note: see our [data type overview](https://github.com/18F/doi-extractives-data/wiki/Data-Types) for the level of data available for all data types._

Type | Source | Commodities | Geography | Years
:--- | :----- | :---------- | :-------- | :----
[Federal Revenue by Location](Data-Catalog#federal-revenue) | ONRR | _all_ | states, counties, offshore | 2006-2015

1. DOI Revenue data describes federal revenue from natural resource extraction on federal land and waters.
  * Revenues are measured in US dollars, and are collected on a calendar year basis.
  * They relate to both onshore (counties) and [offshore areas](#offshore-areas).
1. They come from the [Department of Interior]'s Office of Natural Resources Revenue, or [ONRR]. There are two files in CSV format:
  * County revenues (from which we can derive state revenues)
  * Offshore revenues (by region and planning area)
1. Source columns include:
  * Calendar year (2004-2013)
  * Geographic area
  * Commodity
  * Revenue type
  * Product
  * Revenue total ($)
1. Revenue is organized geographically:
  * Onshore by state and county
  * Offshore by region, planning area, and protraction
1. Gotchas:
  * Revenue numbers are formatted in the source CSV with the dollar sign and commas, e.g. `$ 9,480,892.00`.
  * Revenues may be negative! ONRR refers to these as "adjustments", and they account for revenues from overpayment in previous years.
  * Negative revenues are formatted with parentheses, e.g.: `$ (2,165.80)`

## <a name="company-revenue" href="https://useiti.doi.gov/explore/federal-revenue-by-company">Federal Revenues by Company</a>
_Note: see our [data type overview](https://github.com/18F/doi-extractives-data/wiki/Data-Types) for the level of data available for all data types._

Type | Source | Commodities | Geography | Years
:--- | :----- | :---------- | :-------- | :----
[Federal Revenue by Company](Data-Catalog#company-revenue) | ONRR & IA | _all_ for ONRR, _none_ for IA | none | 2013-2015

1. This is revenue data by company as received by the US government
1. We get this data from [ONRR]
1. The data on the beta site contained:
  * Company name
  * Revenue type (rent, bonus, royalty, other revenues)
  * Commodity
  * Revenue ($)
1. The data on version next will have:
  * Company name
  * Revenue type (rent, bonus, royalty, other revenues, offshore inspection fees, civil penalties, permit fees, aml fees)
  * Commodity
  * Government-reported Revenue ($)
1. This data does not have geography.
1. Gotchas:
  * As with [federal revenue](#revenue), this data contains some negative values or "adjustments".
  * ONRR expects to have another revenue type in updates to this dataset in the January/February timeframe: renewable energy collections from BLM. This will be in "megawatt capacity fees".
  * We originally had hoped to display company-reported revenues in this same interaction, but it turns out that we didn't ask for the same columns/types of information in the company-reported data so we can't combine the datasets. The company-reported information will be available as a download.
  * Federal corporate income tax payments will be shown elsewhere on the site.

## <a name="disbursements" href="https://useiti.doi.gov/explore/disbursements">Disbursements</a>
_Note: see our [data type overview](https://github.com/18F/doi-extractives-data/wiki/Data-Types) for the level of data available for all data types._

Type | Source | Commodities | Geography | Years
:--- | :----- | :---------- | :-------- | :----
[Disbursements](Data-Catalog#-disbursements) | ONRR | _n/a_ | Depends on fund, mostly by state | 2012-2013

1. This is the amount of money earned from extraction on federal lands disbursed to various legislated funds.
1. This is provided by ONRR.
1. Source columns include: 
  * Year (by government fiscal year)
  * Fund (historic preservation act, land and water conservation act, u.s. treasury, states, indian tribes, bureau of reclamation, other)
  * Source (onshore or offshore)
  * State (where `fund` === `state`)
  * Total ($)
1. We have 2012 through 2015 data.
1. Gotchas
  * Since the buckets of money are mostly legislated amounts, the difference between years is negligible and comparisons across years does not add much value.
  * One tricky point of policy is that for the Land and Water Conservation Act, the bucket amount is legislated, but must be approved for spend by Congress every year. It does not always get approved to their bucket is not a true representation of $$s-to-conservation.
1. Notes
  * We have a more detailed breakdown of data for the Land and Water Conservation Act (amounts granted to specific projects in specific states from 2011 - 2014). The Excel file is on the share drive. It is from DOI.
  * We have a request out for a similar breakdown for Historic Preservation Act data, but we don't expect it in time for December launch.

## <a name="federal-production" href="https://useiti.doi.gov/explore/federal-production">Production on Federal Lands and Waters</a>
_Note: see our [data type overview](https://github.com/18F/doi-extractives-data/wiki/Data-Types) for the level of data available for all data types._

Type | Source | Commodities | Geography | Years
:--- | :----- | :---------- | :-------- | :----
[Federal Production](Data-Catalog#federal-production) | ONRR | _all_ | states, counties, offshore | 2006-2015

1. Production data details the actual commodity volumes *produced* by the companies that extract natural resources on federal land and waters.
1. Production figures come from [ONRR] in one excel file
1. Source files include the following columns:
  * Calendar year (2006-2015)
  * Product (typically with units in parentheses, e.g. `Fuel Gas (mcf)` or `Oil (bbl)`)
  * State/Offshore Region
  * FIPS Code
  * CPS/Planning Area
  * Production volume (in product-specific units)
  * Onshore/Offshore
  * Category
1. Revenue is organized geographically:
  * Onshore by state and county
  * Offshore by region, planning area
1. Gotchas:
  * Production volumes can't be summed up across products because they're each measured in different units and have different uses.
  * Some data is withheld at the county level (for example, where there is only one mine per county)

## <a name="all-production" href="https://useiti.doi.gov/explore/all-lands-production">Production on All Lands and Waters</a>
_Note: see our [data type overview](https://github.com/18F/doi-extractives-data/wiki/Data-Types) for the level of data available for all data types._

Type | Source | Commodities | Geography | Years
:--- | :----- | :---------- | :-------- | :----
[All-lands Production](Data-Catalog#all-production) | EIA | oil, gas, coal, renewables | states, counties (for coal) | 2006-2015

1. This is historical production data by state (and county for coal) and offshore area for coal, oil, gas and renewables. We have data for calendar years 2004 through 2013. This data is different than the previous category in that it doesn't matter who owns the land/water/resources. This data includes the previous category, Production on Federal Lands and Waters. 
1. The data goes down to the state level, with the exception of Coal, which goes down to the county level.
1. It comes from the Energy Information Agency, or [EIA].
1. Source File include the following columns
  * Year (2004-2013)
  * Region
  * Commodity
  * Volume (in product-specific units)
  * Product (typically with units in parentheses, e.g. Fuel Gas (mcf) or Oil (bbl))
1. Original data tables from EIA are:
  * [Crude oil](http://www.eia.gov/dnav/pet/pet_crd_crpdn_adc_mbbl_a.htm)
  * [Natural gas](http://www.eia.gov/dnav/ng/ng_prod_sum_a_epg0_fgw_mmcf_a.htm)
  * [Coal](http://www.eia.gov/coal/data.cfm)
  * [Renewables](http://www.eia.gov/electricity/data/browser/#/topic/0?agg=2,0,1&fuel=06fo&geo=g0fvvvvvvvvvo&sec=g&freq=A&start=2001&end=2014&ctype=linechart&ltype=pin&rtype=s&pin=&rse=0&maptype=0)
1. Gotchas:
  * With the exception of Renewables, Production volumes can't be summed up across products because they're each measured in different units and have different uses.
  * Renewables breaks down by natural resource type, but we don't have clear guidance from the MSG level of detail to show here. We have:
    * “All Other Renewables” and “Biomass (total)” are major categories
    * “All Other Renewables” includes Wind, Solar, Geothermal, and Biomass (total)
    * “Biomass (total)” includes Wood and wood-derived fuels and other biomass
    * The total production for a given state is the sum of “Conventional Hydroelectric” and “All Other Renewables”
  * For coal, each year there are entries that have a `Mine State` value of `Refuse Recovery`. We think refuse recovery is going back to old mines and successfully producing additional coal. For the Decemeber 2015 release, we are leaving these fields/data out because this data does not have a state associated with it.
1. Web adaptations to data:
  * Combined “All Renewables” category, which production totals of all renewables for a given state and year.
  * Omitted all states or counties without production values.
  * For Oil, units changed from “Thousand barrels” to “bbl”, and adjusted the production values accordingly.
  * For Renewables, units changed from “Kwh” to “Mwh”, and adjusted the production values accordingly.
  * For Coal, localities were not defined, so County, Parish, Census Area, and Borough were appended to be consistent with the rest of EITI Data.


## <a name="exports" href="https://useiti.doi.gov/explore/exports">Exports</a>
_Note: see our [data type overview](https://github.com/18F/doi-extractives-data/wiki/Data-Types) for the level of data available for all data types._

Type | Source | Commodities | Geography | Years
:--- | :----- | :---------- | :-------- | :----
[Exports](Data-Catalog#exports) | Census | _some_ | states | 2012-2015

1. Exports data describes the amount of money earned in each state, expressed in terms of US dollars and each state's share of economic exports. 
1. The data comes from [US Census](https://www.census.gov/foreign-trade/statistics/state/data/index.html) in Excel format, and lists the top 25 exports for each state from 2011-2014 by [HS6 code][HS6].
1. The source data has one row per state and "rank" (0-25), each with:
  * The [HS6] code
  * An abbreviation describing the commodity
  * The value ($) and share (%) of state exports for each year from 2011-2014, each expressed as a separate column (e.g. `val2011`, `share14`)
  * A column labeled "change", which *appears* to be the percent difference between the 2011 and 2014 numbers, but isn't.
1. This data is only organized by state (no counties, no offshore areas)
1. Gotchas:
  * We've had to determine which [HS6] codes map to the commodities that we care about, which is difficult, and probably means that we've got gaps in our data. Here is [the mapping](https://github.com/18F/doi-extractives-data/blob/master/data/exports/parse-census-commodities.js#L34-L61) we're using as of November 2016:
      - `260112`: Iron
      - `2603`: Copper
      - `261610`: Silver
      - `261690`, `710811`, `710812`: Gold
      - `2701`: Coal
      - `2709`, `2710`, `2713`, `2714`, `2715`: Oil
      - `2711`: Gas
      - All others that begin with 25, 26, or 28 — Nonenergy minerals
      - We are not including HS codes in the 70s series
  * Because the data only lists the top 25 commodities, it's very likely that there is *some* data for many natural resources in most states, but most of it will appear as zero.
1. Related discussion in issues:
  * [Mapping HS6 codes to mineral commodities, #517](https://github.com/18F/doi-extractives-data/issues/517)
  * [More detailed explanation of top 25 impacts on data, #605](https://github.com/18F/doi-extractives-data/issues/605)
  * [Discussion about removing national exports from site and related data limitations, #948](https://github.com/18F/doi-extractives-data/issues/948)
  * [More discussion on how to implement and explain what the exports data actually shows, #1376](https://github.com/18F/doi-extractives-data/issues/1376)
  * [Final HS6 code mapping, #2031](https://github.com/18F/doi-extractives-data/issues/2031)


## <a name="salary-employment" href="https://useiti.doi.gov/explore/jobs">Wage and Salary Employment</a>
_Note: see our [data type overview](https://github.com/18F/doi-extractives-data/wiki/Data-Types) for the level of data available for all data types._

Type | Source | Commodities | Geography | Years
:--- | :----- | :---------- | :-------- | :----
[Wage & Salary Employment](Data-Catalog#salary-employment) | BLS | **State.** Oil and gas (211), coal (2121), iron (21221), gold (212221), copper (212234), solar (221114), wind(221115), geothermal (221116) . **County.** one category called 'extractive industries' (21) that includes everything but renewables, though you could add renewables manually. | states (with commodities), counties (no commodities) | 2006-2015

1. This data describes the number of people (full-time and part-time) employed in natural resource extraction that receive wages or salaries from companies.
1. It comes from the Bureau of Labor Statistics, or [BLS], specifically the Quarterly Census of Employment and Wages. The best way to get this data is from this page: http://www.bls.gov/cew/datatoc.htm and to download CSVs single files annual averages (you will need to load titles). 
1. Use Annual Average Employment, not Quarterly numbers
1. Geographic considerations:
  * At the state level, break out by natural resource type, while at the county level, provide a total for extractive industries
  * At the county level, do not break out by natural resource type because there are too many anomalies to get a 10 year trend. Instead, just provide one extractive industry wide number. 
1. Gotchas:
  * To get renewables, you have to look in a different NAICS sector, 22 for Utilities instead of 21 for Mining. Renewable codes are: Solar 221114, Wind 221115, Geothermal 221116.
  * To get nonrenewable subindustries, use 21 for Mining as the overarching category. Within Mining, these codes are mutually exclusive and address relevant subindustries: Oil and Gas 211, Coal 2121, Iron 21221, Gold 212221, Copper and Nickel 212234. To get a nonenergy mineral total, add Metal Ore Mining 2122 and Nonmetallic Mineral Mining and Quarrying 2123. 
  * In the county level extractive industry wide number, need to decide whether to include renewables, which won't be included in self-employment and some other data sources. Given that renewables are only a few thousand people nationally, may not be worth it to try and figure it out at the county level.
1. Related discussion in issues:
  * [Original thought on NAICS codes, #646](https://github.com/18F/doi-extractives-data/issues/646)
  * [Differences between BLS and BEA wage and salary data, #923](https://github.com/18F/doi-extractives-data/issues/923)
  * [Tracking down bugs in jobs data display, #1092](https://github.com/18F/doi-extractives-data/issues/1092). In particular, [discussion starting here](https://github.com/18F/doi-extractives-data/issues/1092#issuecomment-164752447) on MSG decisions around what to include.
  * [Making clear that one type of jobs data is county-level, but the other isn't, #1492](https://github.com/18F/doi-extractives-data/issues/1462)

## <a name="self-employment" href="https://useiti.doi.gov/explore/jobs">Self-Employment</a>
_Note: see our [data type overview](https://github.com/18F/doi-extractives-data/wiki/Data-Types) for the level of data available for all data types._

Type | Source | Commodities | Geography | Years
:--- | :----- | :---------- | :-------- | :----
[Self-Employment](Data-Catalog#self-employment) | BEA | one category called 'extractive industries' (21) that includes everything but renewables | states | 2006-2015

1. This data describes the number of people (full-time and part-time) that are self-employed in natural resource extraction. Self-employed people don't receive wages/salary from a company because they own the company, either as a sole proprietor, in a partnership, or in a small business.
1. It comes from the Bureau of Economic Analysis, or [BEA], but must be calculated, by subtracting SA27N Full- and Part-Time Wage and Salary Employment by NAICS Industry from SA25N Full- and Part-Time Employment by NAICS Industry. These tables are available [here](http://www.bea.gov/itable/iTable.cfm?ReqID=70&step=1#reqid=70&step=1&isuri=1). Once on that page, click on "Annual State Personal Income and Employment" and use tables SA27N and SA25N within that section.
1. At the state level provide a total for NAICS 21, Mining, the equivalent of extractive industries, do not break out by sub-category/natural resource type, because it won't align neatly with categories. At the county level, do not provide self-employment data, because one of the tables is not available.
1. Gotchas:
  * This data includes some double counting because people appear on multiple tax forms and the county for partnerships is a sample-based calculation. We should note that on the site.

## <a name="gdp" href="https://useiti.doi.gov/explore/gdp">GDP</a>
_Note: see our [data type overview](https://github.com/18F/doi-extractives-data/wiki/Data-Types) for the level of data available for all data types._

Type | Source | Commodities | Geography | Years
:--- | :----- | :---------- | :-------- | :----
[GDP](Data-Catalog#gdp) | BEA | one category called 'extractive industries' that includes everything but renewables | states | 2006-2015

1. This data describes the contribution of natural resource extraction activities to national and state-level economic "size", or [gross domestic product][GDP], measured in US dollars.
1. The data comes from the US Bureau of Economic Analysis, or [BEA], and is accessed via [their API](http://www.bea.gov/API/signup/index.cfm) ([user guide](http://www.bea.gov/API/bea_web_service_api_user_guide.htm)).
  * For national figures, we access the `GDPbyIndustry` dataset with the following parameters:
    * `Industry=21` [NAICS code 21](https://www.census.gov/econ/isp/sampler.php?naicscode=21&naicslevel=2) describes "Mining, quarrying, and oil and gas extraction")
      > :warning: The USEITI Report breaks NAICS code 21 down into its three constituent codes: [211](https://www.census.gov/econ/isp/sampler.php?naicscode=211&naicslevel=3), [212](https://www.census.gov/econ/isp/sampler.php?naicscode=212&naicslevel=3) and [213](https://www.census.gov/econ/isp/sampler.php?naicscode=213&naicslevel=3). We can do the same by passing `Industry=211,212,213` and summing up the numbers to get the overall total.

    * `TableID=5`, which gives us "Value Added by Industry as a Percentage of GDP"
    * `Frequency=A` for annual frequency
  * For state figures, we access the `RegionalProduct` dataset with the following parameters:
    * `GeoFips=STATE` to get state-level data
    * `KeyCode=GDP_SP` gives us "GDP in current dollars (state annual product)"; see [key-codes.json](https://github.com/18F/doi-extractives-data/blob/master/data/_input/bea/key-codes.json) for possible values
    * In order to get the percentage of total GDP, we then request both `IndustryId=1` (all industries) and `IndustryId=6` (this is the equivalent of NAICS code 21), and calculate the percentage by dividing the latter by the former value.
1. Source columns include:
  * Year
  * Industry code and description
  * GDP contribution ($)
  * For states, region name and FIPS code
1. The API does have some quirks:
  * The `IndustryDescription` JSON key is misspelled as `IndustrYDescription`. Our JavaScript [accounts for this](https://github.com/18F/doi-extractives-data/blob/037ba8dca98b6cc35769328f5da1f1ead6c91bfd/data/bin/get-bea-data.js#L102) and should continue working if they fix the typo.


## <a name="other"></a>Other Useful Information

### Offshore Areas
Offshore areas are managed by the Bureau of Ocean Energy Management, or [BOEM]. Offshore areas are divided into four primary **regions**:

![a map of BOEM offshore regions](http://www.boem.gov/uploadedImages/BOEM/Oil_and_Gas_Energy_Program/Resource_Evaluation/MapofOCSRegions.jpg)

Each region is then subdivided into a number of smaller **planning areas**, each with a unique three-letter code:

* Alaska
  * `ALA`: Aleutian Arc
  * `ALB`: Aleutian Basin
  * `BFT`: Beaufort Sea
  * `BOW`: Bowers Basin
  * `CHU`: Chukchi Sea
  * `COK`: Cook Inlet
  * `GEO`: St. George Basin
  * `GOA`: Gulf of Alaska
  * `HOP`: Hope Basin
  * `KOD`: Kodiak
  * `MAT`: St. Matthew-Hall
  * `NAL`: North Aleutian Basin
  * `NAV`: Navarin Basin
  * `NOR`: Norton Basin
  * `SHU`: Shumagin
* Atlantic
  * `FLS`: Florida Straits
  * `MDA`: Mid Atlantic
  * `NOA`: North Atlantic
  * `SOA`: South Atlantic
* Gulf
  * `CGM`: Central Gulf of Mexico
  * `EGM`: Eastern Gulf of Mexico
  * `WGM`: Western Gulf of Mexico
* Pacific
  * `CEC`: Central California
  * `NOC`: Northern California
  * `SOC`: Southern California
  * `WAO`: Washington-Oregon

Planning areas are further subdivided into **protraction areas**, listed [on BOEM's site](http://www.boem.gov/Official-Protraction-Diagrams/).


[Department of Interior]: https://www.doi.gov/
[ONRR]: http://onrr.gov/
[BOEM]: http://www.boem.gov/
[HS6]: http://unstats.un.org/unsd/tradekb/Knowledgebase/Harmonized-Commodity-Description-and-Coding-Systems-HS
[GDP]: https://en.wikipedia.org/wiki/Gross_domestic_product
[BEA]: http://www.bea.gov/
[BLS]: http://www.bls.gov/
[EIA]: http://www.eia.gov/