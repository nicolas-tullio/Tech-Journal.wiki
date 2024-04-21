# Deliverables

## Task 1 Screenshot of the Volume you created

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ee2e4741-0b2e-4e93-90f7-5173538659e7)

## Task 2: Screenshot showing attached volume

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/e7705189-182e-4199-b836-7052042c2227)

## Task 4: Screenshot of cat command showing that you were able to create a file on the volume

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/42d5da29-0eff-467b-ab55-8271b8b99128)

## Task 5: Screenshot showing completed snapshot

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b970b4b4-48a4-4589-8b4f-554447385220)

## Task 6: Screenshot showing file from restored volume

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/04cebacb-9120-4985-bd6d-d6f96e1e1e0d)


# Steps

## Create a New EBS Volume

### In the left navigation pane, choose Volumes
### Create the following volume:

* Volume Type: General Purpose SSD (gp2)
* Size (GiB): 1. NOTE: You may be restricted from creating large volumes.
* Availability Zone: Select the same availability zone as your EC2 instance.

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/442643d5-4c19-48d3-a498-3c60bc430ab8)

### Choose Add tag
* In the Tag Editor, enter:
* Key: Name
* Value: My Volume

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/7969b568-d1f4-47e0-b186-bb4d11f51a23)

### New Volume created

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/873690f1-1e7c-4248-9d1e-0095e3e8b106)


## Attach the Volume to an Instance

### Select My Volume then In the Actions menu, choose Attach volume
### Choose the instance and device name

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a7bebf1c-b4bb-442e-99c9-4c8deb58f801)

### Volume is now In use

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/1237a20d-149d-4d71-bf10-d67d10786773)


## Connect to Lab instance

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/d45934bd-45eb-4715-bc5e-8e5cf60e3e3a)


## Create and Configure Your File System

### Create an ext3 file system on the new volume:

`sudo mkfs -t ext3 /dev/sdf`

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/e9a72db7-b4ec-4e47-8809-5aa6fb95aa56)

### Create a directory for mounting the new storage volume:

`sudo mkdir /mnt/data-store`

### Mount the new volume:

`sudo mount /dev/sdf /mnt/data-store`

* To configure the Linux instance to mount this volume whenever the instance is started, you will need to add a line to /etc/fstab. Run the command below to accomplish that:

`echo "/dev/sdf   /mnt/data-store ext3 defaults,noatime 1 2" | sudo tee -a /etc/fstab`

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b9c566f6-6524-457b-b1f2-07ee76e03745)

### View the available storage again:

`df -h`

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/49e7c155-b7ad-49ee-92a4-2a4c4b44aabf)


### On your mounted volume, create a file and add some text to it.

`sudo sh -c "echo some text has been written > /mnt/data-store/file.txt"`
 

### Verify that the text has been written to your volume.

`cat /mnt/data-store/file.txt`

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/42d5da29-0eff-467b-ab55-8271b8b99128)


## Create an Amazon EBS Snapshot

### Select My Volume and In the Actions menu, select  Create snapshot

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/bb15aef3-8aa9-45de-bdd2-160d63b600be)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/5680c8ae-e9a1-4f99-a16f-a46ae68a9bf2)

### Delete the file that you created on your volume and verify

`sudo rm /mnt/data-store/file.txt`
`ls /mnt/data-store/`

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/68232841-f3aa-4d62-a2ce-dd61767bb8e4)


## Restore the Amazon EBS Snapshot

### My Snapshot > select Create volume from snapshot > Restored Volume

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/65bf4e21-a399-464d-a60b-c582d8a22d68)

### Volumes > Restored Volume > Actions menu, select Attach volume

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/386ca405-79d6-4bdd-8848-bd39e2e38e35)


## Mount the Restored Volume

### Create a directory for mounting the new storage volume:

`sudo mkdir /mnt/data-store2`

### Mount the new volume:

`sudo mount /dev/sdg /mnt/data-store2`

### Verify that volume you mounted has the file that you created earlier.

`ls /mnt/data-store2/`

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/02c16014-e8f7-45ca-bf31-ece98fd09f8c)
