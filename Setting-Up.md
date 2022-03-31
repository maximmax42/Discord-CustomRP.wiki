**English** | [Русский](https://github.com/maximmax42/Discord-CustomRP/wiki/Setting-Up-ru)
# Setting Up
If you experience any errors, check out [FAQ](https://github.com/maximmax42/Discord-CustomRP/wiki/FAQ).
## Setup process
* Go to https://discord.com/developers/applications/.
* Click **New Application** in the upper right corner.

![image](https://user-images.githubusercontent.com/2225711/161050202-c796103d-6712-401e-be96-3f3712512375.png)
* Choose the name for the application, it will be displayed after "Playing" in the status; hit **Create**.
* Copy the **Application ID** and paste it in Custom RP field **ID**, then press **Connect**. If done correctly, your status in Discord should now say "Playing **[name of the app]**".
  * Note: If you have a custom status set (the one with emoji), it will be prioritized over your CustomRP one. It will be seen in the profile popup though.

![image](https://user-images.githubusercontent.com/2225711/161050341-8169af53-5d3f-44d6-b745-cc711e8d1476.png)
* On your application's page, navigate to Rich Presence -> Art Assets and upload at least one image under Rich Presence Assets if you want to use them. In CustomRP, there is a handy **Upload Assets** button in File menu (you can also use Ctrl+U) that will take you there if your ID field is set up properly.
  * Alternatively, you can just insert a URL to the image in the **Key** field.
  * Note: While you can name your asset with any name up to 999 symbols, the API will only accept names with 256 symbols max.
* Navigate to Visualizer page to set up fields **State, Details, Large Image Key, Large Image Text, Small Image Key, Small Image Text, Party Size, Party Max**. All of those are optional.
* After you've found the setup that pleases you, copy the values into Custom RP's corresponding fields.
  * Tip: You can hover over almost any control in the app (including labels line **Details**) and it'll give you a tooltip!
* If you want to set up buttons as well, fill in both Text and URL fields.
  * Note: When you will click on the buttons in your own presence, they will not work, but don't worry, they will work for everyone else. It's a problem on Discord's side.
* Hit **Update Presence** (or **Connect** if you aren't already connected).
* Congratulations, you're wonderful!

### I use more than one Discord client, what do I do?
If you have more than one Discord client and you wish your presence to show up on a different account from the one app chose automatically, please press **Disconnect**, then hold Ctrl+Shift keys on your keyboard and press **Connect**. A window with a number input will pop up, put a number 1, close the window, and press **Connect** again, without Ctrl+Shift. In case it's a wrong account again, try number 0, then 2 and so on up until 9.

If you want the presence to be active for all accounts you're logged into, sorry, it's not possible just yet. Stay tuned for updates though!

## Notes
* If you don't want to set up small or large image, leave all related fields in the program blank.
* If large image is not set, small image settings will be ignored.