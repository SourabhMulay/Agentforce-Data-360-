## Data Modeling fundamentals, Data Governance, Ethics & Discovery 

What is data Model? 

Entity, Attributes, Relationships, Cardinality. When these come together then it form a data model.

Data model is collection of entities, attributes, relationships and cardinality. The representation of object like account, contact, opp is an entities. Things that store data in form can be called as entity. Attributes are nothing but fields or column within entities. So for some data table we have multiple columns so table can be a single entity with many attributes. Relationships is nothing but a connection within two data tables. In sql we have primary key and foreign key. Cardinality is nothing but how many record of one entity can be relates with other entity. (like one to many relationship or many to many etc.) and all relationships represent cardinality. 

In a DBMS, cardinality describes either how many instances of one entity can connect to another in a relationship (mapping cardinality) or how unique the values are inside a single column (column cardinality)

High cardinality indicates a column in a table has many distinct values.Cardinality in a database defines how tables relate through one-to-one, one-to-many, and many-to-many relationships.

<hr>

Data Model:

<img width="1331" height="698" alt="image" src="https://github.com/user-attachments/assets/817c2d30-564b-4411-9e95-3cb14044ec3a" />


Standard entities are predefined such as Individual Entity, Unified Individual entity, Unified Link Individual. If your requirement is about sales and revenue then you will be using standard Sales Order, Sales Order Product etc Entities. In case service area then case, work order entities. You can create the custom entities if required as per requirement or design. Why standard are important? Salesforce already have designed predefined algorithms like identity resolution, matching rules will work by default on standard entities. As data cloud consultant you'll need to understand this first. 

Subject Area:

Salesforce introduces the subject Area concept, It's a logical grouping. 

<img width="1221" height="548" alt="image" src="https://github.com/user-attachments/assets/ae9e0619-d301-4254-a244-c2c14dc15a6a" />

The customer 360 model reduced the complexities of integrating data across cloud applications by providing standardized data guidelines. the customer 360 data model is organized into subject areas. Each area represent a major business activity such as customer information, product or enagagement data.

A subject Area consist of data model objects (DMO's).

So what we are trying to get is if we have multiple data source like lets say we are getting account information from aws if some form so that we'll goin to map with out standard entity. 

<hr>

#### Data types in Data 360

when you create a data stream, data 360 attempts to detect the data types of each field. when mapping the data lake DLO object to DMO, the data type of DLO field must match the data type of DMO field.

Exception is that DLO field with number can mapped to DMO field with text type.

<img width="1216" height="582" alt="image" src="https://github.com/user-attachments/assets/ed95ebc2-b740-425a-8612-e3211a704901" />

Harmonization will fail if you suck with field data type mapping at front. Once DLO is created then you cant change the data type of its fields. 

<img width="1194" height="575" alt="image" src="https://github.com/user-attachments/assets/86a87a32-b386-4995-9208-a91aaefb73ab" />

<hr>


### Data Normalization and Denormalization

Normalization means breaking down the data into separate tables or objects, so piece of data is stored in only one place. the primary benefit is that it improve the data integrity, reduces data redundancy. can be very efficient data model for datasets with repetition in attributes. 

Denormalization means, It introduced redundancy by persisting data as column attributes instead of related table. It improve query performance, querying like single table that contains all needed values are usually faster and more efficient heavy applications. 

but in normalization it increases the query complexity, usually involve joins in multiple table and it impact the performance. 

and in denormalization it introduce data redundancy and maintenance. same data is stored in multiple places so it increase the storage risk. 

The DMO (Data Model Objects) are highly normalized. and example of Denormalized data is DLO's, Activations, Data graphs. 

<img width="1211" height="632" alt="image" src="https://github.com/user-attachments/assets/2e74418a-58bd-40dd-aeca-c242366c7486" />

<hr>

### primary Key, Foreign Key, Cardinality.

<img width="1093" height="629" alt="image" src="https://github.com/user-attachments/assets/afd556a3-04fd-4ef9-9ba3-cebf3a633638" />

Now here salesforce order connected with sales order product by 1:n relationship and with individual by n:1 relationship. So this is defined by cardinality. (Example: here one individual can have n number of sales order). 

Primary Key uniquely identify the record in table.

Foreign key is column or set of column in relational db's table that establish a link between data in two table. it exist typically on child's table. 

<img width="1230" height="630" alt="image" src="https://github.com/user-attachments/assets/4c372943-2162-4564-809a-a5e8e2cc6a6b" />

So on child (Sales Product) we have sales order as foreign key so it identify parent which is sales order. and on child sales order we have parent reference named sold to customer as foreign key which identifies the individual.

<hr>

## Data Governance & Ethics

<img width="1186" height="563" alt="image" src="https://github.com/user-attachments/assets/ae1dbfe1-5cf0-4b1e-96ab-972c094e40eb" />

<img width="1192" height="665" alt="image" src="https://github.com/user-attachments/assets/d53646cb-fe60-44e2-828f-02e81c91ca01" />

<img width="1133" height="566" alt="image" src="https://github.com/user-attachments/assets/b2f38836-23ab-4d85-a10b-64f84ecd19bd" />

## Prepare data dictionary

<img width="1209" height="602" alt="image" src="https://github.com/user-attachments/assets/9fc2cf86-5155-413d-9801-a08ebc87ab59" />

<img width="1600" height="366" alt="image" src="https://github.com/user-attachments/assets/b849e2f3-87dd-4146-8d28-02ac9fc358af" />
