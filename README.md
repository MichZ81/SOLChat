# SOL Chat
Sol chat (fully named as simple online chat) - is simple chat for online communication

It's base conception is servers, could be created by user, who want to communitate with his friend, co-players or co-workers.

Typical user flow is:
1. User registering in chat (simple auth).
2. User see the dashboard of existed chats.
    2.1. Chats may be filtered by themes, targets (work, game, community, keywords, names and privacy);
    2.2. Chats may be ordered by aplhabet, create date;
3. User seeking the chat, he need and double click on it ton connect.
    3.1. If the chat is private, chat administrator need to grant this user to access chat or resect.
4. User can create his own chat.

The user who created the chat automatically becomes the chat administrator.

## Dashboard
### Group Chats
This dashboard consists from group chat cards, than may be ordered of filtered by some filter or search string.

User may select the chat he need or create it's own.

### Users
This dashboard get the list of users, could be filtered by search.

User may invite the user from list (if he online) to personal conversation.

## Simple uset chat
User may invite other user to personal conversation. It creates simple instance of chat for to users.

The invited user get the message (notification, that hi is invited to chat). He may apply the notification (and enter chat) of ignore or reject it.

Users in chat may be offline but it is not make them to leave chat.

They may write messages to each-other, answer them, delete own messages in chat.

Every user may leave this chat. If one of users leave chat, the chat destroying automatically and the message story automatically destroying.

User may create his own chat from dashboard and select the role (work, game, community) and access level (open or private).

## Opened group chat
Opened chat is free to access for every user online. It may consist of 2 or more users. If anyone leave chat, it's stay saved untill the admin close this group.

The admin may open group again. But the previous messages story is not accessible in newly opened group.

The admin can issue a warning to a user for following the chat rules, or a ban for regularly violating them. Ban can be temporare or permanent.

## Private group chat
It works as an open chat, but the administrator decides whether to grant access to the user.

Members of private group could not send the links to chat to other. Only admin can invite users. Only admin can approve user to communicate in private chat. User may ask admin to let him in by double clicking by chat card in dashboard.