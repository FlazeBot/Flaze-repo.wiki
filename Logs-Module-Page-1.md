### Commands

#### 1. `+logs enable` is a command which allows you to enable the logs module, you need to perform this command to start logging actions !

#### 2. `+logs disable` is a command which allows you to disable the logs module.

#### 3. `+logs edit` allows you to edit the logs channel (whether it's in single or multi mode)
  
Example:  `+logs edit <mode> <channel 1> [channel 2]`  
 * **Warning**, the `logs edit` option has two `<mode>`, single and multi ! If you want to use `[channel 2]`, you need to specify `logs edit multi` !  
 * Other thing, Flaze doesn't take channels in [#channel](https://i.imgur.com/35FasFk.png) form, you need to specify the name without the # or you can specify the channel id.  
 * If you want to use `multi` mode, please take note that `<channel 1>` will be used as your moderation channel, all moderation actions will be logged in that channel.


#### 4. `+logs info` can display your server's configuration, so you can see what channel is configured as "log" channel and in which mode the logs module is set !

#### 5. `+logs` is a command you need to perform after you executed the `enable` command (see first point), it will allow you to configure the logs module.
Note: You just need to type this command and the bot will start asking you questions.

 * Flaze doesn't take channels in [#channel](https://i.imgur.com/35FasFk.png) form, you need to specify the name without the # or you can specify the channel id.  
 * If you want to use `multi` mode, please take note that `<channel 1>` will be used as your moderation channel, all moderation actions will be logged in that channel.
 * If you to change your logs configuration, please see [third point](https://github.com/FlazeBot/docs/wiki/Logs-Module-Page-1#3-logs-edit-allows-you-to-edit-the-logs-channel-whether-its-in-single-or-multi-mode) concerning `logs edit` command.

### Events

#### 1. `Message delete` 

#### 2. `Message edited`

#### 3. `Member updated`

 * `Name updated`

 * `Role updated`

#### 4. `Invite created`

#### 5. `Invite deleted`

#### 6. `Member banned`

Prend en charge les logs discord ainsi que les commande de Flaze

#### 7. `Member unbanned` 

Prend en charge les logs discord ainsi que les commande de Flaze

#### 8. `Role updated`

 * `Color changed`

 * `Hoist changed`

 * `Mentionnable`

 * `Permission changes`

#### 9. `Guild role created`

#### 10. `Guild role deleted`

#### 11. `Guild updated`

 * `Guild Region updated`

 * `Guild name changed`

 * `Guild icon changed`

 * `AFK Channel name changed`

 * `AFK Timeout changed`

 * `Description changed` - Bêta

 * `Verification level changed`

 * `Explicit content filter`

 * `Default notification changed`

 * `System channel`

 * `Join notifications`

 * `Premium Subscriptions`

#### 12. `Member joined`

#### 13. `Member leave`

#### 14. `Channel deleted`

#### 15. `Channel created`

#### 16. `Channel updated`

[Previous Page](https://github.com/FlazeBot/docs/wiki/Logs-Module-Main-Page) | [Next Page](https://github.com/FlazeBot/docs/wiki/Credits)