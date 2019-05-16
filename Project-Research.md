## Arduino and NFC Shield

During the semester I did a midterm project that involved me making simple programs that would do things such as read, write, clear and check the unique id of an NFC tag using the NFC shield. To see that, check out my [NFC Midterm](https://github.com/robinst7/nfc_midterm) project. In that project I learn how to use some libraries that allow the Arduino to communicate with the shield. 

## Arduino and Ethernet Shield

As I worked on my final project, I found that using an ethernet shield instead of wifi module would be much less complicated and still function just as well. I purchased the [KEYESTUDIO Ethernet Shield ](https://www.amazon.com/gp/product/B01E5JY7UU/ref=ppx_yo_dt_b_asin_title_o04_s00?ie=UTF8&psc=1) from Amazon to use for this. 

My first step from here was to get my ethernet shield to work. I used the example code found in the Ethernet library on my arduino to do a simple Dhcp Address print. This gave me the IP of my ethernet shield that I would use later to connect to my database. 

## Arduino and Database

My next step was to build a database that could hold my NFC tag unique IDs. After some failed attempts, I landed on using a Php server hosted using Xampp. To download the XAMPP server client click [here](https://www.apachefriends.org/download.html). After running this program you need to start both the Apache and MySql servers. Once this is running you can go to your browser and navigate to http://localhost/phpmyadmin/index.php . From here you are able to create a database that can hold your values. I named mine final, and the table I put in it is called cards. This table only has one column for simplicity and it's called uid. Here is where I will store the uids of my NFC tags. 

Next you need to make a php file that will bridge the connection between your computer and your server.  In my repository for this project I have the file called connection.php. You can download that in put in this folder : C:\xampp\htdocs\final 
After you make this file you will need a file that will be able to write to your database as well as one that will read from your database. From my repository, cards.php and tryjson.php will complete these tasks. Place them both in that same folder as well. 

At this point you have build the connection to your database and should be able to make changes to it through the internet. To test this connection type http://localhost:80/final/cards.php?uid=123456 into your browser. This should bring up a page that "Done." This means that a record has been created in your database with the uid of 123456. You can check your database at from the phpMyadmin page brought up earlier to verify. 

Your next step is to build the Arduino code that will bridge these connections for you and incorporate the NFC shield. The code that does this is available in my repository, but in the next page called Final Solution I will go into more detail about how I did it. 
