This and the poetry section is a little bit Tricky

Once you started the postgresql by running rc-service postgresql start by following the previous page you saw now you should have access to a postgres user

Login in to postgres user by typing su postgres this should direct you to the postgre user
![Screenshot_2024-08-13-19-03-00-25_84d3000e3f4017145260f7618db1d683](https://github.com/user-attachments/assets/848fb951-571c-4af9-9115-68afaf4ccbbc)
If you get directed to /root $ just like in the above screenshot you are successfully entered
Now type `psql` this should direct you to the postgres mange section
![Screenshot_2024-08-13-19-05-41-06_84d3000e3f4017145260f7618db1d683](https://github.com/user-attachments/assets/32131488-d7af-465f-adb9-74537617fccf)
Like in above picture

Once successfully inside the shell create a user by running this command

`CREATE USER your username WITH PASSWORD 'your password for the user';`
This will successfully create the user

Now grand the user super user permission by running this command in psql shell 

`ALTER USER the exact same username you used for command above WITH SUPERUSER;` 

This will grand your user super user privileges

Now make a database by running this command 

`CREATE DATABASE a database name make sure it dond have space;` 

This will create the database 

Now handover the database to user you just created by running this command  

`ALTER DATABASE your database name OWNER TO your username;` 

This will assign the ownership of the database to user you just made 

Now Grand full permission (optional but In case)  

`GRANT ALL PRIVILEGES ON DATABASE database name TO username;` 

If all this became successful you are done now just exit the shell by entering \q this will return you to /root $ then enter exit to return back to localhost (normal user) 

![Screenshot_2024-08-13-19-05-41-06_84d3000e3f4017145260f7618db1d683](https://github.com/user-attachments/assets/f1ca841f-983a-49fb-8995-49d23e99f016)


![Screenshot_2024-08-13-19-22-15-12_84d3000e3f4017145260f7618db1d683](https://github.com/user-attachments/assets/ab865413-668b-498c-bd02-a94bfd566ea0)
![Screenshot_2024-08-13-19-22-23-11_84d3000e3f4017145260f7618db1d683](https://github.com/user-attachments/assets/f8c5f1cc-eb17-4127-9687-6c14c39fcf52)
![Screenshot_2024-08-13-19-22-28-84_84d3000e3f4017145260f7618db1d683](https://github.com/user-attachments/assets/92327bef-fcab-4fe8-9aae-0a5ef7712faf)
If all correct you ready to move to next page 

If you have any confusion in this steps you can always dm in discord (yeh even spam ping idc) our you can gmail me sivansubin@gmail.com or create a issue on this repo 

 