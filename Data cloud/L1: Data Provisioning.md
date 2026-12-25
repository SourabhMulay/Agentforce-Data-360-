## Data Provisioning

When provisioning data 360, you can choose to either enable it within your existing production salesforce org or create a separate dedicated salesforce org for data 360. 

Create a Separate org if you need isolation, else use Same. 

> Data Cloud One is salesforce MULTI ORG connectivity architecture.

So if you have multiple orgs, you can use data cloud one to connect data cloud to all those. 

<hr>

<img width="1478" height="844" alt="image" src="https://github.com/user-attachments/assets/435322be-2663-40e7-bde9-f4fc2fc7d534" />

<hr>


## Data Cloud Sandboxes

How Data 360 works in sandbox env?  Data cloud support all sort of sandboxes (Developer, developer pro, partial copy, full copy).
No actual data gets replicated but only the metadata! usually full copy took data as well but that's not the case with data 360.

Not all data cloud features works in sandbox! checkout the documentation:

https://help.salesforce.com/s/articleView?language=en_US&id=data.c360_a_data_cloud_sandbox.htm&type=5

<hr>

Standard features of Data 360.

1. Data Explorer

   Data explorer is user interface tool that allows user to view and interact with data from various objects such as Data Lake Objects (DLO), Data Model Objects (DMO's), calculated Insights Objects Or Data Graph.

   Here you can personalized your view by editing the columns and use filters to show only the most relevant data for the selected objects.

   You can show up to 10 columns, which are organised alphabetically by default. You can also sort the data.


<img width="1494" height="803" alt="image" src="https://github.com/user-attachments/assets/b69d1443-590e-4af6-890b-3165adf7778f" />


2. Profile Explorer

   Profile explorer in salesforce data 360 is tool that provides a comprehensive and unified view of customer profile. It allows users to search and explore unified individual or account profiles by attributes such as name, email, phone or ID. This unified profile serves as a single source of truth for customer data, incorporating behavioral, historical and contact information from various sources.

You can search by attributes as well.

3. Query Editor

   Data 360 uses SQL queries to fetch the data. You can build, execute the query in query editor. on DMO, DLO, Calculated insights you can run the query.

This is only for data extraction so you can't really update the data from here.

<img width="1490" height="824" alt="image" src="https://github.com/user-attachments/assets/3174da9f-3aa0-4163-b0af-8972fa7a22c7" />
   
<hr>


