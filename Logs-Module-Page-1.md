### Commands

1. `+logs enable` is a command which allows you to enable the logs module, you need to perform this command to start logging actions !

2. `+logs disable` is a command which allows you to disable the logs module.

3. `+logs edit` allows you to edit the logs channel (whether it's in single or multi mode)

Usage: `+logs edit multi moderation logs`
Note: Flaze doesn't take channels in #channel form, you need to specify the name without the # or you can specify the channel id.   
Examples:  
`+logs edit multi <moderation channel> <log channel>` - Moderation actions will be logged in the `<moderation channel>`
`+logs edit single <log channel>` - All actions will be logged in the same channel

4. `+logs info` can display your server's configuration, so you can see what channel is configured as "log" channel and in which mode the logs module is set !

5. `+logs` is a command you need to perform after you executed the `enable` command (see first point), it will allow you to configure the logs module.
Note: You just need to type this command and the bot will start asking you questions.

### Events