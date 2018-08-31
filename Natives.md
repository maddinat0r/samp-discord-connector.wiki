[Home](Home) ▸ **Natives**

## [Channels](Natives-(Channels))
* [DCC_Channel:DCC_FindChannelByName](Natives-(Channels)#DCC_Channel:DCC_FindChannelByName)
* [DCC_Channel:DCC_FindChannelById](Natives-(Channels)#DCC_Channel:DCC_FindChannelById)

* [DCC_GetChannelId](Natives-(Channels)#DCC_GetChannelType)
* [DCC_GetChannelType](Natives-(Channels)#DCC_GetChannelType)
* [DCC_GetChannelGuild](Natives-(Channels)#DCC_GetChannelGuild)
* [DCC_GetChannelName](Natives-(Channels)#DCC_GetChannelName)
* [DCC_GetChannelTopic](Natives-(Channels)#DCC_GetChannelTopic)

* [DCC_SendChannelMessage](Natives-(Channels)#DCC_SendChannelMessage)

## [Users](Natives-(Users))
* DCC_User:DCC_FindUserByName(const user_name[], const user_discriminator[]);
* DCC_User:DCC_FindUserById(const user_id[]);

* DCC_GetUserId(DCC_User:user, dest[], max_size = sizeof dest);
* DCC_GetUserName(DCC_User:user, dest[], max_size = sizeof dest);
* DCC_GetUserDiscriminator(DCC_User:user, dest[], max_size = sizeof dest);
* DCC_GetUserEmail(DCC_User:user, dest[], max_size = sizeof dest);
* DCC_IsUserBot(DCC_User:user, &bool:is_bot);
* DCC_IsUserVerified(DCC_User:user, &bool:is_verified);

## [Roles](Natives-(Roles))
* DCC_Role:DCC_FindRoleById(const role_id[]);

* DCC_GetRoleId(DCC_Role:role, dest[], max_size = sizeof dest);
* DCC_GetRoleName(DCC_Role:role, dest[], max_size = sizeof dest);
* DCC_GetRoleColor(DCC_Role:role, &color);
stock DCC_GetRoleColour(DCC_Role:role, &colour) // for our British mates
	return DCC_GetRoleColor(role, colour);
* DCC_GetRolePermissions(DCC_Role:role, &perm_high, &perm_low); // 64 bit integer
* DCC_IsRoleHoist(DCC_Role:role, &bool:is_hoist);
* DCC_IsRoleMentionable(DCC_Role:role, &bool:is_mentionable);

## [Guilds](Natives-(Guilds))
* DCC_Guild:DCC_FindGuildByName(const guild_name[]);
* DCC_Guild:DCC_FindGuildById(const guild_id[]);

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