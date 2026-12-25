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


