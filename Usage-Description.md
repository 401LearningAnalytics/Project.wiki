##Short Description
This project is implemented by using MYSQL, PHP and Javascript.

The DNS server address is 162.246.157.230. The system of the server is Ubuntu 14.04. 

The system has to be Ubuntu or xUbuntu 14.04. The version of Ubuntu 16.04 does not support PHP5 any more and the default PHP is version 7. PHP7 does not provide any extensions to MYSQL and also not working if change PHP version to 5 on Ubuntu 16.04.
  
  
  
##Installation Steps

###1. Install Apache
Typing following into command terminal:  
<code>sudo apt-get update</code>  
<code>sudo apt-get install apache2</code>  
Test if Apache working or not, go to http://127.0.0.1


###2. Install MySQL  
<code>sudo apt-get install mysql-server php5-mysql</code>  
During the installation, your server will ask you to select and confirm a password for the MySQL "root" user. This is an administrative account in MySQL that has increased privileges. Think of it as being similar to the root account for the server itself (the one you are configuring now is a MySQL-specific account however).


###3. Install PHP  
<code>sudo apt-get install php5 libapache2-mod-php5 php5-mcrypt</code>  
Test if PHP is working or not, typing following in terminal:  
<code>sudo gedit /var/www/html/info.php</code>  
Copy and Paste  
<?php  
phpinfo();  
?>  
into info.php.  
Then go to http://127.0.0.1/info.php

  
  

##Usage

###Adding Data:  
To create database and all the tables, open webpage /server_side/create_database.php(opening more than once will cause error of that tables already exist, already created on the server)

need to set Max Upload Size and Max Post Size in php.init to allow large file uploading

If the instructor wants to add more data into the database, go to http://162.246.157.230/Project/server_side/index.php
and select zip file provided by Coursea which contains all csv files to upload to database.

After uploading, using a text editor to open concsv.php  
[ex. <code>sudo gedit /var/www/html/Project/ui/main/usage/concsv.php</code>]  
Change the name of the filename in line 19 and course_id in line 30. The course information could be found in courses.csv.  
If the new data of the course is  
                 Introduction to Software Product Management, change to intro.csv and DYv7azSfEeWgIQ7IEhB31Q  
                 Agile Planning for Software Products, change to agile_plan.csv and NpTR4zVwEeWfzhKP8GtZlQ  
                 Client Needs and Software Requirements, change to client_needs.csv and EdKScTVwEeWW9BKhJ4xW0Q  
                 Reviews and Metrics for Software Improvements, change to review.csv and ywoUFzVxEeWWBQrVFXqd1w  
                 Software Product Management Capstone, change to soft_mana.csv and 99SZyjVxEeW6RApRXdjJPw  
                 Software Processes and Agile Practices, change to soft_process.csv and 6lQZLjVvEeWfzhKP8GtZlQ  

Then running concsv.php by this link  
http://162.246.157.230/Project/ui/main/usage/concsv.php  
and you will get a csv file. The location of the file is the browser default download location.
  
Put these csv files into csv_file folder.  
[ex. <code>sudo mv intro.csv agile_plan.csv /var/www/html/Project/ui/main/usage/csv_file</code>]
  
Then new data will be shown on those charts.
  
###UI:  
On clicking the dots on the chart in the main course pages, it redirects to the corresponding the individual student page, in which there're charts of all the courses the charts show each component and the grades in them that the students get for each of the courses
  
for components that students didn't finish or courses the students didn't take, the chart will not show; only the columns of courses taken
  
for the course that students take but didn't complete the quiz, the module names will not be shown on the chart   