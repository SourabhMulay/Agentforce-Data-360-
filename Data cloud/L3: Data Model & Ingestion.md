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


### Data Categories in Data Cloud. (Profile, Engagement and Other)

Data category explains what kind of data you're ingesting in data cloud. you cannot change once the category is fixed for some x amount of data. It must be decided in planning phase. 

What are diff factors you should consider! **IMPORTANT: Segmentation is allowed on Profile Category Type only. Salesforce now a days allow on some DMO's which are engagement type.** You cannot run segmentation of "Other" Category!!! 

<img width="1189" height="603" alt="image" src="https://github.com/user-attachments/assets/3f566f0e-d5b3-4a92-a17a-164ad427e04c" />

Engagement Data: Event time field plays important role here. that field is immutable. Because it answers "when something happened" like when customer booked resort. (Bookings, claims, Orders) So this is event driven data.

<img width="1212" height="634" alt="image" src="https://github.com/user-attachments/assets/68bc284a-57d5-4a26-8cdd-666c259b719a" />

When something is not Engagement or Profile then it associate with "Other" as data category. (NO SEGMENTATION ALLOWED)

<img width="1186" height="532" alt="image" src="https://github.com/user-attachments/assets/87695fa3-c0bb-4e68-83da-bf4c721dab59" />

<hr>

### Setting Primary Keys

Before setting Primary Keys you must analyze the data before.  PRIMARY KEY is Mandatory!

<img width="1208" height="556" alt="image" src="https://github.com/user-attachments/assets/ff063b42-c07a-4e5a-aa4b-99271b61c76f" />

here in individual information DMO, we have individual ID as the primary KEY. But in contact Points there is no single source of truth that tells use which column should act as a primary key. So this should be analyzed in planning phase.

How can we solve this problem where we dont have any primary key. Here we can think about approaches! first will be to analyze the data if it's still not possible then you can use formula field like structure. Lets say merging two or more fields to gether with some random joining operator and create a primary key.

<img width="1201" height="612" alt="image" src="https://github.com/user-attachments/assets/9ca5b8e1-2944-4df7-8e86-62c5e2ecfd44" />

Lets say we have data:

Member Id: 1312 and Email: K@gmail.com

now the primary key defination will be 1312_k@gmail.com. 

Now here the Upsert will be the problem if I change the email Address of that record. Suppose email changes then whatsoever record we are updating or trying to update will create a new record in DB.

<img width="1185" height="608" alt="image" src="https://github.com/user-attachments/assets/a709e2e0-d443-490b-b49f-9dee834b5a3f" />

**So that's why IMMUTABLE FIELDS are needed in case of PRIMARY KEY.**

<img width="1159" height="471" alt="image" src="https://github.com/user-attachments/assets/e6c0167a-1577-4a65-9db7-b377fa2dacd4" />

<hr>


## Data Ingestion

<img width="1215" height="643" alt="image" src="https://github.com/user-attachments/assets/81fbc91f-3ace-4884-9951-73bd4dcbe3a0" />

Step by step approach to be followed on Data Ingestion.

1st step is to identify the data sources! Salesforce provided the connectors by default so you can connect with that external system with appropriate authentication. Then select the Object or data set, likely if you wanted to fetch the cases or accounts then select that standard entity in data cloud. You must define the data stream properties. (like for engagement category the event based fields needs to be set.) then you'll have to confirm the data source object schema. then you can apply transformations to transform the data and then configure the refresh mode and set the schedule. (Refresh Settings)

<img width="1095" height="620" alt="image" src="https://github.com/user-attachments/assets/70068eac-be2d-4fc1-9091-4edc47c57a63" />

Available Ingestion methods:

<img width="1186" height="559" alt="image" src="https://github.com/user-attachments/assets/289b621b-4afd-4a29-a87d-22c821f78566" />

#### Salesforce Ingestion Approaches

Bulk Ingestion and streaming ingestion are two foundational approaches for bringing data into analytics or data platforms, each with distinct strength and use cases. 

<img width="1181" height="530" alt="image" src="https://github.com/user-attachments/assets/535d3650-f89d-4f7b-a310-d9e09becb650" />

Live events can be streamed and streaming cannot process large data volume. It's volume vs speed kind of comparision.

Look back Windows and delivery methods:

In Salesforce Data 360, a Lookback Window defines how far back in time the system should look at historical data when evaluating records or events.

<img width="1206" height="614" alt="image" src="https://github.com/user-attachments/assets/e6201fc1-19f4-4368-8cd7-5b3b0c27fb60" />

<hr>

### Ingestion Flow Overview

<img width="1183" height="568" alt="image" src="https://github.com/user-attachments/assets/1351efc4-b5da-4771-a3ca-d82fd4f0c6ef" />

As first step is to identify the data source and then you'll need to create a entity called Data Stream. Using data stream you can pull the data in data space. Once data is ingested in data cloud then system will create a Data Lake Object (DLO). Data will also be available in DSO (Data source object) and data in dso is raw. you can also do batch or streaming transformations (JOINING multiple table etc) and then data moved to DLO (Source data hydrated with transformations).

<img width="1197" height="616" alt="image" src="https://github.com/user-attachments/assets/b07e20b3-c067-416b-9079-66f2213d8a9d" />

We leverage the FORMULA FIELDs to enhance or enrich source data for mapping.

<img width="1183" height="564" alt="image" src="https://github.com/user-attachments/assets/0659c8f6-18bd-4ff6-be22-61fe44812807" />

<hr>

### Data Kits

Data kit is a specialized packaging mechanism primarily associated with data 360 that groups related metadata components that making it easier to migrate, deploy and version data cloud configurations across multiple salesforce environment orgs. 

<img width="1195" height="536" alt="image" src="https://github.com/user-attachments/assets/9c18cdde-7778-4b36-bf58-e1de9a1a0374" />

There are two types of Data kits, 

1. Standard Data Kit:

   Designed for interactive / manual deployments, such as packaging bundles for customers or sharing betwn Orgs. Used for smaller and more ad hoc migration scenarios.

3. DEVOps Data Kit

   Engineered for automating deployments across sandboxes, staging and product environments. Ideal for CICD. it's equipped for advanced version control and compliance need.

   
How to create a Data Kit:

<img width="2940" height="1288" alt="image" src="https://github.com/user-attachments/assets/ec3e2118-cfce-4eb3-b663-a4afc76beaa3" />

It has multiple things which we can include:

<img width="2432" height="8214" alt="image" src="https://github.com/user-attachments/assets/54f424d1-1180-48a9-bf01-1a9e8eda631b" />

You can also edit the publishing sequence. The data stream we already have discussed but here you can see the option "Data Stream Bundle".

What is Data Stream Bundle? It also called as Data Bundle. It's predefined , customizable group of objects, mappings, and definitions that accelerates and simplify bringing external or salesforce data into the data 360 env. 

A data bundle is defined by salesforce and acts as a ready to use data stream definition, including all necessary mappings from data source to the data 360 (DMO) structure. 

It includes, Related Data Objects, Field Mappings, Schema Definitions.

In Salesforce Data 360 (Data Cloud), a Data Stream Bundle is a collection of related data streams grouped together so they can be managed and deployed as a package. Think of it like a folder or package containing multiple data streams. Instead of packaging each data stream individually, you can group related streams into a bundle.

<hr>

For Hands on activity install the package:

> /packaging/installPackage.apexp?p0=04tWU000000HN3R password: ankitjain

Assign Car on Rental Admin permission set to user.

create some data by ruuning:

````
try {

 Map<String, Integer> deletionCounts = CarDataPreparationService.clearExistingTestData();
 Map<String, List<SObject>> testData =CarDataPreparationService.createComprehensiveTestData();
 
} catch (Exception e) {
    System.debug('❌ Error creating test data: ' + e.getMessage());
}
````

To see Data cloud setup option you must have data cloud architect permission set assigned. To complete the provisioning of instance of data cloud, go to data cloud setting and spin the instance. 

You can change the name of connected org, it's a good practice to maintain.

<img width="2978" height="1530" alt="image" src="https://github.com/user-attachments/assets/1aa3eccd-1735-4ca5-b26c-e176a8a2ac62" />


<hr>

## Data Ingestion

Open a data cloud application and create a new Stream:

We'll fetch it from CRM for now: (Contact Data)

<img width="2806" height="1430" alt="image" src="https://github.com/user-attachments/assets/0277b3ed-5158-4379-a50a-eab0c0a7b002" />

<img width="2852" height="1454" alt="image" src="https://github.com/user-attachments/assets/691d65b5-abd5-41bf-85a6-9a9155dd0e57" />

Lets see why formula fields! 

Suppose we have two data sources one is Salesforce and Other is AWS. and Both Getting Contact Details lets say Contacts from CRM and AWS_Contact from AWS. Now both have field BIRTH DATE, when we are getting it from SF it's in timestamp format and from AWS's format is Date format. So we need to mapped both to individual entity.

So if we have formula with type: Date then date-time converts to Date through formula field and from AWS as well there is no need as the data was field type Date only.

<img width="2876" height="1196" alt="image" src="https://github.com/user-attachments/assets/0bf2f89e-a81c-4cfa-b64d-02b09ac6d8c6" />

<img width="2868" height="1128" alt="image" src="https://github.com/user-attachments/assets/3baeffca-70b3-4fea-954c-ed36832df233" />

Created a Data Stream:

<img width="2442" height="1348" alt="image" src="https://github.com/user-attachments/assets/033b02b4-b7ae-43e3-bba9-b0b167269940" />

Create a new data Stream for custom Object:

<img width="2840" height="1442" alt="image" src="https://github.com/user-attachments/assets/4b92279f-d29b-41bf-8f95-e5508efcc0ba" />

<img width="2876" height="1516" alt="image" src="https://github.com/user-attachments/assets/00415089-6930-4444-8bc9-2f77b54b5780" />

<img width="2868" height="1466" alt="image" src="https://github.com/user-attachments/assets/2a32a3e2-f4ef-414c-bc10-f8a9cd9d1147" />

<hr>

## Data Ingestion From S3

Ingesting data from AWS s3 Bucket. we need to configure the connector first.

<img width="2998" height="1044" alt="image" src="https://github.com/user-attachments/assets/b203fa01-1d0a-4cb1-b690-642a3d645c2c" />

Click on New Connector:

<img width="2906" height="1444" alt="image" src="https://github.com/user-attachments/assets/cabcb241-ffa4-4233-ac8f-91e17f1c431d" />

Setup a Connection:

<img width="2892" height="1324" alt="image" src="https://github.com/user-attachments/assets/48677dd4-65af-4845-9429-f44788dd04ba" />

Connector is Active Now:

<img width="2446" height="490" alt="image" src="https://github.com/user-attachments/assets/b2b4b9a5-014f-451d-93b6-5e4e38bcf9e2" />

Now create a Data Stream:

<img width="2446" height="490" alt="image" src="https://github.com/user-attachments/assets/96ea6f26-3a47-423d-803d-f7918aa24b19" />

<img width="2842" height="1358" alt="image" src="https://github.com/user-attachments/assets/0a052a8a-45a3-4dce-93c9-65a31f794fe2" />

Now select the properties:

<img width="2804" height="1470" alt="image" src="https://github.com/user-attachments/assets/0216e8d0-ca79-4604-af20-1a1ad0b130f7" />

<img width="2770" height="1436" alt="image" src="https://github.com/user-attachments/assets/e4814ea3-6e5d-4c78-818f-9a51c0e7a059" />

create few formula fields as well.

<img width="2798" height="1464" alt="image" src="https://github.com/user-attachments/assets/2f79c907-6d93-4c1d-a647-cfb174da37f4" />

<img width="2782" height="1444" alt="image" src="https://github.com/user-attachments/assets/b653dccd-172e-48b1-9613-ec9d8366770f" />

Frequency you can set as per your requirements:

<img width="2808" height="1464" alt="image" src="https://github.com/user-attachments/assets/29f0a039-1a6d-49d5-a238-ee6510f7ebf1" />

Created a Data Stream:

<img width="2466" height="1288" alt="image" src="https://github.com/user-attachments/assets/d813189a-31c2-4fe8-8575-39e7bee02211" />

Create One more data Stream from S3 (S3 Order Headers.csv):

<img width="2452" height="1306" alt="image" src="https://github.com/user-attachments/assets/6d5c8e95-5f5d-4c64-b94e-1e94bed0222f" />

One more: (S3 Order Line Items.csv)

<img width="2432" height="1286" alt="image" src="https://github.com/user-attachments/assets/efb53fb4-cb10-408a-9eeb-d4f4417ece52" />


The point to be noted is that now we have created the data lake objects and the data explorer can fetch the data but it limits up-to 100 rows. you can use query editor to save your queries and extract out specific record or information needed using SQL.

<hr>

### Ingestion API

Ingestion API provides the RESTful interface supporting both bulk and streaming interaction pattern. Patterns are nothing but a Streaming or a Bulk way of ingesting data. Streaming supports JSON and Bulk supports CSV. It's JOB based insertion. 

<img width="1096" height="516" alt="image" src="https://github.com/user-attachments/assets/fca542c1-bf86-4282-9f50-2ec9eaca1863" />

First step is to setup a Connector, for every system you wanted to connect you need a connector. So create and configure a connector in data cloud setup for each external System, This involves Uploading a YAML schema that defines the different event types (Objects) and their fields.

Then you'll go and create a Data Stream. 

Then you'll create a connected application. You need to setup a Oauth to extract the access token. Here you'll need to define the scopes like: CDP Ingest API, refresh token. (Salesforce suggest JWT Token).

In this activity we'll goin to create a connector and using API's we'll goin to ingest the data in Data 360.

<img width="2976" height="1492" alt="image" src="https://github.com/user-attachments/assets/5bf4eb2a-f976-4eed-83c0-e4d85d6993ca" />

Upload the schema:

````
openapi: 3.0.3
components:
  schemas:
    car_readings:
      type: object
      properties:
        booking_id:
          type: string
        datetime:
          type: string
          format: date-time
        state_of_charge:
          type: number
        odometer_update:
          type: number
        reading_id:
          type: string
    performance_summary:
      type: object
      properties:
        booking_id:
          type: string
        datetime:
          type: string
          format: date-time
        daily_vur:
          type: number
````

<img width="2970" height="2186" alt="image" src="https://github.com/user-attachments/assets/94b61589-6168-49cd-881c-f374d3f30f3c" />

After setting up the connector we need to create a Data Stream. Select Ingestion API here!

<img width="2824" height="1494" alt="image" src="https://github.com/user-attachments/assets/898d1a1e-3a56-459a-aa7f-cb6ad96f0d41" />

We have created a Data Stream out of ingestion API / schema:

<img width="2442" height="1318" alt="image" src="https://github.com/user-attachments/assets/5d1ce689-9e1d-4531-8775-885c50a1a096" />

Create a external Client APP for auth Purpose and define the scopes: You can get the data cloud instance URL from data cloud setup:

<img width="2896" height="1272" alt="image" src="https://github.com/user-attachments/assets/57529162-0393-4856-9bce-ecd98e0cbba1" />

The process is quite easy!! 

First get the access token from salesforce. 

````shell

curl --location '/services/oauth2/token' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer' \
--data-urlencode 'assertion=<assertion>'

````

Once access token is received from salesforce use that token to retrieve the data cloud token.

````shell

curl --location '/services/a360/token' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'grant_type=urn:salesforce:grant-type:external:cdp' \
--data-urlencode 'subject_token_type=urn:ietf:params:oauth:token-type:access_token' \
--data-urlencode 'subject_token= <Salesforce Access Token>'

````

Now create a JOB.

````shell

curl --location 'https://g-ygcnbxg83dcyrrgyztczt0my.c360a.salesforce.com/api/v1/ingest/jobs' \
--header 'Authorization: Bearer <Data Cloud Token>' \
--header 'Content-Type: application/json' \
--data '{
  "object": "CEV-performance_summary",
  "sourceName": "Car_Events",
  "operation": "upsert",
  "contentType": "CSV",
  "lineEnding": "LF"
}'

````

Parameter	Meaning

object	Target Data Lake Object (DLO), here LeadHistoryLog.
sourceName	Name identifying the source/load, here LeadHistoryDataLoad.
operation	upsert means insert new records or update existing records.
contentType	Incoming data format, CSV.
lineEnding	Line-ending format used in the CSV file, LF.


Now upload the data in csv format using upload job and provide the created JOB ID here. 


````shell
curl --location --request PUT 'https://g-ygcnbxg83dcyrrgyztczt0my.c360a.salesforce.com/api/v1/ingest/jobs/<JOBID>/batches' \
--header 'Authorization: Bearer <TOKEN(DATA CLOUD)>' \
--header 'Content-Type: text/csv' \
--data 'File.csv'
````

Once uploaded then close the job with status: UploadComplete

````shell
curl --location --request PATCH 'https://g-ygcnbxg83dcyrrgyztczt0my.c360a.salesforce.com/api/v1/ingest/jobs/<JOBID>' \
--header 'Authorization: Bearer <DATA CLOUD TOKEN>' \
--header 'Content-Type: application/json' \
--data '{
  "state" : "UploadComplete"
}'

````

You can also delete a JOB or get the status Using get and delete JOBS.

DELETE:

````shell
curl --location --request DELETE 'https://g-ygcnbxg83dcyrrgyztczt0my.c360a.salesforce.com/api/v1/ingest/jobs/<JOBID>' \
--header 'Authorization: Bearer <DATA CLOUD TOKEN>'
````

GET Status:

````shell
curl --location 'https://g-ygcnbxg83dcyrrgyztczt0my.c360a.salesforce.com/api/v1/ingest/jobs/<JOBID>' \
--header 'Authorization: Bearer <DATA CLOUD TOKEN>'

````

Through Streaming API as well we can send the data in format of JSON.

<hr>

### Data Transform

<img width="1178" height="435" alt="image" src="https://github.com/user-attachments/assets/9803424d-7fe2-4dcb-ba18-6597cfb096fe" />

So the transformation can be done from source DLO to target DLO. like what we need to achieve as end results is Target DLO.

<img width="1147" height="537" alt="image" src="https://github.com/user-attachments/assets/50271246-6ae8-4bb8-9fa3-41235918942a" />

in streaming data transform the source and target should be different. It's cautiously running process. 

For batch data transform use when to crate repeatable series of operations to transform your data and load it into the target for further usage. 

<img width="1157" height="523" alt="image" src="https://github.com/user-attachments/assets/04b183d9-8f19-49ce-add3-ae0aae3eda13" />

<img width="1125" height="422" alt="image" src="https://github.com/user-attachments/assets/09d17d53-3b8b-4883-87b3-1a752bcd779b" />

Streaming process kind of like record comes in then we apply transforms and then we get the transformed record and the process restricted till DLO. and if we talk about Batch Transform data stored in DLO at front and we can map it to DMO so we can apply the transformations on both DLO and DMOs in this case.

<img width="1196" height="404" alt="image" src="https://github.com/user-attachments/assets/61afe8c3-3af0-41ff-b1e6-49efb9423762" />

<img width="1226" height="523" alt="image" src="https://github.com/user-attachments/assets/359ec41b-a3d0-4d6c-be08-63e3750c210b" />
