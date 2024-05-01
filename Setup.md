# Setup

Setting up ichbineinbotc00l maybe isn't easy but should still be easily possible.

## api-token

Firstly you'll need a Twitch Token which can be obtained from https://twitchtokengenerator.com/ or from your own application.

The bot will need the following permissions: 
* clips:edit
* chat:read
* chat:edit
* moderator:read:chatters
* user:write:chat
* user:read:chat

**List maybe isn't complete because I just picked everything :)**

## channel

In the channel setting in the config you have to put in the channel name, in channelID you have to put in the ID of the channel which can be obtained from doing `!getid`, the channelID is currently only required for clipping, watchtime and channel point rewards

## The end

in the username field you put in the username of the bot(Because the bot shouldn't see itself in watchtime)

Once you are finished setting up you can change `agreeMIT=false` to `agreeMIT=true` to confirm that you agree to the [MIT licence](https://github.com/Onako2/ichbineinbot/blob/master/LICENCE)

## Setting up moderators

Because I am not a skilled Java programmer yet, you have to manually put in the userIDs of your moderators in `allowModeratorAction.txt`.

They file may look something like this:

`703733739;
173578314;`

The IDs have to be seperated by semicolons(;)

I think that's all? If you need help join my Discord or open an issue on GitHub! `https://discord.gg/ycj7tJ5rFk`