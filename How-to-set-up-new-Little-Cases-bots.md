[Whenever we make the second wiki page, we'll need to make a homepage that links to this and it. Until then, this is the homepage]

To make a new Little Cases bot:

1. Create a new avatar using the template. Try to use a unique but representative color. 

1. Set things up on bots.law:
    - Make a new group: https://bots.law/admin/channel/group/add/
    - Add a channel for Masto and another for Twitter
        - Add correct curators if possible
        - Use dummy values for any keys that are needed

1. Create new Twitter/Mastodon accounts:
    - Both: use bots+xyz@free.law for your email address
    - Mastodon: Use mastodon.social
    - Twitter: If using Firefox, be sure to turn off Privacy Badger for this.

1. On the twitter account, set the profile using this template:

    - Bio:

        > Real-time updates on the latest cases in tech. Curated by @xxx. Hosted by @freelawproject.
        > 
        > Also at @techcases@mastodon.social 

    - Location: Oakland, CA
    - Website: https://bots.law/little-cases/xyz/ (you got this when making the group)
    - Remove the birth date (required for sign up)

1. Go through the Twitter settings:
    - Add an email address (bots+xyz@free.law)
    - Set gender to "robot"
    - Automation -> @freelawproject
    - Disable direct messages (folks can use other channels to reach us)
    - Disable discoverability

1. Set up the Mastodon profile and settings:
    - Do obvious things
    - Automated deletion at six months.

1. Set up twitter and masto keys:
    - For Mastodon:
        - Sign into your Mastodon account.
        - Click **Preferences**.
        - From the list of options on the left, choose **Development**. 
        - Then click the **New** button.
        - Give your application a name. 
        - Choose the scope of your application(make sure your new app has Write permission).
        - At the bottom of the page, click the **Submit** button
        - You will be directed back to the **Your applications** page, but now you should see your application name. Click it. 
        - There are three tokens in your application's page. Copy the access token. 
        - Update the access token field of the Masto channel.

1. Have curators create accounts. Once done, add them to the channels as a curator.