1. take a look at [https://dev.twitch.tv/docs/v5/guides/irc/]
1. use the [Twitch Chat OAuth Password Generator](http://twitchapps.com/tmi/) to generate a token
1. save the token in a text file - literally one line that says `oath:<token data>`
1. update config.json to point to the text file that contains the oAuth token
1. update config.json to have the username of the account for which you just got the oAuth token
1. make sure the twich config is configured to join the channel(s) you want the bot to join