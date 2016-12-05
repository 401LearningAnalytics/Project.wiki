##Short Description
This project is implemented by using MYSQL, PHP5 and Javascript.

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
ex.  
    <code>sudo gedit /var/www/html/Project/ui/main/usage/concsv.php</code>  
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
ex.  
<code>sudo mv intro.csv agile_plan.csv /var/www/html/Project/ui/main/usage/csv_file</code>  
  
Then new data will be shown on those charts.
  
###UI:  
The user is greeted with the startpage to choose the "Instructor" view or the "Admin" functions. 

The "Admin" page allows the user to upload the zip file provided by Coursea to be able to visualize the data inside. 

The instructor page gives a view of all the uploaded courses and a few summary statistics about each. 

By clicking on the course title, the user gets a view of that courses data visualized through 3 graphs and the summary statistics as before. These three charts include: 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; A scatter plot of performance over time finished for each student that has taken or is taking the course. This is an interactive chart that can be zoomed and moved around to better distinguish individual students.
By clicking the dots on the chart, it redirects to the corresponding the individual student page, in which their assessment grades are graphed for each course they have taken. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; The second graph on the course page is a stacked bar graph for each assessments performance over the whole class. This graph shows the percentage of students distributed into 4 categories according to their grades. By clicking on the legend corresponding to a group, that group disappears from the chart enhancing the comparison of the others. By hovering on the bar for a specific group in an assessment, a view of the average and the standard deviation across that group pops up over. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; The last graph in the student page is visualizing the averages across all the assessments in that course through a line chart. This helps the instructor get a better comparison of the averages across the assessments in a course. By hovering on the dot for a specific assessment, a view of the average and the standard deviation across that assessment pops up over