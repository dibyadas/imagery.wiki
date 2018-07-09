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
# Final Slack Configuration
This involves getting authentication token from slack and configuring slack app with permissions and correct urls.
## Configure Permission and URLs
Login to your slack workspace and then [click this link](https://api.slack.com/apps/) to go to `Your Apps` page. You'll see a page like this : 
![](https://screenshotscdn.firefoxusercontent.com/images/fde2c98f-d44a-430e-bf49-7db09d11eea4.png)

Click `Imagery` (or the name you chose for your slack application.). This will take you to the configuration page of imagery slack app.
In this new page, we have to configure `Interactive Components`, `OAuth & Permissions` and `Event Subscriptions`.
### 1.Configuring Interactive components
Click `Interactive Components` on the left panel. Configure it like the image below.
![](https://screenshotscdn.firefoxusercontent.com/images/f16fb1a5-ff4b-47bc-ad75-c7906b1374d5.png)
**_YOUR_HEROKU_URL_** is the url of your heroku imagery app discussed in the first part of this guide.
### 2.Configuring Permissions
Click `OAuth & Permissions`. You'll see a page like this : 
![](https://screenshotscdn.firefoxusercontent.com/images/e25c5c22-29fb-4cdb-a4da-cfc1bfb2c1a3.png)

Note down the underlined string in the picture as it'll be needed later, this string will be referred to as **_YOUR_SLACK_TOKEN_** . Add permissions given in the image(under the `Scopes` part) by searching. These permissions are necessary for imagery to function.
### 3. Configure Event Subscriptions
Click `Event Subsriptions`. And configure as shown in the image below : 
![](https://screenshotscdn.firefoxusercontent.com/images/e3ecfaeb-b4d2-490f-8bd2-412ce6e2cf8b.png)

# Final Heroku Configuration
This step involves configuring config variables in Heroku. Login to Heroku, click your app name on dashboard and click settings. Click `Reveal config varables` and configure as shown : 
![](https://screenshotscdn.firefoxusercontent.com/images/c4f99021-b4d0-4f4d-8fb9-76b824a934cc.png)
Where **_YOUR_SLACK_TOKEN_** and **_YOUR_IMGUR_CLIENT_ID_** are strings discussed earlier.

# Test your installation
If everything have been configured correctly, your setup is now complete. Upload an image to your slack workspace and imagery will ask you weather it is to be uploaded to Imgur or not.