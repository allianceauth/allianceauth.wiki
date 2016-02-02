# Overview
Discord is a web-based instant messaging client with voice. Kind of like teamspeak meets slack meets skype. It also has a standalone app for phones and desktop.

# Setup
### Creating a Server
First thing you’ll need in an account to manage the server (preferably the server owner). Navigate to the [Discord site](https://discordapp.com/) and register a user to act as the server manager. **It is not possible to use this account as your own personal one.**

On the left side of the screen you’ll see a circle with a plus sign. This is the button to create a new server. Go ahead and do that, naming it something obvious.

Now retrieve the server ID from the URL of the page you’re on. The ID is the first of the very long numbers. For instance my testing server’s url look like:

    https://discordapp.com/channels/120631096835571712/120631096835571712

with a server ID of `120631096835571712`

### Update Settings
We need to update some values in the settings
 - [DISCORD_SERVER_ID](https://github.com/R4stl1n/allianceauth/wiki/Settings#discord_server_id) is the ID you just retrieved
 - [DISCORD_USER_EMAIL](https://github.com/R4stl1n/allianceauth/wiki/Settings#discord_user_email) is the email you just used to register
 - [DISCORD_USER_PASSWORD](https://github.com/R4stl1n/allianceauth/wiki/Settings#discord_user_password) is the password you just registered with.

# Linking Accounts
Instead of the usual account creation procedure, for Discord to work we need to link accounts to AllianceAuth. When attempting to enable the Discord service, users are presented with a form to enter their Discord account email and password. They will need to create an account if they don't have one prior to continuing. These credentials are not stored, only used to make a few API calls determining their user ID and to invite them to the server. Discord is planning OAuth tokens in the future, until then this method will have to do.

# Managing Roles
Once users link their accounts you’ll notice Roles get populated on Discord. These are the equivalent to Groups on every other service. The default permissions should be enough for members to chat and use comms. Add more permissions to the roles as desired through the server management window.

#Setup Complete
You’ve completed the steps required to make Discord work with AllianceAuth. Discord is still young: as they improve management abilities we’ll update the managers and this guide.