Made for [selfstats.py](https://github.com/SharpBit/selfstats)!

First you need to create an account for [Heroku](https://dashboard.heroku.com) and [Github](https://github.com)

**You will need your token. For instructions, on how to get your token. [ON PC](https://github.com/SharpBit/selfstats/wiki/PC-TOKEN), [ON MAC](https://github.com/SharpBit/selfstats/wiki/MAC-TOKEN), [ON ANDROID](https://github.com/SharpBit/selfstats/wiki/ANDROID-TOKEN)

If you are on a phone, once you create both accounts, request the desktop site.

Go to [SharpBit/selfstats](https://github.com/SharpBit/selfstats) and click on **FORK. THIS IS IMPORTANT**

# Selfbot setup tutorial with Heroku

Create an Account with [Heroku](https://dashboard.heroku.com). Image help: [Make a Heroku Account](https://gyazo.com/bc66067fc90273c2fb8a5de794ea7b4b)

Then go to [Heroku Dashboard](https://dashboard.heroku.com)

Create a personal [app](https://gyazo.com/1bc537c179ed1e52f038d1f1772517be)

Give it a [name](https://gyazo.com/d34481c939cf84f18bbcc41314e52e77)

Once you name the app, create it. Go to the settings tab, and click "Reveal Config Vars". Set Key to `TOKEN` and value to your_token. Make sure to enter your token without quotation marks and to set Key as TOKEN with all caps. Image help: [Setting a Token](https://gyazo.com/8d76011be0baae41c8c1e8906e31bdcc)

Then, create another "Key" and set the Key as `PREFIX` and as the value, put the prefix you want(I  prefer `cr.`)
Image help: [Setting a Prefix](https://gyazo.com/4e18bab65de32bafb59fd06e80ee4a66)

Then, create another "Key" and set the Key as `TAG` and as the value, enter your Clash Royale tag WITHOUT the `#`
Image help: [Entering a Clash Royale Tag](https://gyazo.com/e206c217dd18eb0502218704cfde383e)

Then go to the deploy tab and click github. Image help: [Deploy tab](https://gyazo.com/7dca91e4a04c9f47cee15d23cc7b4103)

If you did everything correctly, type **selfstats** in the search bar and search for it. It should appear as **your_name/selfstats**. Click connect. Image help: [Connecting the repo](https://gyazo.com/7c52b7c766869fba9d2ca0eddfb1fdf4)

Once you finish that, select the **master** branch and click **Automatic Deploy**. Then scroll down a little and under **Manual Deploy**, choose the **master** branch, then click **Manual Deploy** Image help: [Auto and Manual Deploy](https://gyazo.com/076ce7251615f326afb9dd16b1ec9155) *If everything is done correctly, a green tick should appear at the end.* [Confirmation](https://gyazo.com/2d3a7a2b27a1e0fa0da2a96a14908840)

Go to the **Resources** tab and under **Free Dynos** under **worker** on the right side, click the pencil icon, then click toggle "worker" on. Image help: [Toggle worker on](https://gyazo.com/4f9ec52bdc288270e58ac184e6bd8529) If it doesn't appear, make sure you did everything correct. You **MIGHT HAVE TO REFRESH THE PAGE** `<--------`

IF EVERYTHING IS CORRECT, GO TO DISCORD AND TYPE `cr.ping`, or whatever your prefix is + `ping`
Example 1: Prefix: `cr.` Type: `cr.ping`
Example 2: Prefix: `stats.` Type: `stats.ping`
**and so on...**
# UPDATE THE SELFBOT

Go to your forked repository (https://github.com/username/selfstats). Go to settings, scroll down, and click delete repo. Type in the repo name(selfstats) to delete, then refork the repo. In your heroku app, go to deploy and under GitHub, click disconnect. Refresh the page. Connect to GitHub again and redeploy. You have updated the selfbot! I recommend you join the [SharpBit](https://discord.gg/9NjbQCd) discord server to stay tuned with when you should update the bot and all the new commands I am implementing into the selfbot. You can decide when it will be worthwhile to refork the bot to get newer, cooler, and updated commands. ***If you need help with updating your selfbot, click the link below to join the discord server and ask for help there!***

For more help, join the official [SharpBit](https://discord.gg/9NjbQCd) discord server and ask me (SharpBit#1510)