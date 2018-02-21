
## GATEWAY V6

| Feature | Supported | Args Verification | Rate Limit | Supported Since |
| :--- | :---: | :---: | :---: | ---: |
| JSON Payload | Yes | No | - | 2/21/2018 |
| ZLib Compression | No | - | - | - |
| ETF Payload | No | - | - | - |
| Resuming | Yes | - | No | 2/21/2018 |
| Sharding | No | - | - | - |
| Send Events | Yes | No | No | 2/21/2018 |
| Receive Events | Yes | - | - | 2/21/2018 |
| Client HeartBeat | Yes | No | - | 2/21/2018 |
| Gateway HeartBeat | No | - | - | - |

## REST V6

### Auditlog:

| Function  | Supported | Args Verification | Rate Limit | Supported Since |
| :--- | :---: | :---: | :---: | ---: |
| getGuildAuditLog | No | No | No | - |

### Channels:

| Function  | Supported | Args Verification | Rate Limit | Supported Since |
| :--- | :---: | :---: | :---: | ---: |
| getChannel | Yes | No | No | 2/21/2018 |
| modifyChannel | Yes | No | No | 2/21/2018 |
| deleteChannel | Yes | No | No | 2/21/2018 |
| getChannelMessages | Yes | No | No | 2/21/2018 |
| getChannelMessage | Yes | No | No | 2/21/2018 |
| createMessage | 50% | No | No | 2/21/2018 |
| createReaction | Yes | No | No | 2/21/2018 |
| deleteOwnReaction | Yes | No | No | 2/21/2018 |
| deleteUserReaction | Yes | No | No | 2/21/2018 |
| getReactions | Yes | No | No | 2/21/2018 |
| deleteAllReactions | Yes | No | No | 2/21/2018 |
| editMessage | No | No | No | - |
| deleteMessage | No | No | No | - |
| bulkDeleteMessages | No | No | No | - |
| editChannelPermissions | No | No | No | - |
| getChannelInvites | No | No | No | - |
| createChannelInvite | No | No | No | - |
| deleteChannelPermission | No | No | No | - |
| triggerTypingIndicator | Yes | No | No | 2/21/2018 |
| getPinnedMessages | No | No | No | - |
| addPinnedChannelMessage | No | No | No | - |
| deletePinnedChannelMessage | No | No | No | - |
| groupDMAddRecipient | No | No | No | - |
| groupDMRemoveRecipient | No | No | No | - |

### Emoji:

| Function  | Supported | Args Verification | Rate Limit | Supported Since |
| :--- | :---: | :---: | :---: | ---: |
| listGuildEmojis | No | No | No | - |
| getGuildEmoji | No | No | No | - |
| createGuildEmoji | No | No | No | - |
| modifyGuildEmoji | No | No | No | - |
| deleteGuildEmoji | No | No | No | - |

### Guilds:

None

### Invites:

| Function  | Supported | Args Verification | Rate Limit | Supported Since |
| :--- | :---: | :---: | :---: | ---: |
| getInvite | No | No | No | - |
| deleteInvite | No | No | No | - |
| acceptInvite | No | No | No | - |

### Users:

| Function  | Supported | Args Verification | Rate Limit | Supported Since |
| :--- | :---: | :---: | :---: | ---: |
| getCurrentUser | Yes | No | No | 2/21/2018 |
| getUser | Yes | No | No | 2/21/2018 |
| modifyCurrentUser | Yes | No | No | 2/21/2018 |
| getCurrentUserGuilds | Yes | No | No | 2/21/2018 |
| leaveGuilds | Yes | No | No | 2/21/2018 |
| getUserDMs | Yes | No | No | 2/21/2018 |
| createDM | Yes | No | No | 2/21/2018 |
| createGroupDM | Yes | No | No | 2/21/2018 |
| getUserConnections | Yes | No | No | 2/21/2018 |

### Voice:

| Function  | Supported | Args Verification | Rate Limit | Supported Since |
| :--- | :---: | :---: | :---: | ---: |
| listVoiceRegions | No | No | No | - |

### Webhooks:

| Function  | Supported | Args Verification | Rate Limit | Supported Since |
| :--- | :---: | :---: | :---: | ---: |
| createWebhook | No | No | No | - |
| getChannelWebhooks | No | No | No | - |
| getGuildWebhooks | No | No | No | - |
| getWebhook | No | No | No | - |
| getWebhookWithToken | No | No | No | - |
| modifyWebhook | No | No | No | - |
| modifyWebhookWithToken | No | No | No | - |
| deleteWebhook | No | No | No | - |
| deleteWebhookWithToken | No | No | No | - |
| executeWebhook | No | No | No | - |
| executeSlackCompatibleWebhook | No | No | No | - |
| executeGithubCompatibleWebhook | No | No | No | - |
