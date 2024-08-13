Once your inside Alpine you have to install a few things

# Openrc 
Install it by typing this 
`apk add openrc`

After installing it type this 
`sudo openrc` 

This is to on redis and postgresql faster because other wise it's a long command to on them manually 

# PostgreSQL 
Install it by 
`sudo apk add postgresql postgresql-client`

After installing it run this command `sudo su postgres -c "initdb -D /var/lib/postgresql/data"`

This will intlize the postgresql database if this command won't work try removing sudo our " at end 

Once you successfully completed all this run `rc-service postgresql start`
To start the PostgreSQL database

# Redis

`sudo apk add redis`

Then `rc-service redis start`

# Nano

This is text editor

`sudo apk add Nano`

# git

`sudo apk add git`

# Python

`sudo apk add Python3`

Then after installing python run `sudo apk add py3-pip`

Once you successfully installed all them you are ready to go on next page
