To fill the database with games that are stored in the [client/games](https://github.com/CyberCRI/RedWire/tree/master/client/games) directory, use the [client/tools/reset_db.coffee](https://github.com/CyberCRI/RedWire/blob/master/client/tools/reset_db.coffee) script. 

**WARNING: This script will erase the current contents of your database (except for users). It is only useful if you want to import games at the very start.**

First, make sure that you have an admin use in your database. This can be done via the Deployd dashboard (running on [http://localhost:5000/dashboard](http://localhost:5000/dashboard) by default).

The script takes arguments of the following form:

    reset_db.coffee <server_url> <username> <password> <games_files...>

If we imagine that we have an admin user called `admin` with password `pw`, then we can fill the database like this:

    reset_db.coffee http://localhost:5000/ admin pw ../games/v3/*

If all goes well, the script should print out information regarding the games that it has created.
