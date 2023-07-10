<h2 align="center">Issue 1: [Installation Error] Cannot Install on MacOS</h2>

### Description:

* Mac can't download old Unity software that the repository is running on. I need the older software in order to implement sound effects into the repository. 

    * **Error Message:**
             ```
             “Unity-2020.3.36f1.pkg” can’t be opened because Apple cannot check it for malicious software. 
              This software needs to be updated. Contact the developer for more information.
             ```

### Cause: 

* Mac has implemented a new security policy/technology (Gatekeeper) where installers not signed are potentially considered malicious software.
    * __Gatekeeper:__ Designed to ensure that only trusted software runs on your Mac.

### Solutions:

1. Right-click on the installer and select "Open" 

     * you should be presented with the same dialog box but with an option to open the installer.

        * __Alternative:__ Approve Unity software by going to the MacOS preferences panel.

2. Approving Unity Software in MacOS Preferences Panel:

    * View the "App Security" Settings on your Mac device:

         * Go to "System Preferences" and click "Security and Privacy", then "General"
         * Click the lock and enter your password to make changes 
         * Select App Store under the header “Allow apps downloaded from.”

    * If you want to open an app that hasn’t been notarized or is from an unidentified developer:
        
         * Open "System Preferences"
         * Go to "Security & Privacy"
         * Click the "Open Anyway" button in the "General" pane to confirm your intent to open or install the app. 
         * When the warning prompt reappears, and if you're absolutely sure you want to open the app anyway, you can click "Open". 

             * *The app is now saved as an exception to your security settings, and you can open it in the future by double-clicking it, 
                just as you can any authorized app.*






    





