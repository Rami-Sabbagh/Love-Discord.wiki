
## GATEWAY V6

| Feature | Supported | Args Verification | Rate Limit | Supported Since |
| :--- | :---: | :---: | :---: | ---: |
| JSON Payload | Yes | x | - | 2/21/2018 |
| ZLib Compression | x | - | - | - |
| ETF Payload | x | - | - | - |
| Resuming | Yes | - | x | 2/21/2018 |
| Sharding | x | - | - | - |
| Send Events | Yes | x | x | 2/21/2018 |
| Receive Events | Yes | - | - | 2/21/2018 |
| Client HeartBeat | Yes | x | - | 2/21/2018 |
| Gateway HeartBeat | x | - | - | - |

## REST V6

### Auditlog:

| Function  | Supported | Args Verification | Rate Limit | Supported Since |
| :--- | :---: | :---: | :---: | ---: |
| getGuildAuditLog | x | x | x | - |

### Channels:

| Function  | Supported | Args Verification | Rate Limit | Supported Since |
| :--- | :---: | :---: | :---: | ---: |
| getChannel | Yes | x | x | 2/21/2018 |
| modifyChannel | Yes | x | x | 2/21/2018 |
| deleteChannel | Yes | x | x | 2/21/2018 |
| getChannelMessages | Yes | x | x | 2/21/2018 |
| getChannelMessage | Yes | x | x | 2/21/2018 |
| createMessage | 50% | x | x | 2/21/2018 |
| createReaction | Yes | x | x | 2/21/2018 |
| deleteOwnReaction | Yes | x | x | 2/21/2018 |
| deleteUserReaction | Yes | x | x | 2/21/2018 |
| getReactions | Yes | x | x | 2/21/2018 |
| deleteAllReactions | Yes | x | x | 2/21/2018 |
| editMessage | x | x | x | - |
| deleteMessage | x | x | x | - |
| bulkDeleteMessages | x | x | x | - |
| editChannelPermissions | x | x | x | - |
| getChannelInvites | x | x | x | - |
| createChannelInvite | x | x | x | - |
| deleteChannelPermission | x | x | x | - |
| triggerTypingIndicator | Yes | x | x | 2/21/2018 |
| getPinnedMessages | x | x | x | - |
| addPinnedChannelMessage | x | x | x | - |
| deletePinnedChannelMessage | x | x | x | - |
| groupDMAddRecipient | x | x | x | - |
| groupDMRemoveRecipient | x | x | x | - |

### Emoji:

| Function  | Supported | Args Verification | Rate Limit | Supported Since |
| :--- | :---: | :---: | :---: | ---: |
| listGuildEmojis | x | x | x | - |
| getGuildEmoji | x | x | x | - |
| createGuildEmoji | x | x | x | - |
| modifyGuildEmoji | x | x | x | - |
| deleteGuildEmoji | x | x | x | - |

### Guilds:

xne

### Invites:

| Function  | Supported | Args Verification | Rate Limit | Supported Since |
| :--- | :---: | :---: | :---: | ---: |
| getInvite | x | x | x | - |
| deleteInvite | x | x | x | - |
| acceptInvite | x | x | x | - |

### Users:

| Function  | Supported | Args Verification | Rate Limit | Supported Since |
| :--- | :---: | :---: | :---: | ---: |
| getCurrentUser | Yes | x | x | 2/21/2018 |
| getUser | Yes | x | x | 2/21/2018 |
| modifyCurrentUser | Yes | x | x | 2/21/2018 |
| getCurrentUserGuilds | Yes | x | x | 2/21/2018 |
| leaveGuilds | Yes | x | x | 2/21/2018 |
| getUserDMs | Yes | x | x | 2/21/2018 |
| createDM | Yes | x | x | 2/21/2018 |
| createGroupDM | Yes | x | x | 2/21/2018 |
| getUserConnections | Yes | x | x | 2/21/2018 |

### Voice:

| Function  | Supported | Args Verification | Rate Limit | Supported Since |
| :--- | :---: | :---: | :---: | ---: |
| listVoiceRegions | x | x | x | - |

### Webhooks:

| Function  | Supported | Args Verification | Rate Limit | Supported Since |
| :--- | :---: | :---: | :---: | ---: |
| createWebhook | x | x | x | - |
| getChannelWebhooks | x | x | x | - |
| getGuildWebhooks | x | x | x | - |
| getWebhook | x | x | x | - |
| getWebhookWithToken | x | x | x | - |
| modifyWebhook | x | x | x | - |
| modifyWebhookWithToken | x | x | x | - |
| deleteWebhook | x | x | x | - |
| deleteWebhookWithToken | x | x | x | - |
| executeWebhook | x | x | x | - |
| executeSlackCompatibleWebhook | x | x | x | - |
| executeGithubCompatibleWebhook | x | x | x | - |
