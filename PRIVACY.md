# Tangrami Privacy Policy

Effective date: December 30, 2026

This policy explains what data Tangrami, a Discord bot run by youtsuhodev ("we"), handles and why.

## In short

Tangrami saves the settings that a server's administrators choose. If they turn on moderation, it also saves a record of each sanction. If they turn on logs, it posts what happens on the server in the channels they choose. If they turn on welcome and roles, it greets new members and gives the roles people choose. It does not read or save what messages say.

## Data Tangrami handles today

When Tangrami is in a server, Discord sends it basic information about that server, such as its ID, name, owner ID, channels and roles. Tangrami keeps this in memory while it runs, because it needs it to work. The information is gone when the bot stops.

Tangrami saves these settings in a database, for each server that sets it up:

- the server's ID
- which modules are turned on
- the choices made for each module, which can include the IDs of channels, roles or members

It uses them only to run the bot the way the server's administrators asked. They are kept while Tangrami is in the server, and deleted when it is removed. If the bot is offline at that moment, they may stay until you ask us to delete them, using the contact below.

### Moderation

Moderation is off until a server's administrators turn it on. When moderators warn, time out, kick or ban someone with Tangrami, it saves a case:

- the server's ID and the case number
- the IDs of the person sanctioned and of the moderator
- the type of sanction, the reason the moderator wrote, and the dates it started, ends or was lifted
- the IDs of the Discord messages that show the case and its proof

We use cases to show moderators a member's history and to end temporary bans on time. Moderators on that server can see them. Tangrami can also send the person a direct message with the sanction and its reason.

If a moderator adds a file as proof, Tangrami posts it in the channel the server chose for cases. We do not keep a copy: the file stays on Discord until that message is deleted. If Discord flags the file as explicit, gore or self-harm content, Tangrami deletes the message.

Cases are deleted automatically after one year. Each server can choose 90 days, 180 days, one year or two years instead. A temporary sanction still in force is kept until it ends. An administrator can erase a case earlier, which also deletes its messages, and all of a server's cases are deleted when Tangrami is removed from it, with the same limit as for settings above. Messages already posted on Discord stay there until someone deletes them.

While Tangrami is in a server, Discord tells it that messages were posted, by whom and when, but not what they say, unless a message mentions Tangrami. It keeps this in memory for a short time and does not save it. It uses it to check the proof it posted, to delete messages when a moderator asks, to name the author of a deleted message in the logs, and to greet new members.

AutoMod rules are saved by Discord, not by Tangrami.

### Logs

Logs are off until a server's administrators turn them on and choose the channels. Tangrami then posts there what happens on the server:

- moderation and settings changes, with the IDs of the people involved, the reason given, and the old and new values, such as a nickname or a channel name
- deleted, pinned and unpinned messages: the channel, the author if known, and who did it, but never what the message said
- who joins, leaves or changes voice channels, and when

Tangrami does not save logs in its database. They are Discord messages in the server's own channels: the people who can see those channels can read them, and they stay until someone deletes them.

### Welcome and roles

Welcome and roles are off until a server's administrators turn them on. Tangrami then uses this data, without saving it in its database:

- when someone joins, their ID, display name and avatar, to post a welcome message if the server chose a channel for it. Discord's own join message tells Tangrami that they arrived
- when someone uses a role panel, their ID and current roles, to show their choices and change their roles on Discord
- when an administrator limits an invite to certain accounts, the IDs of those accounts, which Tangrami sends to Discord to create the invite

Welcome messages and role panels are Discord messages in the server's own channels, and stay until someone deletes them. Roles, invites and onboarding questions are saved by Discord, not by Tangrami.

Tangrami's technical log records the bot's own name, the number of servers it is in and any connection errors. An error can include the IDs and the text of the request that failed, such as the reason for a sanction.

## What Tangrami does not do

- It does not sell or rent data, or share it with advertisers or data brokers.
- It does not use messages to train AI models.
- It does not ask for passwords or tokens.

## Who else is involved

Tangrami runs on Discord, which handles your data under the [Discord Privacy Policy](https://discord.com/privacy). We share data with others only if the law requires it.

## Future features

Some planned features, such as levels, will need to save more data. Before such a feature goes live, we will update this page to say what is saved, why, for how long and how to delete it.

## Your choices and rights

Removing Tangrami from a server stops it from receiving that server's information and deletes the server's settings, as described above. To ask for data to be corrected or deleted, use the contact below. Depending on where you live, you may have the right to ask for a copy of your data, or to have it corrected or deleted. You can also complain to your local data protection authority.

## Children

Tangrami is not meant for anyone below the minimum age for Discord in their country.

## Security

If we learn that data was accessed without permission, we will tell Discord and the people affected, as Discord's rules and the law require.

## Changes

The date at the top changes when we update this policy, and the page history shows every version.

## Contact

[Open an issue](https://github.com/youtsuhodev/tangrami-legal/issues) to ask a question or make a request. Issues are public, so leave out personal information. We will arrange a private way to continue if one is needed.

Tangrami is not made or endorsed by Discord Inc.
