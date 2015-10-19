This is where we're organizing information about the data. When we're done, there will be a section for each data set that lists:

1. What the data is: a brief description, units, etc.;
1. Its source (either one or more URLs or the name and email address of whoever sent it to us);
1. A list of source columns;
1. Any geographical hierarchy contained in the data;
1. Any gotchas or other weirdnesses with the data.


## Revenue
1. Revenue data describes federal revenue from natural resource extraction.
  * Revenues are measured in US dollars, and are collected on a calendar year basis.
  * They relate to both onshore (counties) and [offshore areas](#offshore-areas).
1. They come from the [Department of Interior]'s Office of Natural Resource Revenue, or [ONRR]. There are two files in CSV format:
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


## Production

1. Production data details the actual commodity volumes *produced* by the companies that extract natural resources on federal land and waters.
1. Like [revenue](#revenue), production figures come from [ONRR] in two CSV files:
  * One for onshore production (counties)
  * Another for offshore production ([offshore areas](#offshore-areas))
1. Source files include the following columns:
  * Calendar year (2004-2013)
  * Geographic area
  * Commodity
  * Volume type
  * Product (typically with units in parentheses, e.g. `Fuel Gas (mcf)` or `Oil (bbl)`)
  * Sales volume (in product-specific units)
1. Revenue is organized geographically:
  * Onshore by state and county
  * Offshore by region, planning area, and protraction
1. Gotchas:
  * Production volumes can't be summed up across products because they're each measured in different units and have different uses.

### Other Useful Information

##### Offshore Areas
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