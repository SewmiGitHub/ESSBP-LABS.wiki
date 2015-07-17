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