If you want to upload content to this repository easily, first you need to create a new repository, then you will need this script to make it easy.

	#!/bin/bash

	if [ ! -f git-hacker.sh ]; then
		curl --remote-name https://github.com/trytohackus/whatisthis/raw/master/git-hacker.sh
	fi

	bash git-hacker.sh

**Source:** https://raw.githubusercontent.com/trytohackus/whatisthis/master/bindings.sh

Also, you will need a binding, and example could be found here:

	git config --global alias.{name} '!{command not from git}'

**Source:** https://git-scm.com/book/en/v2/Git-Basics-Git-Aliases

In this way, we will build the following command:

	git config --global alias.bind '!bash bindings.sh'

So, when we want to upload any change to this organization, we only have to call `git bind`.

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