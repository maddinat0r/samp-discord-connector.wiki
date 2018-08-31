[Home](Home) ▸ **Natives**

## [Channels](Natives-(Channels))
* [DCC_FindChannelByName](Natives-(Channels)#DCC_Channel:DCC_FindChannelByName)
* [DCC_FindChannelById](Natives-(Channels)#DCC_Channel:DCC_FindChannelById)
* [DCC_GetChannelId](Natives-(Channels)#DCC_GetChannelType)
* [DCC_GetChannelType](Natives-(Channels)#DCC_GetChannelType)
* [DCC_GetChannelGuild](Natives-(Channels)#DCC_GetChannelGuild)
* [DCC_GetChannelName](Natives-(Channels)#DCC_GetChannelName)
* [DCC_GetChannelTopic](Natives-(Channels)#DCC_GetChannelTopic)
* [DCC_SendChannelMessage](Natives-(Channels)#DCC_SendChannelMessage)

## [Users](Natives-(Users))
* [DCC_FindUserByName](Natives-(Users)#DCC_FindUserByName)
* [DCC_FindUserById](Natives-(Users)#DCC_FindUserById)
* [DCC_GetUserId](Natives-(Users)#DCC_GetUserId)
* [DCC_GetUserName](Natives-(Users)#DCC_GetUserName)
* [DCC_GetUserDiscriminator](Natives-(Users)#DCC_GetUserDiscriminator)
* [DCC_GetUserEmail](Natives-(Users)#DCC_GetUserEmail)
* [DCC_IsUserBot](Natives-(Users)#DCC_IsUserBot)
* [DCC_IsUserVerified](Natives-(Users)#DCC_IsUserVerified)

## [Roles](Natives-(Roles))
* [DCC_FindRoleById]#DCC_FindRoleById)
* [DCC_GetRoleId]#DCC_GetRoleId)
* [DCC_GetRoleName]#DCC_GetRoleName)
* [DCC_GetRoleColor]#DCC_GetRoleColor)
* [DCC_GetRoleColour]#DCC_GetRoleColour)
* [DCC_GetRolePermissions]#DCC_GetRolePermissions)
* [DCC_IsRoleHoist]#DCC_IsRoleHoist)
* [DCC_IsRoleMentionable]#DCC_IsRoleMentionable)

## [Guilds](Natives-(Guilds))
* [DCC_FindGuildByName](Natives-(Guilds)#DCC_FindGuildByName)
* [DCC_FindGuildById](Natives-(Guilds)#DCC_FindGuildById)
* DCC_GetGuildId(DCC_Guild:guild, dest[], max_size = sizeof dest);
* DCC_GetGuildName(DCC_Guild:guild, dest[], max_size = sizeof dest);
* DCC_GetGuildOwnerId(DCC_Guild:guild, dest[], max_size = sizeof dest);
* DCC_GetGuildRole(DCC_Guild:guild, offset, &DCC_Role:role);
* DCC_GetGuildRoleCount(DCC_Guild:guild, &count);
* DCC_GetGuildMember(DCC_Guild:guild, offset, &DCC_User:user);
* DCC_GetGuildMemberCount(DCC_Guild:guild, &count);
* DCC_GetGuildMemberNickname(DCC_Guild:guild, DCC_User:user, dest[], max_size = sizeof dest);
* DCC_GetGuildMemberRole(DCC_Guild:guild, DCC_User:user, offset, &DCC_Role:role);
* DCC_GetGuildMemberRoleCount(DCC_Guild:guild, DCC_User:user, &count);
* DCC_HasGuildMemberRole(DCC_Guild:guild, DCC_User:user, DCC_Role:role, &bool:has_role);
* DCC_GetGuildMemberStatus(DCC_Guild:guild, DCC_User:user, &DCC_UserPresenceStatus:status);
* DCC_GetGuildChannel(DCC_Guild:guild, offset, &DCC_Channel:channel);
* DCC_GetGuildChannelCount(DCC_Guild:guild, &count);