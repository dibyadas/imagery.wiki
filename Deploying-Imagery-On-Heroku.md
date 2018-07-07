# Introduction
This guide will outline the procedures for deploying imagery on Heroku. After following this guide, you'll have a fully functional installation of imagery hosted on your Heroku account.

The installation procedure consists of mainly three parts : 
1. Slack Setup,
2. Imgur Setup, and
3. Deploying to Heroku

# Prerequisites 
For following this tutorial, you should have :
1. Your own slack workspace to where imagery should be added. If you don't have one already, set up one [using this link](https://slack.com/get-started#create).
2. A heroku account, where imagery is hosted. Get one for free from [here](https://signup.heroku.com/).
4. An imgur account, to where the images uploaded to slack will be stored. Create one by [clicking here](https://imgur.com/register).

# Slack Setup
## Create an application
Follow these steps to create a slack application.
### 1.Login to your slack workspace
Login to your slack workspace you have created earlier. 
### 2.Build a slack application
Click [this link](https://api.slack.com/apps?new_app=1) to go to slack application building page. You'll see something like this : 
![](https://api.slack.com/apps?new_app=1)

On App Name field, type `Imagery` and on the drop down menu select your workspace. Then click `Create App`.

To configure the rest of this slack app, we need to host imagery to heroku. We'll do the rest of slack configuration after deploying imagery to heroku.

# Heroku Setup
## 1.Create heroku app from GitHub link 
![](https://screenshotscdn.firefoxusercontent.com/images/c92c07b2-2435-4786-9420-edea0928352f.png)

Click the `Deploy to Heroku` button on [imagery github page](https://github.com/dibyadas/imagery).
You'll be asked to login to heroku, login using the account you've created earlier.
Once you login, Heroku will ask you to enter an app name. Enter an app name of your choice like _imagery-heroku_ and click `Deploy App`.
## 2.Obtain the app url
Once you click the `Deploy App` button, you'll see a page like this : 
![](https://screenshotscdn.firefoxusercontent.com/images/907c8e88-169a-4961-b419-c7f30af0a88c.png)

Click the `View App` button. This will open your hosted app, it will show some errors as we haven't finished the setup yet. Copy the URL of that opened app. You need this url to setup the rest of the slack app. We will refer to this as **_YOUR_HEROKU_URL_** from now on.
We now need to get access token and client id from slack and imgur respectively and configure it on our Heroku app.
# Imgur setup
## Create an Imgur Application
Login to your imgur account and then [click this link](https://api.imgur.com/oauth2/addclient) to add an imgur application. Choose Application without callback url and fill up the fields. 
## Get your Imgur Client ID
After you've done the previous step, you'll see a page like this:
![](https://screenshotscdn.firefoxusercontent.com/images/cc138768-fcb2-43cf-ac81-d923d7ad4a81.png)
The text underlined in the picture is the client ID we need. This ID will from now on will be referred to as **_YOUR_IMGUR_CLIENT_ID_**
We are now done with the imgur part, let's continue configuring our slack app.
