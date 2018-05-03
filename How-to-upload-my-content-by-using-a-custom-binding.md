If you want to upload content to this repository easily, first you need to create a new repository, then you will need this script to make it easy.

Three scripts, one used to generate default config and the other to read config and upload it.

In the config:

(githack)

uploadmode=0

#0 = Don't use local gitignore

#1 = Using gitignore file

copymode=0 

#0 = Don't copy anything and upload.

#1 = Copy to "copyfolder" path.

#2 = Copy to "copyfolder" using gitignore file.

#3 = Copy to "copyfolder" using custom ignore file.

uploadurl=...git #The repo url to upload it

copyfolder=...

(githackwhitelist)
#This config file is the opposite of .gitignore file and this is used to tell the script what files will it upload.