# Introduction

## Data Process

1.  Provisioning
2.  Data Ingestion
3.  Data Mapping (Harmonization)
4.  Identity Resolution (Unification)
5.  Insights and Analytics
6.  Segmentation
7.  Activation

The first four steps are related to **data preparation**, while the last
three are related to **data consumption**.

------------------------------------------------------------------------

## Data 360 Across Multiple Orgs

Suppose we have multiple orgs, each serving a different purpose---for
example, Sales, Service, and Revenue. We may need a 360-degree view of
the customer across these orgs. They may also share common data. For
example, an Account is important to both Sales Cloud and Service Cloud.

Data 360 can connect to multiple orgs and harmonize their data. It can
unify profiles with related data, build insights based on unified
profiles, segment harmonized data, and activate that data to drive
relevant experiences.

------------------------------------------------------------------------

## How Data 360 Works

### 1. Identify the Data Sources

The first step is to identify the data sources. These can include
multiple Salesforce orgs, such as Sales Cloud and Service Cloud,
external systems such as AWS and Azure, or unstructured data sources.

Once the data sources have been identified, we can connect them to Data
360.

### 2. Data Ingestion

Next, we use Data Ingestion APIs to bring data into Data 360. Data can
be ingested in batches or through streaming.

1.  **Batch Data Ingestion:** Data is ingested in batches; it is not
    real-time.
2.  **Streaming Data Ingestion:** Data is ingested based on events and
    can be fed into Data 360 with the help of APIs.

### 3. Data Harmonization

Once the data has been ingested, we need to perform **harmonization**.

Harmonization is the process of converting data stored in external
systems and mapping it to the Data 360 data model, which is based on the
Customer 360 data model.

This is an important step because Data 360 algorithms work effectively
with the Customer 360 data model. We map the external system's data to
the Data 360 schema so that Data 360 can process and work with it.

### 4. Data Unification

Once harmonization is complete, the next step is **data unification**.

During this step, the ingested data goes through the unification
process, which helps identify records that belong to the same customer.
This allows us to build a 360-degree view of each customer.

For example, an Account may be related to multiple Contacts,
Opportunities, or Cases. Data unification helps bring together the
records that belong to the same customer.

This is part of the **Identity Resolution** process. We bring together
records from multiple sources and apply matching rules and
reconciliation rules to identify records that belong to the same
individual or customer. The result is a unified view of the customer.

As part of Data 360, we create a unified profile for a customer.

### 5. Insights and Analytics

After unification, we can analyze the data, make predictions, and turn
raw data into insights. This can include:

-   AI predictions
-   Analytics and insights
-   Business intelligence

------------------------------------------------------------------------

## Example: Unified Customer Profile

Let's take an example. You have a customer, X, whose data exists across
multiple platforms, such as:

-   CRM
-   E-commerce platforms, where the customer may be a guest user or a
    registered user
-   Marketing systems

The customer's data may not be consistent across these systems. It may
be different on each platform.

Data 360 does not rely only on exact matches. It uses matching rules and
a reconciliation process to identify records that belong to the same
customer.

The fragmented data is then used to create a single unified customer
profile. This unified profile provides a 360-degree view of the
customer, which is the real power of Data 360.

## Data 360 vs. Master Data Management (MDM)

If Data 360 were an MDM (Master Data Management) platform, its focus
would be on creating a single source of truth by merging data from
different sources.

However, this is not how Data 360 works. MDM systems often create a
**golden record** by merging data from multiple sources. Data 360 does
not generate a golden record in this way. Instead, it creates a
**unified profile** and maintains the links to the source records.

For example, Data 360 generates a UUID (Unified Individual ID), which
acts as a common key connecting records from multiple systems:

-   Marketing: Contact ID
-   Service: Contact ID
-   Commerce: Profile ID
-   External systems: External ID

These source records are connected through the UUID.

A unified record is created through the Identity Resolution process by
defining matching rules. Matching rules specify how records from
different sources can be considered to belong to one customer.

------------------------------------------------------------------------

## What Data 360 Does Not Do

1.  Data cleaning
2.  Master data management
3.  Golden record creation
4.  Data governance
5.  Backup and disaster recovery
6.  Business intelligence platform functionality

------------------------------------------------------------------------

## Key Terms

### 1. Data Warehouse

A data warehouse stores structured data for a predetermined purpose. It
is generally used by business analysts and business professionals
because the data is structured and organized.

### 2. Data Lake

A data lake stores both structured and unstructured data. Unstructured
data can include blobs, videos, and other data that does not require a
predefined schema for storage.

Data in a data lake is generally stored in its raw or native format.
Data lakes are commonly used by data professionals.

### 3. Data Lakehouse

A data lakehouse combines features of both a data lake and a data
warehouse.
