## This lab consists of two parts:
## 1) Create a Bucket
## 2) Create a Microsoft SQL Server Database within an RDS Instance

# Create a Bucket
The purpose of creating a bucket is to store data in Amazon S3. It can be used to store and retrieve any amount of data, anytime, from anywhere on the web. You can read, write and delete ranging in size from 1 byte to 5TB each. The number of objects you can store is unlimited. Each object is stored in a bucket with a unique key that you assign.

1. Sign into the AWS Management Console and open the Amazon S3 console at https://console.aws.amazon.com/s3.

![](https://github.com/SewmiGitHub/Images/blob/master/ESBP%20Lab%203/1.JPG)

2. Provide a UNIQUE bucket name (unique across all existing bucket names in Amazon S3 - avoid special characters and UPPER CASE (for example - for Oregon Region - You cannot have special character (eg: @) or UPPER CASE characters in the Bucket name).

3. Provide the Region where you need to create your bucket.

4. Select Create.

![](https://github.com/SewmiGitHub/Images/blob/master/ESBP%20Lab%203/2.JPG)

![](https://github.com/SewmiGitHub/Images/blob/master/ESBP%20Lab%203/3.JPG)

![](https://github.com/SewmiGitHub/Images/blob/master/ESBP%20Lab%203/4.JPG)

## Add an object to a Bucket
I shall be adding a text file to the bucket.

1. Select the bucket to which you wish to upload the File. Eg: it12101566bucket in my example.

2. Select 'Upload'

![](https://github.com/SewmiGitHub/Images/blob/master/ESBP%20Lab%203/5.JPG)

3. Select the file you need you upload - Click 'Add Files', then Click 'Start Upload'.

![](https://github.com/SewmiGitHub/Images/blob/master/ESBP%20Lab%203/6.JPG)

![](https://github.com/SewmiGitHub/Images/blob/master/ESBP%20Lab%203/7.JPG)

## View/Download an Object

1. To view or download an object - Right Click - Open/Download.

![](https://github.com/SewmiGitHub/Images/blob/master/ESBP%20Lab%203/8.JPG)

## Move an Object

You can move the object to a different bucket or folder. I will be moving an object to another folder.

1. Right Click on Object you need to move - 'Cut', Open the folder you need to move it to - 'Paste'.

![](https://github.com/SewmiGitHub/Images/blob/master/ESBP%20Lab%203/9.JPG)

![](https://github.com/SewmiGitHub/Images/blob/master/ESBP%20Lab%203/10.JPG)

![](https://github.com/SewmiGitHub/Images/blob/master/ESBP%20Lab%203/11.JPG)

## Delete an Object/Bucket

I shall be deleting a bucket.

1. Right Click on the bucket you wish to remove - 'Delete'.

![](https://github.com/SewmiGitHub/Images/blob/master/ESBP%20Lab%203/12.JPG)

2. Provide the name of the bucket you wish to delete - 'Delete'. 

![](https://github.com/SewmiGitHub/Images/blob/master/ESBP%20Lab%203/13.JPG)

![](https://github.com/SewmiGitHub/Images/blob/master/ESBP%20Lab%203/14.JPG)

# Create a Microsoft SQL Server Database within an RDS Instance

## Create an SQL Server database within the RDS instance

1.In order to create an Instance, Go to 'Amazon Web Services' - 'Database' - 'RDS'

2.Under 'Instance' - Select 'Launch DB Instance'.

![](https://github.com/SewmiGitHub/Images/blob/master/ESBP%20Lab%203/Instance/1.JPG)

3. Select the 'MySQL' Engine.

![](https://github.com/SewmiGitHub/Images/blob/master/ESBP%20Lab%203/Instance/2.JPG)

4. Select 'No, this instance is intended for use outside production or under the RDS Free Usage Tier' - 'Next Step'.

![](https://github.com/SewmiGitHub/Images/blob/master/ESBP%20Lab%203/Instance/3.JPG)

5.Specify the DB Details. 

![](https://github.com/SewmiGitHub/Images/blob/master/ESBP%20Lab%203/Instance/4.JPG)

6.Specify the DB Details - Settings.

![](https://github.com/SewmiGitHub/Images/blob/master/ESBP%20Lab%203/Instance/5.JPG)

7. Configure Advanced Settings. 
Provide a 'Database Name' 

![](https://github.com/SewmiGitHub/Images/blob/master/ESBP%20Lab%203/Instance/7.JPG)

![](https://github.com/SewmiGitHub/Images/blob/master/ESBP%20Lab%203/Instance/8.JPG)

Select 'Launch DB Instance'

![](https://github.com/SewmiGitHub/Images/blob/master/ESBP%20Lab%203/Instance/9.JPG)

8. Summary - To view the created DB Instance, select 'View Your DB Instance'.

![](https://github.com/SewmiGitHub/Images/blob/master/ESBP%20Lab%203/Instance/10.JPG)

9. You can view the RDS database instance that you created.

![](https://github.com/SewmiGitHub/Images/blob/master/ESBP%20Lab%203/Instance/11.JPG)

 10.  Select the instance to view more detials.

![](https://github.com/SewmiGitHub/Images/blob/master/ESBP%20Lab%203/Instance/12.JPG)
