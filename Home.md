# Creating a augmented reality app with 4DViews Volumetric Capture

For my second volumetric class I wanted to not only get an engaging capture, but also deploy it to an augmented reality (AR) app on my iPhone. After successfully deploying an AR app using a 4DViews Capture + Unity plugin, I was very aware of the lack of tutorials and documentation around each step of the process. To make easier for my classmates to deploy and showcase their awesome work, I decided to make a step-by-step guide. 

While this is a good, general Vuforia tutorial, this is really meant for people utilizing a [4DViews](https://www.4dviews.com/) system. While I have my full repository uploaded, this guide should be follow step by step. Also, I am using a **Mac** and I'm deploying to **iPhone**. Using windows and android should not only be similar but easier to deploy. 

I am not an iOS developer, so I am encouraging people to submit Pull Request if their code is better. (It probably is)

## Step 1 
### Capture, Render, and Export your volumetric capture off the 4DViews system.

4DViews exports a filetype .4ds, you need plugins to make Unity understand the system's capture. Typically, 15 second capture, at 30fps would be a little less than half a gigabyte.

## Step 2
### Download Unity Hub + Unity 2018.4.12f1
[Click this link to Create a Unity account (if you don't have one)](https://id.unity.com/en/conversations/9d93c0eb-460b-4339-b9a1-97dc3e29936e012f)

[Click this link to download Unity Hub](https://public-cdn.cloud.unity3d.com/hub/prod/UnityHubSetup.dmg?_ga=2.2087473.1036159940.1575574700-22838654.1573235003)

Sign Into Unity Hub with your new account and click License Management. Click "Manual Activation". If this isn't popping up click the settings button on the top right.

![](https://github.com/nicholasoxford/4dviews_vuforia_AR/blob/master/screenshots/Screen%20Shot%202019-12-05%20at%202.50.22%20PM.png?raw=true)

Click Save License Request and save it somewhere easily accessible. Either click on the link below  "Save License Request" or click [here](https://license.unity3d.com/manual).

Upload the file you just saved and click next. 

**On the next page make sure to click "Unity Personal Edition". Then click "I don’t use Unity in a professional capacity."**

Download the _new_ license file in a place you can easily find it and return back to the unity hub. 

On Unity Hub click next and locate the file you just downloaded. It should have an filetype of ".ulf". Click Confirm. Now go to the top right where it says "preferences" and click back. 

Click the "Installs"  tab on the left and then click "Add". 

Locate **Unity 2018.4.12f1 LTS** and click next. Now chose which Modules you want. 
* Check Vuforia Augmented Reality Support
* If you are on Windows and deploying to android chose Windows Build Support and Android Build Support".
* If you are on a Mac and deploying to iPhone chose Mac Build Support and iOS Build Support".

Let it Download.

## Step 3 
### Setting up  Vuforia

[Create a Vuforia Account](https://developer.vuforia.com/vui/auth/register).

[Create A Development Key](https://developer.vuforia.com/vui/develop/licenses)
* 


















