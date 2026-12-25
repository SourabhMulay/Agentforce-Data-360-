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

### Data Space

Data space is logical partition to organize your data for profile unification for insight or for marketing. Suppose you have brand X and that brand want to run marketing diff for diff customer, So you can logically partition the data to organize using data space.

<img width="834" height="610" alt="image" src="https://github.com/user-attachments/assets/09ffc26a-d43a-4638-a694-ef227d26861f" />

You can segregate the data, metadata and processes by categories, such as brand, region or department. once segregated, users can be granted access to a data space. 

**During data ingestion phase, we decide in which data space we want to store new data stream.**

#### Implement Data Space

Every data cloud org is created with default data space. until you create other data spaces, all data cloud objects are mapped to default data space.

1. go to data cloud setup
2. under feature management, click data spaces.
3. click new and give the data space a unique name that identifies its brand, region or department.
4. Enter Unique Data space PREFIX. starting with letter and including upto 3 alphanumeric chars.
5. after you save you cant change prefix.

For example: If the individual DMO is in two data spaces: Data space 1 with prefix DS1 and data space 2 with prefix DS2. When the individual DMO is mapped to the data spaces, the object API names are DS1_individual_dlm and DS2_individual_dlm. So that's why prefix are important to identify same entity among diff data spaces.

Create Data space:

<img width="1490" height="785" alt="image" src="https://github.com/user-attachments/assets/2f13608f-9739-437a-9d8c-bb4eeace54fb" />

How to provide permissions? 

By default the users with standard permission set (Except data cloud architect) are granted access to default data space. 

Create additional permission sets and customize which data space they're associated with to change how users can view, update or manipulate data in your orgs data space.

process:

1. Permission sets
2. Select permission set you want to associate data space with.
3. Under apps select data cloud data space management.
4. for data spaces click edit. select data spaces to associate with.
5. To add feature permissions within an associated data space, click a data space name and click edit.
6. select whether the users associated with the permission set can customize features or only view them.

<img width="2904" height="1244" alt="image" src="https://github.com/user-attachments/assets/52a6b803-9b9c-4561-bd08-27e74f97c034" />

<img width="1484" height="595" alt="image" src="https://github.com/user-attachments/assets/e80b88c1-b86a-4169-911a-fda003c65372" />


click on data space whom access is provided:

<img width="1493" height="657" alt="image" src="https://github.com/user-attachments/assets/b32fa950-52c6-4020-bd26-2a2de4751054" />

<img width="2300" height="1316" alt="image" src="https://github.com/user-attachments/assets/fe045c3a-2e8a-46cd-a67e-e8954f8531d3" />

Object Permissions:

<img width="1273" height="691" alt="image" src="https://github.com/user-attachments/assets/aaf08f74-3c42-4e8b-ac82-c724ddd7bcd8" />


<hr>



