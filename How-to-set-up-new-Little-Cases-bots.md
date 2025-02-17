To make a new Little Cases bot:

1. Create a new avatar using the template. Try to use a unique but representative color. 

1. Set things up on bots.law:
    - Make a new group: https://bots.law/admin/channel/group/add/
    - Make a new channel for each of the bot's social media accounts: https://bots.law/admin/channel/channel/add/

1. Create new accounts:
    - All: use bots+xyz@free.law for your email address
    - Mastodon: Use mastodon.social
    - Twitter: If using Firefox, be sure to turn off Privacy Badger for this.
    - Threads: Make sure the account is public.
    - Bluesky: Create a new account with a temporary handle (we'll need to change it later to use our domain, but this will still be reserved so no one else will be able to use it)

1. Go through the Twitter settings:
    - Set up profile:
        - Bio:
            > Real-time updates on the latest cases in tech. Curated by @xxx. Hosted by @freelawproject.
            > 
            > Also at @techcases@mastodon.social
        - Location: Oakland, CA
        - Website: https://bots.law/little-cases/xyz/ (you got this when making the group)
        - Remove the birth date (required for sign up)
    - Label account as automated:
        - Go to **Settings > Your account > Account information > Automation**
        - Use @FreeLawProject as managing account.
    - Go to **Settings > Privacy and safety**:
        - Disable direct messages (folks can use other channels to reach us)
        - Disable discoverability
    - Disable email notifications (**Settings > Notifications > Preferences > Email notifications**)

1. Set up the Mastodon profile and settings:
    - Do obvious things
    - Automated deletion at six months.

1. Set up Bluesky handle with our domain (so its `xyz.bots.law` instead of `xyz.bsky.social`):
    - Go to **Settings > Account > Handle**.
    - Click "I have my own domain" button.
    - Enter the `xyz.bots.law` handle for the bot.
    - After entering the new handle, follow the instructions to add a new DNS record to our domain.

1. Make the bots follow the FLP account on Twitter/Mastodon.

1. Set up twitter, masto, Bluesky and Threads keys:
    - For Mastodon:
        - Sign into your Mastodon account.
        - Click **Preferences**.
        - From the list of options on the left, choose **Development**. 
        - Then click the **New** button.
        - Give your application a name (this name doesn't matter). 
        - Choose the scope of your application(make sure your new app has full Write permission).
        - At the bottom of the page, click the **Submit** button
        - You will be directed back to the **Your applications** page, but now you should see your application name. Click it. 
        - There are three tokens in your application's page. Copy the access token. 
        - Update the access token field of the Masto channel (the secret token should be blank)
    - For Twitter:
        - Log in to your bot's Twitter account.
        - On the server or your local machine, set the consumer key and secret from the @freelawproject account in your .env file (either location works).
        - Run the script using the following command:

                docker exec -it bc2-django python /opt/bigcases2/scripts/get-twitter-keys.py

        - Click on the link that the script produces, then click "Authorize App" (Make sure you are logged in to your bot's Twitter account!).
        - Copy the code shown on the web browser and paste it into the console running the script and press enter.
        - Copy the account ID, access token and secret access token to the channel for the bot.

    - For Bluesky:
        - Log in to your bot's account.
        - Go to **Settings > Privacy and Security > App Passwords**.
        - Then click the **Add app password** button.
        - Give your application a name (this name doesn't matter).
        - Copy the password of your new application.
        - Paste the password into the access token field of the channel (the secret token should be blank)
        - Copy your handle without the @ symbol(you can find it on the profile page) and paste it into the account id field.

    - For Threads:
        - Make sure the [One-Time Setup][one-time] has been completed.
        - Log into the [Meta developers console][meta-console] and go to your app's Dashboard.
        - Go to **App Roles > Roles > Add People**.
        - Enter the username and select the role **Threads Tester**.
        - Log into the account on Threads.
        - Go to **[Settings > Account][threads-account] > Website permissions > Invites**.
        - Accept the invite.
        - On the server or your local machine, set the app ID and app secret from the Meta app in your `.env` file (either location works, but [the server should have this already][one-time]).
        - Run the script to get the account credentials with the following command:

                docker exec -it bc2-django python /opt/bigcases2/scripts/get-threads-keys.py

        - Follow instructions in CLI:
            - In a browser go to link generated by script.
            - Log into the Threads account and authorize the Meta app. This will redirect you to a bots.law view with a code.
            - Copy the code and paste it in the command line.
            - Use the information provided by the script to create the new Threads channel.

1. Test that bots are working correctly by adding yourself as curator, and add a case that is **not currently being followed by other bots** (see [related issue][bug-report]).
    - [This old docket][test-case-docket] is probably a safe bet.
    - Make sure to **clean up**:
        - [Delete the subscription][subscription-admin] from our DB before launching the bot!
        - Delete all the created posts in each social media account.

1. Have curators [create accounts in bots.law](https://bots.law/register/). Once this is done, add them to the channels as a curator, and make sure the channels are enabled.

[one-time]: https://github.com/freelawproject/bigcases2/wiki/One%E2%80%90Time-Setup-to-enable-Threads
[threads-account]: https://www.threads.net/settings/account
[meta-console]: https://developers.facebook.com/apps
[bug-report]: https://github.com/freelawproject/bigcases2/issues/422
[test-case-docket]: https://www.courtlistener.com/docket/60109082/test-case/
[subscription-admin]: https://bots.law/admin/subscription/subscription/

