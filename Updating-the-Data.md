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

