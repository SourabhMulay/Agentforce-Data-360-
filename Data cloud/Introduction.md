# Introduction

Data Process:

1. Provisioning
2. Data Ingestion
3. Data Mapping (Harmonization)
4. Identity Resolution (unification)
5. Insight and analytics
6. segmentation
7. activation

the first 4 points are related to data preparation and last 3 is Data consumption. 

<hr>

Suppose we have multiple orgs which has different purpose. Lets say Sales, Service, Revenue etc and combined we need a 360 view or lets say they share comman data like account is important in case of service and sales cloud utilities. So the Data cloud can be connected with multiple orgs to harmonise the data. unify profiles with related data, it can build insights on unified profiles, it can segment harmonised data and activate data to drive relevant experiences.

<hr>

### How data 360 works

First step is to identify the data sources! Like Data source can be multiple orgs for sales, service cloud or can be external system like aws, azure or can be unstructured data sources. So first identify the data source and then we can connect it to data cloud. 

Then we have to utilise the Data ingestion API's for batch data ingestion or it can be streamed. 

1. Batch data ingestions (Not a real time data)
2. Streaming Data Ingestions (Ingestions based on Events and with help of API's feed into data 360)

Once data has been ingested then we have to do HARMONISATION. Harmonization is way of converting the data stored in external system and map that data into salesforce data 360 schema. This schema is reffered as Customer 360. This is important steps as Data 360 algorithms works effectively in customer 360 schema. and you'll mapp the external system data to the Data 360 schema. and algorithms or the processing of the data done in data 360 so harmonization is very important step. 

Once harmonization is done then we need a Data Unification. In this step all the ingested data goes under unification process using which we can find the record belongs to the same customer. This we can have 360 degree view of each customer. so lets say account can have multiple contacts, opportunities or cases so here belongs to that customer we have a unified data. It's a part of Identity resolution process, you'll bring multiple records belongs to that customer and run a matching rule and resolution rules on those records and then generate a 360 view. As part of data cloud we always create a unified profile of a customer. 



