# HELP CENTER

## _v:1.15.6.r02_ Instructions for people who need to upgrade to version :

> Hello, during the last update (1.15.6.r01 to 1.15.6.r02) I was forced to force Gitea to work as root instead of git. If after the last update your application doesn't start anymore or if you have an old installation modify the Gitea configuration file available in `/Docker/Gitea/gitea/conf` named `app.ini` just replace the setting `RUN_USER = git` by `RUN_USER = root`.