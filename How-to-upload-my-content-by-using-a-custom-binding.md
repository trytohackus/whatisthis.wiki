If you want to upload content to this repository easily, first you need to create a new repository, then you will need this script to make it easy.

Three scripts, one used to generate default config and the other to read config and upload it.

In the config:

(githack)

localcopy=true|false

#true = Copy to copypath

#false = Don't copy

ignoremode=0|1|2

#0 = Don't use ignorefile.

#1 = Use default gitignore file.

#2 = Use custom ignore file.

uploadurl=...git #The repo url to upload it

copypath=...

(githackwhitelist)
#This config file is the opposite of .gitignore file and this is used to tell the script what files will it upload.