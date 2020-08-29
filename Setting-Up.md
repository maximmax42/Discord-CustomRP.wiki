# Setup process
* Go to https://discord.com/developers/applications/
* Click **Create an application**
* Rename the application, chosen name will be displayed after "Playing" in the status. Leave everything else as is.
* Copy **Client ID** (NOT CLIENT SECRET!) and paste it in Custom RP field **ID**, then press **Connect**. If done correctly, your status in Discord should now say "Playing **[name of the app]**"
* On your application's page, navigate to Rich Presence -> Art Assets and upload at least one image under Rich Presence Assets if you want to use them. In Custom RP, there is a handy **Upload Assets** button in File menu (you can also use Ctrl+U) that will take you there if your ID field is set up properly.
* Navigate back to Rich Presence page and use the visualizer to set up fields **State, Details, Large Image Key, Large Image Text, Small Image Key, Small Image Text, Party Size, Party Max**. All of those are optional.
* After you've found the setup that pleases you, copy the values into Custom RP's corresponding fields and hit **Update Presence** (or **Connect** if you aren't already connected).
* Congratulations, you're wonderful!

# Notes
* If you don't want to set up small or large image, leave all related fields in the program blank.
* If large image is not set, small image settings will be ignored.