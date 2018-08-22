This page will show the Pattens for using go4api, it includes:
----------
## 1. Basic Execution (no data dependency)
-- Single data hard-coded test case (json)  
-- Multiple data hard-coded test cases (jsons), with priority and dependency  
-- Single template json with csv data files(s), the csv data to render the json  
-- Single template json with csv data files(s), the csv data to render the json, with priority and dependency  

## 2. Scenarion Execution (has data dependency)
-- Parent case with outputs file  
-- Child case with inputs file, along with dependency  

## 3. Fuzz testing
-- Mutation testing, based on the valid test data base  
-- Random testing, based on the definition of the API and its required fields  