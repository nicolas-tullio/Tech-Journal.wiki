# Deliverables
## Deliverable 1.  Hunt down the VHD file associated with your Ubuntu Base Image and give that file read only permissions.   Provide a screenshot similar to the one below.
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/c80f34a0-d733-4f51-8f70-1a541a3d90d1)

## Deliverable 2. Provide a screenshot similar to the one below that shows sonofubuntu running as well as the very tiny difference disk attributes similar to the screenshot below.
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/6842b8af-29d7-4b4b-a436-f157c137aab7)

## Deliverable 3.  stop sonofubuntu
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/7bd16f75-c92f-49a5-87c6-b066aa49f880)

## Deliverable 4.  take a checkpoint of sonofubuntu
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ff489cb1-7328-4b17-9df9-b92b9b0dbd8c)

## Deliverable 5.  start sonofubuntu
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/5430fe85-c307-42fc-85c8-da5c1f222ef3)

## Deliverable 6.  switch sonofubuntu to another network
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ee906b1a-b148-4ff5-a177-6ab66f8824f4)

# Steps
## Parent Disk
### Download the Ubuntu (Server Live) VM from http://192.168.7.241/isos/.
### Create an ubuntu22.04-base virtual machine and prepare it for cloning
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/1e84da52-73e4-48d9-bf98-ffdf3540377e)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/f87e3c3b-fe39-492a-99f9-f427d86fd7b7)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/3ab59935-823c-4daa-ab50-6c1ef00df379)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/8c120c60-321d-4694-aeae-e0cc1a8a543b)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/c3a85477-e77c-417e-b5f2-59784063466d)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/3a7adb29-661c-4d05-8f8f-3e4c20e10b0d)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/04646e78-2db0-410b-b4f8-5078dd23f85a)

### Install Ubuntu with defaults and login
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/dd057704-ea7c-4aa2-971f-dbf2eb467a8f)

### Download and run the following installer script
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b15bd959-4d64-4335-96c4-a4e47ec07a9e)

### Once complete, remove the script and shutdown
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/53263df5-66c6-4112-8c70-ced21b71e468)

### Take a checkpoint (snapshot)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/82658ee7-d4ca-4fb0-a445-1a7eba2487c7)

### Navigate to and modify the permissions of the virtual hard disk for ubuntu
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/531aa18e-8304-4809-bc35-92e82f0cc309)

## Child Disk
### In Hyper-V Manager, navigate to the actions tab at the top and create a new Hard disk
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/09422e0b-5f50-46aa-85bf-92060bca4fef)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/406363f9-f9e3-4bbc-89e4-d46f8f0d8fc4)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/e74896ae-abde-4369-a880-d4612f5e416c)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/75839ceb-d5ba-4a1c-85ee-fa63c8adedc8)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/f20f5315-4d1c-4896-9525-d41085eefa87)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/57b6c34a-9b06-41e6-aa23-11a0d0449bca)

### Create a new VM named sonofubuntu with the following specs
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a62a2642-99a5-41cb-9e49-7232518e872b)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/cdf391f2-0fa6-4e31-b3bf-e9c799b0ce52)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/0cf68221-0f63-4f19-99ac-9bea9af16782)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/79c513ea-d63a-4bc4-b4ef-05628829d9a2)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/c883d66a-dabb-4fa2-8f1a-376a6878b481)

## Automation
Figure out how to interactively use powershell commands to:
* stop sonofubuntu
* take a checkpoint of sonofubuntu
* start sonofubuntu
* switch sonofubuntu to another network