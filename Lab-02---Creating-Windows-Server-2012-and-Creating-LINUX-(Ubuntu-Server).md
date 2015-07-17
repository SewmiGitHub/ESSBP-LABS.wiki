## This lab is broken down into 3 parts:
### 1) Creation of Server 2012 Image in Amazon AWS
### 2) Creation of LINUX Server in Amazon AWS
### 3) Part 01:Creating the AMI from an Instance 
### Part 02:Creating an AMI from a Snapshot

# Creation of Server 2012:


(1) Go to 'Services' - 'EC2' 
![](https://github.com/SewmiGitHub/Images/blob/master/1.JPG?raw=true)

(2) Select 'Launch Instance'
![](https://github.com/SewmiGitHub/Images/blob/master/2.JPG?raw=true)

(3) 'Select' - 'Microsoft Windows Server 2012 Base' (Free tier eligible)
![](https://github.com/SewmiGitHub/Images/blob/master/3.JPG?raw=true)

(4) Select the 'General purpose' - 't2 micro' and click 'Next Configure Instance Details' 5
![](https://github.com/SewmiGitHub/Images/blob/master/4.JPG?raw=true)

(5) In Configure Instance Details define the number of instances that you want i.e 1; and click 'Next:Add Storage'
![](https://github.com/SewmiGitHub/Images/blob/master/6.JPG?raw=true)

(6) Provide the Size of Memory (GB) - 30 and click 'Next:Tag Instance' 
![](https://github.com/SewmiGitHub/Images/blob/master/7.JPG?raw=true)

(7) Provide a Name for the Instance: Server 2012
![](https://github.com/SewmiGitHub/Images/blob/master/8.JPG?raw=true)

(8) Provide a Security Group - 'Create a new security group' (leave defaults) and click 'Review and Launch'
![](https://github.com/SewmiGitHub/Images/blob/master/9.JPG?raw=true)

(9) Verify Details and click 'Launch'
![](https://github.com/SewmiGitHub/Images/blob/master/10.JPG?raw=true)

 (10) Next you will be prompted to create a key (if you have not done already) 
Note: Do not lose this key for this shall be used to authenticate you each time you create a new instance.

Provide key pair name: 'sewmi-aws' - Click 'Download Key Pair' and select 'Launch Instances'
![](https://github.com/SewmiGitHub/Images/blob/master/11.JPG?raw=true)

 (11) YOU SHALL BE ABLE TO VIEW THE CREATED INSTANCE UNDER "INSTANCES"
![](https://github.com/SewmiGitHub/Images/blob/master/12.JPG?raw=true)

 (12) Right-Click the instance that you've created, Select 'Get Windows Password'
![](https://github.com/SewmiGitHub/Images/blob/master/13.jpg?raw=true)

 (13) Chose the correct file 
![](https://github.com/SewmiGitHub/Images/blob/master/15.JPG?raw=true)

 (14) Select 'Decrypt Password'
![](https://github.com/SewmiGitHub/Images/blob/master/16.JPG?raw=true)

 (15) Save your Password
![](https://github.com/SewmiGitHub/Images/blob/master/17.JPG?raw=true)

 (16) Right Click on the Server Instance - 'Connect'
![](https://github.com/SewmiGitHub/Images/blob/master/18.jpg?raw=true)

 (17) Save your Remote Desktop Details and click 'Close'
![](https://github.com/SewmiGitHub/Images/blob/master/19.JPG?raw=true)

 (18) Open 'Remote Desktop Connection' - Enter the 'IP Address' (of your Server 2012 Instance) - and click 'Connect'
![](https://github.com/SewmiGitHub/Images/blob/master/22.JPG?raw=true)

 (19) Provide the appropriate Credentials and click 'OK'

![](https://github.com/SewmiGitHub/Images/blob/master/23.JPG?raw=true)

 (20) Select 'Yes' to connect to your Server Instance Remotely.

![](https://github.com/SewmiGitHub/Images/blob/master/24.JPG?raw=true)

 (21) Connecting..

![](https://github.com/SewmiGitHub/Images/blob/master/25.JPG?raw=true)

 (22) You are connected to your Server 2012 Instance.

![](https://github.com/SewmiGitHub/Images/blob/master/26.jpg?raw=true)


# Creation of LINUX Server in Amazon AWS

(1) Select 'Ubuntu Server 14.0.4 LTS (PV) (or any other desired LINUX platform with - 'Free tier eligible' 28
![](https://github.com/SewmiGitHub/Images/blob/master/28.JPG?raw=true)

(2) Select 'Micro instances - t1.micro' - 'Next: Configure Instance Details'
![](https://github.com/SewmiGitHub/Images/blob/master/29.JPG?raw=true)

(3) Select the number of instances i.e 1 and click 'Next:Add Storage'
![](https://github.com/SewmiGitHub/Images/blob/master/30.JPG?raw=true)

(4) Provide a necessary value for memory (in here i have given 8GB, but you could go up to 30GB) and click 'Next:Tag Instance'
![](https://github.com/SewmiGitHub/Images/blob/master/31.JPG?raw=true)

(5) Provide a name for your instance - Ubuntu Server and click 'Next:Configure Security Group'
![](https://github.com/SewmiGitHub/Images/blob/master/32.JPG?raw=true)

(6) 'Assign a security group' - 'Create a new security group' (leave defaults) - 'Review and Launch' 
![](https://github.com/SewmiGitHub/Images/blob/master/33.JPG?raw=true)

(7) Verify details and click 'Launch'
![](https://github.com/SewmiGitHub/Images/blob/master/34.JPG?raw=true)

(8) Select you key pair - 'Launch Instances'
![](https://github.com/SewmiGitHub/Images/blob/master/35.JPG?raw=true)

(9) Launch Status
![](https://github.com/SewmiGitHub/Images/blob/master/36.JPG?raw=true)

 (10) Created Instance
![](https://github.com/SewmiGitHub/Images/blob/master/37.JPG?raw=true)

 (11) Right Click on your server instance - 'Connect'
![](https://github.com/SewmiGitHub/Images/blob/master/38.jpg?raw=true)

 (12) How you can connect to your server instance 
![](https://github.com/SewmiGitHub/Images/blob/master/39.JPG?raw=true)

 (13) Select an appropriate SSH Client (I have used SecureCRT) and provide the Hostname (52.25.176.41) and Username (ubuntu) 
![](https://github.com/SewmiGitHub/Images/blob/master/44.JPG?raw=true)

 (14) ifconfig result 
![](https://github.com/SewmiGitHub/Images/blob/master/45.JPG?raw=true)


# ADDITIONAL

(1) Install Apache server so that when you get the AMI you can verify your results 46
![](https://github.com/SewmiGitHub/Images/blob/master/46.JPG?raw=true)

(2) Installing Apache web server 
![](https://github.com/SewmiGitHub/Images/blob/master/47.JPG?raw=true)

(3) Look for accessibility (URL) 
![](https://github.com/SewmiGitHub/Images/blob/master/50.JPG?raw=true)

(4) Results
![](https://github.com/SewmiGitHub/Images/blob/master/51.JPG?raw=true)

#Part 01:Creating the AMI from an Instance 

(1) Under 'INSTANCES' - 'Instances' - 'Actions' - 'Image' - 'Create Image' 55
![](https://github.com/SewmiGitHub/Images/blob/master/55.jpg?raw=true)

(2) Provide a name for the instance - 'Image One of Ubuntu'
![](https://github.com/SewmiGitHub/Images/blob/master/56.JPG?raw=true)

(3) AMI that was created 
![](https://github.com/SewmiGitHub/Images/blob/master/59.JPG?raw=true)

#Part 02:Creating an AMI from a Snapshot

(1) Go to 'ELASTIC BLOCK STORAGE' - 'Snapshots' - 'Create Image' 
![](https://github.com/SewmiGitHub/Images/blob/master/61.jpg?raw=true)

(2) Provide a name for the image - 'New' 
![](https://github.com/SewmiGitHub/Images/blob/master/64.JPG?raw=true)

(3) The AMI that was created 
![](https://github.com/SewmiGitHub/Images/blob/master/66.JPG?raw=true)

# Verification

(1) Go to your previous instance. Terminate it. Right Click 'Instance State' - 'Terminate' 
![](https://github.com/SewmiGitHub/Images/blob/master/67.png?raw=true)

(2) Go to 'IMAGES' - AMIs'. Select image - 'New' Right Click - 'Launch' 
![](https://github.com/SewmiGitHub/Images/blob/master/68.png?raw=true)

(3) Proceed to create your image once again. You can verify if this is the same instance you had before (and not a new one) by looking if Apache Web Server has been installed to it.

![](https://github.com/SewmiGitHub/Images/blob/master/69.png?raw=true)

