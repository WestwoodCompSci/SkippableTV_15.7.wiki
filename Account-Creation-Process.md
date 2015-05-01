# Registering user accounts with online database

In order to create an account registered through the web application, the Java application must interface the website and it's database. The website is being written in PHP, and will never run or initiate any Java Code, however, that statement is not reversible, and Java can indeed communicate with the website using PHP statements called `get` and `post`. 

The online account registration form, which still needs some styling efforts, as well as to not redirect you and all that, but the functions regarding database entry are operational, and so I think the process it uses is ready for Java implementation.

## To use the registration script:

1. Use `POST`, (do not use `GET`, I explicitly `die` the script if `GET` is used for security)

2. Use the URL: `'skippabledomain'/authentication/addaccount.php` where 'skippabledomain' is the domain of our web app. Temporarily this is `http://bytor.atwebpages.com`, and so the URL you would `post` to is `http://bytor.atwebpages.com/authentication/addaccount.php`, however this domain will eventually change.

3. `POST` the following variables:

   a. `first` - User's first name 

   b. `last` - User's last name

   c. `email` - users email, functions as user name

   d. `emailre` - must match email, used to rule out typos

   e. `password` - will become the user's password

   f. `passwordre` - must match password, used to rule out typos


## What is done with the data:

This information does not need to be known to create accounts, but I felt like I should add this partially just to stress how data is being stored especially data such as passwords.

The website has a mySQL database with two tables, one for user registration and authentication, and another for movie information (as of writing this only the former has yet been implemented). The authentication table has columns `email`, `first`, `last`, `salt`, `hash`, `key`, and `data`. The purpose of most of those should be pretty straight forward, especially `email` storing the user's email, and `first` and `last` storing the user's name. `data` will be used to store data about what shows the user has been watching and their settings for them. `salt`, `hash`, and `key`are all for authentication and encryption and will be discussed in detail throughout the rest of this section.

When the user registers, this is basically what happens with the data:
![](https://photos-5.dropbox.com/t/2/AAC8vKbrLgjoSoo1Lmbetj2CIaiSthTbjsHHbDq6FVEe2A/12/149251763/png/32x32/3/_/1/2/Untitled%20Diagram.png/CLPNlUcgASACIAMoAQ/9YP5sj9z68xGWliasYJ3Y1cLIacUjUjs-eVwUhzhbFY?size=1024x768)

A salt is created and hashed with the password using AES, and that is what is stored for the password. The hashing is done useing the key, and only with the key can it be undone.


***