## Cloning the github now you have to clone Ballsdex github by running this command

`git clone https://github.com/Ballsdex-Team/BallsDex-DiscordBot.git`

This will be done in some seconds

Once it's successfully cloned navigate to the directory by running

`cd BallsDex-DiscordBot`

This will navigate you to Directory
![Screenshot_2024-08-13-19-57-41-85_84d3000e3f4017145260f7618db1d683](https://github.com/user-attachments/assets/95bd2934-f0e1-4470-ad25-c569f8d33212)

## creating the shell

Now you have to create a virtual environment you can simply do it by running this command on the BallsDex-DiscordBot directory

`poetry shell`

This will create and direct you to the virtual environment but it may take little longer but dond worry it only take long time for first time only 
![Screenshot_2024-08-13-20-00-07-63_84d3000e3f4017145260f7618db1d683](https://github.com/user-attachments/assets/606cd917-b58f-41f5-a00d-c8c9c2b5a380)


## Installing all necessary things 
Once inside the poetry shell session run this command 

`poetry install` 

This will install all the dependencies for ballsdex (eg. Discord.py aerich etc...) 
This gona take a while but dond worry you have to only do it once 

Once the installation is completed run 

`python3 -m ballsdex`

This will generate the config file 
![227784222-060decdf-87c0-46c8-a69c-1f339bf90d9e](https://github.com/user-attachments/assets/560deb11-5dea-40c8-9fb7-e471c101b51d)

## setting up the config.yml 
This is section where you config your bot 
Run Nano config.yml to open the file 


![IMG_20240813_210127](https://github.com/user-attachments/assets/a94be1b6-fbf7-43bd-ab10-00689e5b5f51)

You can see this configuration file and set up your config after that you can close it by hitting CTRL on tab down Then C on your keyboard 

## starting the bot 
Now it's time to turn on the bot first run this on the 

`export BALLSDEXBOT_REDIS_URL="redis://127.0.0.1" 
`export BALLSDEXBOT_DB_URL="postgres://yourpostgresusername:yourpostgresuserpassword@localhost:5432/youedatabasename"`
When you run this command nothing will prompt dw it's successfully done make sure to not remove the quoats " at the end 
![Screenshot_2024-08-13-21-11-32-20_84d3000e3f4017145260f7618db1d683](https://github.com/user-attachments/assets/e097a0e4-32a0-4ff5-93b4-e07465ba67b2)

Now it's done you should able to start your bot now by this command

`python3 -m ballsdex`
![Screenshot_2024-08-13-21-14-50-62](https://github.com/user-attachments/assets/f0091608-f5a5-4c6a-b5f3-63ee911927ad) 

Now your bot is successfully started you can access and add collectibles to the bot now 
And Now you successfully made a Dex bot running on your mobile hit CTRL on tab down C on your keyboard to shut down the bot 

## ways to start 

you can run 

`python3 -m ballsdex --dev` 
This will allow you to use developer mode aka use eval commands 

`python3 -m ballsdex --disable-rich`

I recommend you to start the bot with this command because it will use less weight starting text means bot will be very little more faster and battery save

You can use 

`python3 -m ballsdex &` to run it on background 

Or 

`poetry run nohup python3 -m ballsdex --dev --disable-rich &`
![Screenshot_2024-08-13-21-16-17-22_84d3000e3f4017145260f7618db1d683](https://github.com/user-attachments/assets/4a895d4b-f104-4909-9f4d-8c648f8b353d)




