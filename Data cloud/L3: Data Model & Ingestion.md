# Define Data Model Concepts in Data 360

Different types of data model. So when and how can we use DLO, DMO, DSO? 

Let see what is Standard Data Model first:

<img width="1165" height="490" alt="image" src="https://github.com/user-attachments/assets/1b82f349-0e0b-4ab5-bd39-e482f7333169" />

<hr>

1. Data Source Object (DSO)

   An object of data ingested as is from the original data source. Lets say we have 10 column in source data and same we'll have with ingested one. This is the original file (csv) format or transient data storage in case of build in connectors (eg some cloud).

2. Data Lake Object (DLO)

  Once we have DSO on ingestion, Salesforce automatically creates DLO (Lake Object). When the data stream is created, Data 360 automatically creates a locally stored data lake object with same name. **The DLO includes transforms and system source Ids in addition to the raw data source.** Good part with DLO is that here you can enhance the source data. (like you can create formula field that this level)

3. Data Model Object DMO (Harmonization)

   We always do mapping from DLO to DMO. (consistent data) Harmonized grouping of data created from data streams, insights and other sources. DMO is nothing but a final product comes out of raw products.

Frequently used DMO's:

<img width="1177" height="664" alt="image" src="https://github.com/user-attachments/assets/f02dfee2-3ac6-41f3-b2df-29fd0ca3b524" />

The individual DMO represent person or a customer, it take like firstname, lastname, dob. Case DMO is nothing but a support tickets data (service cloud). Contact points used for communication purposes.

