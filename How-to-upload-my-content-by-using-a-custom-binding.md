If you want to upload content to this repository easily, first you need to create a new repository, then you will need this script to make it easy.

Three scripts, one used to generate default config and the other to read config and upload it.

In the config:

(githack)
copywhitelistedfiles=0 #If you want to copy whitelisted files to an appart folder please set this option to 1.
uploadurl=...git #The repo url to upload it

(githackwhitelist)
#This config file is the opposite of .gitignore file and this is used to tell the script what files will it upload.