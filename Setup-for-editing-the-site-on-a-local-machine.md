First-time setup for editing the Atlas of Design website: 

Outline (details below): 
* Install Github 
* Install Ruby
* Install GeMS
* Install Jekyll 
* Have git installed 
* Clone this repository 
* Get jekyll to serve your local copy of the website
* At the end of this process, you should be able to view your local copy of the website in a browser.  

I am trying to detail all of the necessary steps here. 

## Install Github for Desktop
Install [Github for Desktop](https://desktop.github.com/) or be familiar with github command line. 

## Install Ruby 
Follow the Ruby link on the Jekyll Installation page. Here is a walkthrough of the Jekyll instructions: https://jekyllrb.com/docs/installation/

For windows, you will be directed to Ruby Installer. Download the recommended version and run the installer. 
I was unsure of settings, so I chose to just "press enter" as the installer prompted. 

Now I am able to search for Ruby in the start menu and "Start Command Prompt with Ruby" comes up. I think this means I have successfully installed Ruby. 

## Install Gems
In the Command Prompt with Ruby, run this: 

`gem update --system`    

(may need to be administrator or root)

## Install Jekyll 
In the Command Prompt with Ruby, run this: 

`gem install jekyll` 

Then run this to confirm that it installed: 

`jekyll -v`

The v flag is for 'version'  -- the prompt should report the version number. 

## Install Bundler 
In the Command Prompt with Ruby, run this: 
`gem install bundler` 

You can run this to confirm that it is installed: 
`bundler -v` 

## More setup steps? 
I think I still need to install GCC and Make? The Jekyll site says I need them. However, I went ahead without them, and things seem to be working. 


## Clone the repo from Github 

Using your favorite method of working with github repos, clone the repo onto your machine. I (Caroline) use the Windows desktop client to manage the github repo. Note the location of the repo folder on your machine. 

## Run the webpage using Jekyll 
Using the Command Prompt with Ruby, first change directory to the folder of the github repo. For me, that looks like this: 
`cd C:\Users\Caroline\Documents\GitHub\atlasofdesign.org` 

Then run this: `jekyll serve --watch`

It reports "Server address: http://127.0.0.1:4000" -- visit this in a browser (localhost:4000 also works) to see the generated webpage. 




