# Deliverables

## Submit screenshot of your S3 bucket with a file stored in it.

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a8c4653a-eb75-46fa-b561-773eb1aad1a0)

## Submit screenshot of your KMS key listed in the console

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/8790dbd3-58b3-495e-8c41-67ed19d716c0)

## Screenshot showing properties of a file in your S3 bucket that is encrypted with S3 Master Key

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/4f28b641-e377-4a86-aa6c-113d2e0d3595)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b247bfad-fe91-40ff-9dc0-d5ee557e5e1c)

## Screenshot showing properties of a file in your S3 bucket that is encrypted with your AWS KMS key

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/bb7689fe-47e3-4910-bc5a-b39d41983a51)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/65edf7b5-34e3-4044-a2a1-6e103096e38a)


# Steps

## Create bucket using S3 Server Side Encryption

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a487eed7-b833-4058-9daa-6b3907c9080b)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/8d569e0a-c4ef-4517-89bd-5959f870b451)

### Upload a small file as a test

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/9ae0760f-c71d-4cb5-97ec-e3ce1077aa25)

## Create a Customer Managed Key in KMS

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/abc19d6b-67dd-47e4-8a41-0e3f0157a1e7)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/d9095b55-52f6-4d19-b641-2964e4c0efc0)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/e72dd32f-cc10-4977-93ac-825b27292f8a)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/0182ef75-3565-4732-853f-c3df41e5bd75)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/878db0b0-c63a-4298-a1f6-525bb9def8fc)

## Use native S3 SSE  (S3 Master Key) to protect a file in S3 Bucket

### Click Upload to add a file to your S3 Bucket

* Expand Properties
* Select "Specify and encryption key"
* Override bucket settings
* Select SSE-S3 (this uses AWS's managed key)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a6287f52-97c3-453f-a768-5f9aaffe8029)

## Use native AWS KMS SSE  (KMS Master Key) to protect a file in S3 Bucket

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/96369ee2-2a2d-4880-bc67-bc0f55cbd5e1)
