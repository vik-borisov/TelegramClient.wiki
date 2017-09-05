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
| auth.logOut                   | [planned](../issues/15) |
| auth.sendInvites              | _not implemented_ |
| auth.resetAuthorizations      | [planned](../issues/15) |
| auth.exportAuthorization      | [planned](../issues/15) |
| auth.importAuthorization      | [planned](../issues/15) |
| auth.bindTempAuthKey          | [planned](../issues/15) |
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
| users.getUsers                | [planned](../issues/16) |
| users.getFullUser             | [planned](../issues/16) |
| photos.getUserPhotos          | [planned](../issues/16) |
| account.checkUsername         | [planned](../issues/16) |
| account.updateUsername        | [planned](../issues/16) |
| **Working with Contacts**      |                 |
| contacts.getStatuses          | [planned](../issues/17) |
| contacts.getContacts          | [implemented](#contactsgetcontacts) |
| contacts.importContacts       | [planned](../issues/17) |
| contacts.deleteContact        | [planned](../issues/17) |
| contacts.deleteContacts       | [planned](../issues/17) |
| **Working with the Black List**|                 |
| contacts.block                | _not implemented_ |
| contacts.unblock              | _not implemented_ |
| contacts.getBlocked           | _not implemented_ |
| **Working with Messages**      |                 |
| messages.sendMessage          | [implemented](#messagessendmessage) |
| messages.sendMedia            | [planned](../issues/18) |
| messages.setTyping            | [implemented](#messagessettyping) |
| messages.getMessages          | [planned](../issues/18) |
| messages.getDialogs           | [implemented](#messagesgetdialogs) |
| messages.getHistory           | [implemented](#messagesgethistory) |
| messages.search               | [implemented](#messagessearch) |
| messages.readHistory          | [planned](../issues/18) |
| messages.readMessageContents  | [planned](../issues/18) |
| messages.deleteHistory        | [planned](../issues/18) |
| messages.deleteMessages       | [planned](../issues/18) |
| messages.receivedMessages     | [planned](../issues/18) |
| messages.forwardMessage       | [planned](../issues/18) |
| messages.forwardMessages      | [planned](../issues/18) |
| messages.sendBroadcast        | [planned](../issues/18) |
| **Working with Chats**         |                 |
| messages.getChats             | implemented |
| messages.getFullChat          | implemented  |
| messages.editChatTitle        | implemented  |
| messages.editChatPhoto        | implemented  |
| messages.addChatUser          | implemented  |
| messages.deleteChatUser       | implemented  |
| messages.createChat           | implemented  |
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
`var isRegister = await client.AuthService.SendCodeRequestAsync(phoneNumber);`

## auth.sendCode
`var hash = await client.AuthService.SendCodeRequestAsync(NumberToAuthenticate);`

## auth.signUp 
`var user = await client.AuthService.SignUpAsync(phoneNumber, phoneCodeHash, code, firstName, lastName);`

`phoneCodeHash` SMS-message ID

`code` is valid numerical code from the SMS-message

## auth.signIn 
`var user = await client.AuthService.MakeAuthAsync(NumberToAuthenticate, hash, code);`

`hash` from [auth.sendCode](#authsendcode) method

`code` is valid numerical code from the SMS-message

# Working with Contacts
## contacts.getContacts 
`var contacts = await client.ContactsService.GetContactsAsync();`

# Working with Messages
## messages.sendMessage
`var update = await client.MessagesService.SendMessageAsync(targetUser, text);`

## messages.setTyping
`var contacts = await client.MessagesService.SendTypingAsync(targetUser);`

## messages.getDialogs
`var dialogs = await client.MessagesService.GetUserDialogsAsync(limit);`

## messages.getHistory
`var messages = await client.MessagesService.GetHistoryAsync(targetUser, file, offset, maxId, limit);`

## messages.search
`var results = await client.MessagesService.SearchUser(targetUser, query, limit);`

## messages.getChats
`var chats= await client.MessagesService.GetChatsAsync(chatIds);`

## messages.getFullChat
`var chatInfo = await client.MessagesService.GetFullChatAsync(chatId);`

## messages.editChatTitle
`var updates = await client.MessagesService.EditChatTitle(chatId, newTitle);`

## messages.editChatPhoto
`var updates = await client.MessagesService.EditChatPhoto(chatId, newPhoto);`

## messages.addChatUser
`var updates  = await client.MessagesService.AddChatUserAsync(chatId, user, limit);`

## messages.deleteChatUser
`var updates  = await client.MessagesService.DeleteChatUser(chatId, user);`

## messages.createChat
`var updates  = await client.MessagesService.CreateChatAsync(title, users);`

# Working with Updates
## updates.getState 
`var state = await client.GetCurrentState();`

## updates.getDifference
`var updates = await client.UpdatesService.GetUpdates(state);`

# Working with Files
## upload.getFile   
`var file = await client.UploadService.GetFile(location, filePartSize, offcet);`