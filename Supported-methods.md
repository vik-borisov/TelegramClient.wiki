### Editing is in progress.

The description of the methods is on the official [page](https://core.telegram.org/methods) of the Telegrams

| Method                        | Status          |
| ------------------------------|:---------------:|
| **Registration / Authorization** |                 |
| auth.checkPhone               | [implemented](#authcheckphone) |
| auth.sendCode                 | [implemented](#authsendcode) | 
| auth.sendSms                  | _not implemented_ |
| auth.sendCall                 | _not implemented_ |
| auth.signUp                   | [implemented](#authsignup) |
| auth.signIn                   | [implemented](#authsignin) |
| auth.logOut                   | [planned](../../issues/15) |
| auth.sendInvites              | _not implemented_ |
| auth.resetAuthorizations      | [planned](../../issues/15) |
| auth.exportAuthorization      | [planned](../../issues/15) |
| auth.importAuthorization      | [planned](../../issues/15) |
| auth.bindTempAuthKey          | [planned](../../issues/15) |
| **Working with Notifications. Settings**|        |
| account.registerDevice        | _not implemented_ |
| account.unregisterDevice      | _not implemented_ |
| account.updateNotifySettings  | _not implemented_ |
| account.getNotifySettings     | _not implemented_ |
| account.resetNotifySettings   | _not implemented_ |
| account.updateProfile         | _not implemented_ |
| account.updateStatus          | _not implemented_ |
| account.uploadProfilePhoto    | _not implemented_ |
| account.updateProfilePhoto    | _not implemented_ |
| account.getWallPapers         | _not implemented_ |
| **Working with Users**         |                 |
| users.getUsers                | _not implemented_ |
| users.getFullUser             | _not implemented_ |
| photos.getUserPhotos          | _not implemented_ |
| account.checkUsername         | _not implemented_ |
| account.updateUsername        | _not implemented_ |
| **Working with Contacts**      |                 |
| contacts.getStatuses          | _not implemented_ |
| contacts.getContacts          | [implemented](#contactsgetcontacts) |
| contacts.importContacts       | _not implemented_ |
| contacts.deleteContact        | _not implemented_ |
| contacts.deleteContacts       | _not implemented_ |
| **Working with the Black List**|                 |
| contacts.block                | _not implemented_ |
| contacts.unblock              | _not implemented_ |
| contacts.getBlocked           | _not implemented_ |
| **Working with Messages**      |                 |
| messages.sendMessage          | _not implemented_ |
| messages.sendMedia            | _not implemented_ |
| messages.setTyping            | [implemented](#messagessettyping) |
| messages.getMessages          | _not implemented_ |
| messages.getDialogs           | [implemented](#messagesgetdialogs) |
| messages.getHistory           | [implemented](#messagesgethistory) |
| messages.search               | [implemented](#messagessearch) |
| messages.readHistory          | _not implemented_ |
| messages.readMessageContents  | _not implemented_ |
| messages.deleteHistory        | _not implemented_ |
| messages.deleteMessages       | _not implemented_ |
| messages.receivedMessages     | _not implemented_ |
| messages.forwardMessage       | _not implemented_ |
| messages.forwardMessages      | _not implemented_ |
| messages.sendBroadcast        | _not implemented_ |
| **Working with Chats**         |                 |
| messages.getChats             | _not implemented_ |
| messages.getFullChat          | _not implemented_ |
| messages.editChatTitle        | _not implemented_ |
| messages.editChatPhoto        | _not implemented_ |
| messages.addChatUser          | _not implemented_ |
| messages.deleteChatUser       | _not implemented_ |
| messages.createChat           | _not implemented_ |
| **Working with Secret Chats**  |                 |
| messages.getDhConfig          | _not implemented_ |
| messages.requestEncryption    | _not implemented_ |
| messages.acceptEncryption     | _not implemented_ |
| messages.discardEncryption    | _not implemented_ |
| messages.setEncryptedTyping   | _not implemented_ |
| messages.readEncryptedHistory | _not implemented_ |
| messages.sendEncrypted        | _not implemented_ |
| messages.sendEncryptedFile    | _not implemented_ |
| messages.sendEncryptedService | _not implemented_ |
| messages.receivedQueue        | _not implemented_ |
| **Working with Geochats**      |                 |
| geochats.getLocated           | _not implemented_ |
| geochats.getRecents           | _not implemented_ |
| geochats.checkin              | _not implemented_ |
| geochats.getFullChat          | _not implemented_ |
| geochats.editChatTitle        | _not implemented_ |
| geochats.editChatPhoto        | _not implemented_ |
| geochats.search               | _not implemented_ |
| geochats.getHistory           | _not implemented_ |
| geochats.setTyping            | _not implemented_ |
| geochats.sendMessage          | _not implemented_ |
| geochats.sendMedia            | _not implemented_ |
| geochats.createGeoChat        | _not implemented_ |
| **Working with Updates**       |                 |
| updates.getState              | [implemented](#updatesgetstate) |
| updates.getDifference         | [implemented](#updatesgetdifference) |
| **Working with Files**         |                 |
| upload.saveFilePart           | _not implemented_ |
| upload.saveBigFilePart        | _not implemented_ |
| upload.getFile                | [implemented](#uploadgetfile) |
| **Miscellaneous**              |                 |
| help.getConfig                | _not implemented_ |
| help.getSupport               | _not implemented_ |
| help.getNearestDc             | _not implemented_ |
| help.getAppUpdate             | _not implemented_ |
| help.getInviteText            | _not implemented_ |

***

# Registration / Authorization
## auth.checkPhone
`var isRegister = await client.SendCodeRequestAsync(phoneNumber);`

## auth.sendCode
`var hash = await client.SendCodeRequestAsync(NumberToAuthenticate);`

## auth.signUp 
`var user = await client.SignUpAsync(phoneNumber, phoneCodeHash, code, firstName, lastName);`

`phoneCodeHash` SMS-message ID

`code` is valid numerical code from the SMS-message

## auth.signIn 
`var user = await client.MakeAuthAsync(NumberToAuthenticate, hash, code);`

`hash` from [auth.sendCode](#authsendcode) method

`code` is valid numerical code from the SMS-message

# Working with Contacts
## contacts.getContacts 
`var contacts = await client.GetContactsAsync();`

# Working with Messages
## messages.setTyping
`var contacts = await client.SendTypingAsync(targetUser);`

## messages.getDialogs
`var dialogs = await client.GetUserDialogsAsync(limit);`

## messages.getHistory
`var messages = await client.GetHistoryAsync(targetUser, file, offset, maxId, limit);`

## messages.search
`var results = await client.SearchUser(targetUser, query, limit);`

# Working with Updates
## updates.getState 
`var state = await client.GetCurrentState();`

## updates.getDifference
`var updates = await client.GetUpdates(state);`

# Working with Files
## upload.getFile   
`var file = await client.GetFile(location, filePartSize, offcet);`