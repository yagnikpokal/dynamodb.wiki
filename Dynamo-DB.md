## Features
- NoSQL database
- Managed service (You dont have to worry about harddrive or any security)
- Optimised for the performance at a scale
- Can add more nodes to clusters
- High availibility and durability
- Can access it through the api or ORM's
- Can authorise using the IAM
- Can easily integrate with the other AWS services (Can export to s3, kinesis and stream)
- Usage based payent model

## Terminology in dynamoDB
Table       = Table

Item        = Raw

Index.      = Index

Attributes  = Column

## Primary key
- Partition key (Hash key): Unique identity(If you dont have a sort key) within the table
- Sort key(Range key): Optional component of the primary key, 
    - When it is used then it combines with partition key to create composite key
    - Used to sort and efficient querying within the partition
    - Can use Range query by specifying the specific range eg date stamp for the perticular partition key

Sorting: By using the sort key, you can sort the items in a table based on the values of the sort key attribute. This allows you to retrieve items in a specific order, making it helpful for certain use cases like time-based data (e.g., sorting items by timestamp) or hierarchical data (e.g., representing organizational structure).

Range Queries: You can query a DynamoDB table to retrieve a range of items within the same partition key. This is done by specifying a specific partition key and a range of sort key values. DynamoDB can efficiently retrieve these items without the need to scan the entire table.
Can perform sorting operations like
Equal to, Greater, less than, between, begin etc

## Attributes
- Are like kind of the data similar to string, json, list, bool etc

## Indexes
- Additional data structure within the table
- It will allow you to efficiently query of data based on attributes other then primary key

## Secondary index

### GSI Global secondary index
- Can add a filter on the column let us say in a table you have conty like USA, India, UK then you can query using GSI only for USA contry
- Can query a data in database across all partition
- The primary key of the index can be any two attributes from its table.

### LSI Local secondary index
- Allow you to query the data within a specific partition of the table

<img width="302" alt="image" src="https://github.com/yagnikpokal/dynamodb/assets/29862439/1f03f825-1b22-4bd9-a799-8529c348d1e0">

Disadvantage
- Region specific table At a certain level we can use globle table tool

Cache in dynamoDB
- Can use service like DAX which is dynamodb accelerator for caching data.

<img width="894" alt="image" src="https://github.com/yagnikpokal/dynamodb/assets/29862439/fbfefff9-a466-40b4-a4a4-f15c66b0829f">

    

 