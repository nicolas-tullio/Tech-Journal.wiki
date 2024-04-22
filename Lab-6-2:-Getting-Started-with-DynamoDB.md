# Deliverables

## Screenshot of 8 entries in table

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/fb78e7ba-43c6-439c-904c-26a116f9d5e1)

## Screenshot of successful query

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/cef87a72-78c3-49b5-a641-9f52d6b198f2)

## Screenshot of successful query of AlbumTitle index)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/cca3aca6-a4c6-404e-8f84-a550e3a9894f)

## Screenshot of successful query of new table

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/fcd636f9-15b1-4457-a4a6-5c63ce72696f)

## Screenshot: Showing the specifics of why the 2 items failed import

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a5375c7a-7d94-4844-ac30-32bc800be364)


# Steps

## Create a Table

### Navigate to DynamoDB > Dashboard

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/6e3eb0b4-33b7-4085-b2e8-0bbba88d3999)

### Choose Create Table

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/87213003-36a5-4ec7-88f3-0e8844397d84)

### Enter the table details as follows:

* For the table name, enter Music.

* For the partition key, enter Artist.

* Enter SongTitle as the sort key.

* Leave Default settings selected.

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/aeb16174-2753-41a2-853f-65e01d5521e1)

### Choose create table

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/0807abe7-d2f5-4009-a58c-c1a260aad166)


## Write Data to the Table

### Select the Music table

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/3c7152b5-9742-42f2-a118-12ddfe505e39)

### Select Explore Table Items

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/70635553-5199-47fa-bc04-87e67cd3cd45)

### In the Items view, choose Create item

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/1b99ed95-94d9-4ed8-8ab6-237517e656c9)

### Choose Add new attribute, and then choose Number. Name the field Awards
### Repeat this process to create an AlbumTitle of type String

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b17d5a8b-e363-4661-a3f1-05a63ed992f0)

### Enter the following values for your item:

* For Artist, enter `No One You Know` as the value.

* For SongTitle, enter `Call Me Today`.

* For AlbumTitle, enter `Somewhat Famous`.

* For Awards, enter `1`.

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/aa7d55c5-9215-425f-971f-42745ee2cf7c)

### Choose Create item

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/7f05b01c-daff-4d37-896d-1c4d1d047d0b)

### Create 7 more items and include the AlbumTitle and Awards Attiributes

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/53442da3-ded9-4fe0-afe5-c6846a2ea6d8)


## Query Data

### Navigate to Tables > Music > Explore items
### Choose Query

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/6214f20f-9141-43c9-ba7b-036f152bb74f)

### For Partition key, enter "a band in your table", and then choose Run.

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/773d5014-75d8-4424-809c-86d98ce8577e)


## Create a Global Secondary Index

### Navigate to Tables > Music > Indexes

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b3bbfb0f-ea4a-46b0-b4cf-9649a49e3225)

### Choose Create index:

* For the Partition key, enter `AlbumTitle`

* For Index name, enter `AlbumTitle-index`

* Leave the other settings on their default values and choose Create index

### Once Active - you can query using that Index

*NOTE: Took a long time be patient 

### Perform a query using that index (AlbumTitle)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/32ae752a-82fe-48fe-b3c4-f29b2a692a0c)


## Importing Logs and other Files into DynamoDB

### Create a new S3 bucket with a name for this lab

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/aaae3304-67a2-454a-b8ac-f1d116fe8ba0)

### Upload the .json files in this zip file to your new S3 Bucket: DynamoDB_S3_Import_SampleData.zip `https://champlain.instructure.com/courses/2216686/files/297067037?wrap=1`

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/dfa20868-8b8e-44bf-be2d-bef15294a569)

### From DynamoDB - use the Import from S3 feature
* Can browse to the bucket - should be able to select the bucket to import all files
* Format is DynamoDB JSON and compression is NONE
* Name the new table
* Use PK as the Primary Key and SK as the Sort Key (both strings)
* Accept defaults

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/6d999425-54ad-4238-9d62-6266fdd8230f)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/f771b54d-ef1b-4240-a08c-903885d5977b)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/0e2ba38b-1550-481f-ab65-958a8a9cbb01)

* It make take a bit to create - and you will get some validation errors

### Once the table is active, run a query 

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/173f6163-9057-4de5-8889-902ff7ea4135)


## Troubleshooting Import

### Follow the Validation Error in DynamoDB to get to the error logs in CloudWatch

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/dbb5b9e9-ef9a-488f-a003-93d7f9c7e511)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/517f99df-0fb1-485c-8dfc-a7bfdb8d0881)


## Clean Up

Once you have all your screenshots - delete your 2 Tables from DynamoDB - and your S3 Bucket

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/60278dbf-2048-455e-bf58-919084be0488)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/4ff541f0-28d8-484b-8736-0badb84c7ad3)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/178547ea-7e35-481e-bf1c-762b3fec719a)
