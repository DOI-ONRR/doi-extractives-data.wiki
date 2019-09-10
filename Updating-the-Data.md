Instructions for updating the data are described in each of the dataset-specific subdirectories under [the data directory](/18F/doi-extractives-data/tree/master/data).

Data file names:
  * production_volumes.xlxs - Monthly Production Volumes for Oil, Gas, and Coal

Updating Data on the NRRD website with excel files:
1. Review file and ensure the following names match:
    * File Name
    * Sheet Name
    * Column Names
    * Data values that are strings (Example: Onshore, Offshore, Oil & Gas, etc...)
1. Open Github Desktop or other favorite tool
1. Switch to dev branch and pull the latest changes
1. Create a new branch in our github repository from the dev branch
1. Update the excel file with the new file
    * Files are currently located in \doi-extractives-data\gatsby-site\src\data-graphql
1. Commit Changes
1. Push Changes
1. Review Changes on Federalist
1. If changes look correct, create a pull request to merge the branch into dev and add your reviewers
1. Once approved merge the changes

### Checklist

Use the following checklist to check features on the website when updating data files.

Production Monthly (monthly_production)	
- [ ] Homepage: monthly bar charts
- [ ] Download: xls and csv files updated with correct dates and file size

Production Calendar Year (calendar_year_production)	
- [ ] Homepage: CY bar charts
- [ ] State pages ( check a state with a lot of production ex: WY or NM, one with a lot of withelds ex: WY or UT, and one with no production ex: Maine): commodities bar charts and by county maps & table 
- [ ] Offshore pages: commodities bar charts and by offshore area maps & table 
- [ ] Explore data:  Federal bar charts trends by resources 
- [ ] Download: xls and csv files updated with correct dates and file size

Production Fiscal Year (fiscal_year_production)	
- [ ] Homepage: FY bar charts
- [ ] Download: xls and csv files updated with correct dates and file size

Revenue Monthly (monthly_revenue)	
- [ ] Homepage: revenue trends charts
- [ ] Hompage: monthly bar charts
- [ ] Download: xls and csv files updated with correct dates and file size

Revenue Calendar Year (calendar_year_revenue)	
- [ ] Homepage: CY bar charts
- [ ] Explore data: Filterable revenue data table 
- [ ] Explore data: Revenue detail by phase 
- [ ] Explore data: bar charts revenue trends by resource 
- [ ] State pages: revenue detail by phase 
- [ ] State pages: commodities bar charts and by county maps & table 
- [ ] Offshore pages: commodities bar charts and by offshore area map & table 
- [ ] Download: xls and csv files updated with correct dates and file size

Revenue Fiscal Year (fiscal_year_revenue)	
- [ ] Homepage: FY bar charts
- [ ] How it works: Native American revenue table 
- [ ] Explore data: Filterable revenue data table 
- [ ] Download: xls and csv files updated with correct dates and file size

Federal Revenue by Company (federal_revenue_by_company_CY2013-CY2018)	
- [ ] Federal revenue by company: total revenue by type & company data
- [ ] Download: xls and csv files updated with correct dates and file size

Disbursements Monthly (monthly_disbursements) 	
- [ ] Homepage: disbursements trends
- [ ] Download: xls and csv files updated with correct dates and file size

Disbursements Fiscal Year (disbursements)	
- [ ] Homepage: FY bar chart
- [ ] Explore data: by recipient table
- [ ] Download: xls and csv files updated with correct dates and file size"
