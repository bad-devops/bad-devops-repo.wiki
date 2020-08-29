- Download the latest [https://github.com/hacs/integration/releases](https://github.com/hacs/integration/releases) file.

- Create a new folder named hacs and extract the contents of hacs.zip into this folder.

- Access your Home Assistant file system via smb://homeassistant.local/

- Go to the config folder and create a new folder named custom_components.

- Copy the hacs folder you created earlier into the custom_components folder.

- Restart Home Assistant.

- Go to [Github](https://github.com/) and create a free account.

- Once you have created your Github account go to Settings/Developer settings/Personal access tokens and generate a new token.

- Save your personal access token as you can only view it once.

- Go back to Home Assistant and then Configuration/Integrations and click the plus sign at the bottom right of the screen.

- Search for HACS in the search field and select it.

- It will take awhile for HACS to install, once it does it will prompt you to enter your personal access token from Github. Click submit.

- On the next screen you don't have to select an Area, just click Finish.

- Restart Home Assistant.

- If the icon for HACS in the left sidebar doesn't appear clear your browser cache.

- Go to Configuration/Integrations and click Options on the HACS card.

- Check the boxes for Enable AppDaemon apps discovery & tracking and Enable NetDaemon apps discovery & tracking and click Submit and Finish.

- Click HACS in the left sidebar and select from Integrations or Frontend.  Click the plus sign at the bottom right of the screen to browse and add something from HACS.  The Automations section appears empty at the moment.

