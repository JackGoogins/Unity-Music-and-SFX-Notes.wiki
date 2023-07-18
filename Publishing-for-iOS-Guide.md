<br>
<h1 align="center">Prerequisites</h1>

### Download the following:
* Apple Developer Account
* Unity Hub 
* xCode

* The following Apple Development apps (on iPhone or iPad):
   * Developer 
   * Connect 
   * FlightTest
<br>
<h1 align="center">Instructions</h1>


## Step 1: Installing with Unity Hub
1. Open Unity Hub and locate installs

2. Select three dots at the top-right corner of working installation and select _**Add Module**_

3. Select _**iOS Build Support**_ and then click _**Done**_

4. Select _**Next**_ and accept terms and conditions

5. Wait for install to finish
<br>

## Step 2: Setting up Your Certificates on Apple Developer Portal
1. Log into your developer portal (https://developer.apple.com)

2. Select the "Certificates" section and click on the _**+**_ icon to create a new certificate

3. Select _**Apple Distribution**_ option and click _**Continue**_

4. Use Keychain Access on a Mac to generate a certificate file. 
   * Ensure you use the same email address as your Apple ID when generating the certificate

5. Upload the certificate and select _**Continue**_

6. Download the certificate and keep it in a secure/safe location

7. Select _**Identifiers**_ and select the _**+**_ icon next to Identifiers 

8. Select _**App IDs**_ option and then click _**Continue**_

9. On the next page, select the type of app you want to create
 
10. Enter a description and create a Bundle Identifier using the following format:
   * _com.yourdomain.yourappname

11. Select and special capabilities your app may need then click _**Continue**_

12. Select _**Profiles**_ section and then click the _**+**_ icon to create a new profile

13. Select the App Store Distribution Option and then click _**Continue**_

14. Select your Apple ID and click _**Continue**_

15. Select the certificate that was generated earlier and click _**Continue**_

16. Enter a Provisioning Profile Name and select _**Generate**_

17. Review your details then select _**Download**_ to download the profile
<br>

## Step 3: Publishing from Unity
1. When you're ready to publish your app from Unity, press _**Ctrl + Shift + B**_ or go to _**File --> Build Settings**_ to open the Build Settings window 

2. Select iOS and then select _**Switch Platform**_ and wait for process to finish

3. With iOS selected, select _**Player Settings**_ to open the Player Settings window
   * Ensure you have _**Player**_ selected and that the iOS tab has been selected



      * _**Note: Apple Review Teams are strict on quality. For your final version, you'll have to have icons and information set before they will clear your game.**_


4. At the top of the screen, fill in the information under Player. 
   * You can also select the default app icons and cursor image 

5. Expand the _**Other Settings**_ section

6. Change the Bundle Identifier to identifier you set up in bullet point 8 in the _Setting up Your Certificates on Apple Developer Portal_ 

7. Change _**Version**_ to match the one you set up in Step 4 and set Build Number

8. Change _**Target Device**_ and set the Minimum SDK level you are targeting (iOS Version) 
   * If you are going to upload this build to the App Store, make sure you use _**Device SDK**_

9. Close player settings

10. Select _**Build**_ and choose a save location to create your XCode project.
<br>

## Step 4: Creating and Uploading your XCode
1. Open a newly created project in XCode
   * The project details should already be filled out as this was generated automatically when the project was built by the Unity Engine

   * Ensure you are signed in with the same account you need to create the certificate in step 4 of _Setting Up Your Certificate on the Apple Developer Portal_ and then set the Team to your account.

2. Create an archive file by going to _**Product ---> Archive**_ 

3. Once archiving is completed, the Archive location will open.

4. Select _**Distribute App**_ to upload archives to Apple

5. Select the distribution store you which to submit to

7. Select _**Upload**_ option and then click _**Next**_
    * Work your way through the specific settings windows that follow, choosing the settings as per your requirements 

8. Click _**Next**_ until you get to the Upload screen

9. Review your settings and select _**Upload**_