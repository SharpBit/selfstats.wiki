Made for [selfstats.py](https://github.com/SharpBit/selfstats)! Image credit: [Garcia1008](https://github.com/Garcia1008)

First you need to create an account for [Heroku](https://dashboard.heroku.com) and [Github](https://github.com)

**You will need your token. For instructions, on how to get your token, click [here](https://imgur.com/gallery/ddZVt).
If you are on a phone, check the [SharpBit](https://discord.gg/9NjbQCd) discord server in #bot-support for instructions.

If you are on a phone, once you create both accounts, request the desktop site.

Go to [SharpBit/selfstats](https://github.com/SharpBit/selfstats) and click on **FORK. THIS IS IMPORTANT**

# Selfbot setup tutorial with Heroku

Create an Account with [Heroku](https://dashboard.heroku.com). Image help: [Make a Heroku Account](https://gyazo.com/bc66067fc90273c2fb8a5de794ea7b4b)

Then go to [Heroku Dashboard](https://dashboard.heroku.com)

Create a personal [app](https://imgur.com/gallery/lDPXJP5)

Give it a [name](https://imgur.com/gallery/7Kk3A)

Once you name the app, create it. Go to the settings tab, and click "Reveal Config Vars". Set Key to `TOKEN` and value to your_token. Make sure to enter your token without quotation marks and to set Key as TOKEN with all caps. Image help: [Setting a Token](http://imgur.com/gallery/zrr66)

Then, create another "Key" and set the Key as `PREFIX` and as the value, put the prefix you want(I  prefer `cr.`)
Image help: [Setting a Prefix](https://gyazo.com/0cec3fe899470c5876b2251292aa1fc9)

Then, create another "Key" and set the Key as `TAG` and as the value, enter your Clash Royale tag WITHOUT the `#`

Then go to the deploy tab and click github. Image help: [Deploy tab](http://imgur.com/554p8KK)

If you did everything correctly, type **selfbot** in the search bar and search for it. It should appear as **your_name/selfstats**. Click connect. Image help: [Connecting the repo](https://imgur.com/gallery/nndsFgd)

Once you finish that, select the **master** branch and click **Automatic Deploy**. Then scroll down a little and under **Manual Deploy**, choose the **master** branch, then click **Manual Deploy** Image help: [Auto and Manual Deploy](https://imgur.com/gallery/1nXFL) *If everything is done correctly, a green tick should appear at the end.*

Go to the **Resources** tab and under **Free Dynos** under **worker** on the right side, click the pencil icon, then click toggle "worker" on. Image help: [Toggle worker on](https://gyazo.com/f1ef026ba5e5126710e5a5a6f135d56a)

IF EVERYTHING IS CORRECT, GO TO DISCORD AND TYPE `cr.ping`, or whatever your prefix is + `ping`
Example 1: Prefix: `s.` Type: `s.ping`
Example 2: Prefix: `cr.` Type: `cr.ping`
**and so on...**
# UPDATE THE SELFBOT

To **update** the selfbot, in your forked repo(repository), go to settings, scroll down, and click delete repo. Type in the repo name(selfstats) to delete, then refork the repo. In your heroku app, go to deploy and under GitHub, click disconnect. Refresh the page. Connect to GitHub again and redeploy. You have updated the selfbot! I recommend you join the [SharpBit](https://discord.gg/9NjbQCd) discord server to stay tuned with when you should update the bot and all the new commands I am implementing into the selfbot and when you think it will be worthwhile to refork the bot to get newer, cooler, and more advanced commands.

For more help, join the official [SharpBit](https://discord.gg/9NjbQCd) discord server and ask me(Jason#1510)
