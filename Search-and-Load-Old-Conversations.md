# Search and Load Old Conversations

From version 2.0.93, you can:

* search your old conversations

* load your old conversations and continue an old chat

![search_chat_records_0](https://github.com/eliranwong/letmedoit/assets/25262722/f2fb9c1c-d239-4723-b9ff-65634863d96f)

# Use Case Examples

For examples,

* research a topic with LetMeDoIt one day and continue it few days later by loading its conversations

* to search and follow up what were discussed in customer service

# Enable Plugin "search chat records"

This feature is offered via plugin "[search chat records](https://github.com/eliranwong/letmedoit/blob/main/package/letmedoit/plugins/search%20chat%20records.py)".  Therefore, you need to make sure this plugin is enabled to use this feature.

Read https://github.com/eliranwong/letmedoit/wiki/Plugins-%E2%80%90-Overview#enable--disable-individual-plugins

# Demo

1. Start a conversation.

![search_chat_records_1](https://github.com/eliranwong/letmedoit/assets/25262722/ede4870f-8bbf-4a11-92fc-1b4f7a34d84a)

2. Save the conversation

Each conversation is automatically saved when you start a new chat (by pressing "ctrl+n" or entering ".new") or exit the app properly (by pressing "ctrl+q" or entering ".exit").

Alternately, you can manually save the conversation (use action menu or entering ".save").

3. Search the saved chat records

![search_chat_records_2](https://github.com/eliranwong/letmedoit/assets/25262722/aef77f89-da32-47e6-b12f-7fa684fd77e4)

4. Load an old chat with a chat ID

![search_chat_records_3](https://github.com/eliranwong/letmedoit/assets/25262722/181ca402-eaeb-4ab1-8955-3d093f076a87)

# Storage Directory

Where does Saved Conversations Locate?

Depends on your configuration about "storage directory", it is saved in "\~/letmedoit/chats" by default, where "\~" denotes home directory.

Remarks: You can change your "storage directory" via LetMeDoIt Action Menu, read https://github.com/eliranwong/letmedoit/wiki/Action-Menu

# Launch LetMeDoIt AI and Lord Saved Chat Records

You can launch LetMeDoIt AI and load a specific saved conversations via cli options

e.g. launch LetMeDoIt AI and load previous saved chat records with ID "2024-01-21_00_08_37"

> letmedoit -l 2024-01-21_00_08_37

e.g. launch LetMeDoIt AI and load previous saved chat records with a file path

> letmedoit -l /home/username/letmedoit/chats/2024-01/2024-01-21_00_08_37.txt

The option '-l' work only if plugin 'search chat records' is enabled.

Remarks: Chat ID is the filename of the chat records saved in the storage directory.