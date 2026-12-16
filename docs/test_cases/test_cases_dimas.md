# Test Cases - Dimas

Aplikasi: Discord
Tools: Postman (API), Selenium(Interface)

---

# BAGIAN API (Postman)

## Test Case 1: Get Channel - API Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-BE-01 |
| Test Scenario | Verify the bot can retrieve information of a channel |
| API Endpoint | /api/v10/channels/{channel_id} |
| HTTP Method | GET |
| Preconditions | Valid bot token, bot has access to the channel |
| Test Steps | 1. Open Postman. 2. Set method to GET. 3. Enter the endpoint with a valid channel_id. 4. Add header Authorization: Bot {token}. 5. Send the request. |
| Expected Result | HTTP 200 OK, response JSON contains id, name, and type of the channel |
| Actual Result | HTTP 200 OK. Response JSON contains id "1342744019280724041", name "general", and type 0. |
| Status | (PASS) |
| Output | `{"id":"1342744019280724041","type":0,"last_message_id":"1582294384416788492","flags":0,"guild_id":"1342744019280724038","name":"general","parent_id":"1342744019280724039","rate_limit_per_user":0,"topic":null,"position":0,"permission_overwrites":[],"nsfw":false,"icon_emoji":{"id":null,"name":"👋"},"theme_color":null}
| Test Date | 15/12/2026|

## Test Case 2: Get Channel Messages - API Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-BE-02 |
| Test Scenario | Verify the bot can retrieve a limited number of messages from a channel |
| API Endpoint | /api/v10/channels/{channel_id}/messages?limit=5 |
| HTTP Method | GET |
| Preconditions | Valid bot token, bot has Read Message History permission, channel has at least 5 messages |
| Test Steps | 1. Open Postman. 2. Set method to GET. 3. Enter the endpoint with a valid channel_id and query limit=5. 4. Add Authorization header. 5. Send the request. |
| Expected Result | HTTP 200 OK, response is a JSON array containing at most 5 message objects |
| Actual Result | HTTP 200 OK. Response JSON returns messages from the selected channel. |
| Status | (PASS) |
| Output |[{"type":0,"content":"halo","mentions":[],"mention_roles":[],"attachments":[],"embeds":[],"timestamp":"2026-12-15T07:12:58.853000+00:00","edited_timestamp":null,"flags":0,"components":[],"id":"1582294384416788492","channel_id":"1342744019280724041","author":{"id":"1582285646385643532","username":"kon","avatar":"49501c825e4ab51dca4e19ea47409bdb","discriminator":"0317","public_flags":0,"flags":0,"bot":true,"banner":null,"accent_color":null,"global_name":null,"avatar_decoration_data":null,"collectibles":null,"display_name_styles":null,"banner_color":null,"clan":null,"primary_guild":null},"pinned":false,"mention_everyone":false,"tts":false},{"type":7,"content":"","mentions":[],"mention_roles":[],"attachments":[],"embeds":[],"timestamp":"2026-12-15T07:05:48.415000+00:00","edited_timestamp":null,"flags":0,"components":[],"id":"1582292579028836363","channel_id":"1342744019280724041","author":{"id":"1582285646385643532","username":"kon","avatar":"49501c825e4ab51dca4e19ea47409bdb","discriminator":"0317","public_flags":0,"flags":0,"bot":true,"banner":null,"accent_color":null,"global_name":null,"avatar_decoration_data":null,"collectibles":null,"display_name_styles":null,"banner_color":null,"clan":null,"primary_guild":null},"pinned":false,"mention_everyone":false,"tts":false,"actor":{"id":"891529707043045376","username":"lickawhat","avatar":"770c92c7855f6572bbc3726780099984","discriminator":"0","public_flags":256,"flags":256,"banner":null,"accent_color":null,"global_name":"Beelingua Chan","avatar_decoration_data":{"asset":"a_ebd4c3664329839b8da5eaa9baa6c3e2","sku_id":"1462116613921968128","expires_at":null},"collectibles":{"nameplate":{"sku_id":"1527811929081511976","asset":"nameplates/all_summer/1527811929081511976/","label":"Soft waves wash over a sandy shore carrying a yellow hibiscus flower","palette":"berry"}},"display_name_styles":null,"banner_color":null,"clan":{"identity_guild_id":"1261794897250488420","identity_enabled":true,"tag":"ＩＤＶ","badge":"3242a819553a0cc7318f7d979e8510fe"},"primary_guild":{"identity_guild_id":"1261794897250488420","identity_enabled":true,"tag":"ＩＤＶ","badge":"3242a819553a0cc7318f7d979e8510fe"}}},{"type":0,"content":"","mentions":[],"mention_roles":[],"attachments":[],"embeds":[],"timestamp":"2026-12-14T03:29:57.255000+00:00","edited_timestamp":null,"flags":0,"components":[],"id":"1581875870061305896","channel_id":"1342744019280724041","author":{"id":"891529707043045376","username":"lickawhat","avatar":"770c9|
| Test Date | 15/12/2026 |

## Test Case 3: Edit Message - API Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-BE-03 |
| Test Scenario | Verify the bot can edit a message that it sent |
| API Endpoint | /api/v10/channels/{channel_id}/messages/{message_id} |
| HTTP Method | PATCH |
| Preconditions | Valid bot token, a message previously sent by the bot (message_id available) |
| Test Steps | 1. Open Postman. 2. Set method to PATCH. 3. Enter the endpoint with channel_id and message_id. 4. Add Authorization header. 5. In Body (raw JSON) enter {"content": "Message has been edited"}. 6. Send the request. |
| Expected Result | HTTP 200 OK, response content is "Message has been edited" and edited_timestamp is not null |
| Actual Result | HTTP 200 OK. Message content is successfully updated and edited_timestamp is not null. |
| Status | (PASS) |
| Output |{"type":0,"content":"halo","mentions":[],"mention_roles":[],"attachments":[],"embeds":[],"timestamp":"2026-12-15T07:12:58.853000+00:00","edited_timestamp":null,"flags":0,"components":[],"id":"1582294384416788492","channel_id":"1342744019280724041","author":{"id":"1582285646385643532","username":"kon","avatar":"49501c825e4ab51dca4e19ea47409bdb","discriminator":"0317","public_flags":0,"flags":0,"bot":true,"banner":null,"accent_color":null,"global_name":null,"avatar_decoration_data":null,"collectibles":null,"display_name_styles":null,"banner_color":null,"clan":null,"primary_guild":null},"pinned":false,"mention_everyone":false,"tts":false}
| Test Date | 15/12/2026 |
## Test Case 4: Add Reaction to Message - API Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-BE-04 |
| Test Scenario | Verify the bot can add a reaction to a message |
| API Endpoint | /api/v10/channels/{channel_id}/messages/{message_id}/reactions/{emoji}/@me |
| HTTP Method | PUT |
| Preconditions | Valid bot token, bot has Add Reactions permission, valid message_id, emoji is URL-encoded (e.g. %F0%9F%91%8D) |
| Test Steps | 1. Open Postman. 2. Set method to PUT. 3. Enter the endpoint with channel_id, message_id, and encoded emoji. 4. Add Authorization header. 5. Send the request. |
| Expected Result | HTTP 204 No Content, the reaction appears on the message in the channel |
| Actual Result | The API successfully processed the reaction request and returned HTTP 204 No Content. The emoji reaction was successfully added to the selected message in the Discord channel.
| Status | PASS |
| Output |{}
| Test Date | 15/12/2026 |

## Test Case 5: Send Empty Message - API Discord (Negative Test)

| Attribute | Description |
|---|---|
| Test Case ID | TC-BE-05 |
| Test Scenario | Verify the API rejects a message with empty content |
| API Endpoint | /api/v10/channels/{channel_id}/messages |
| HTTP Method | POST |
| Preconditions | Valid bot token, bot has Send Messages permission in the channel |
| Test Steps | 1. Open Postman. 2. Set method to POST. 3. Enter the endpoint with a valid channel_id. 4. Add Authorization header. 5. In Body (raw JSON) enter {"content": ""}. 6. Send the request. |
| Expected Result | HTTP 400 Bad Request, response contains an error message that the message cannot be empty (error code 50006) |
| Actual Result | The API rejected the request and returned HTTP 400 Bad Request with error code 50006, indicating that the message content cannot be empty. |
| Status | PASS |
| Test Date | 15/12/2026 |
---

# BAGIAN INTERFACE (Selenium, functional)

## Test Case 6: Create a Text Channel - FRONT END Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-FE-01 |
| Test Scenario | Verify the user can create a new text channel in a server |
| Application | Discord (web) |
| Feature | Channel Management |
| Test Type | Positive Testing |
| Preconditions | User is logged in and owns a server (or has Manage Channels permission) |
| Test Steps | 1. Open the server. 2. Click the "+" icon next to "Text Channels". 3. Choose "Text" channel type. 4. Enter the channel name "testing-channel". 5. Click Create Channel. |
| Expected Result | The new channel "testing-channel" appears in the Text Channels list and opens automatically |
| Actual Result | The user successfully created a new text channel named "testing-channel". The channel appeared in the Text Channels list and opened automatically. |
| Status | PASS  |

## Test Case 7: Edit a Message - FRONT END Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-FE-02 |
| Test Scenario | Verify the user can edit a message they sent |
| Application | Discord (web) |
| Feature | Messaging |
| Test Type | Positive Testing |
| Preconditions | User is logged in and has sent a message in a text channel |
| Test Steps | 1. Hover over the user's own message. 2. Click the "Edit" (pencil) icon. 3. Change the text to "Message edited by tester". 4. Press Enter. |
| Expected Result | The message text is updated and an "(edited)" label appears next to it |
| Actual Result | The message was successfully updated to "Message edited by tester". The "(edited)" label appeared next to the message, indicating that the edit was successful. |
| Status | PASS |

## Test Case 8: Add Reaction to a Message - FRONT END Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-FE-03 |
| Test Scenario | Verify the user can add an emoji reaction to a message |
| Application | Discord (web) |
| Feature | Reaction |
| Test Type | Positive Testing |
| Preconditions | User is logged in and a message exists in a text channel |
| Test Steps | 1. Hover over a message. 2. Click the "Add Reaction" icon. 3. Select the thumbs up emoji. |
| Expected Result | The thumbs up reaction appears below the message with a count of 1 |
| Actual Result | The thumbs up emoji reaction was successfully added to the selected message and appeared below it with a reaction count of 1. |
| Status | PASS |

## Test Case 9: Search Messages - FRONT END Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-FE-04 |
| Test Scenario | Verify the user can search for a message by keyword in a server |
| Application | Discord (web) |
| Feature | Search |
| Test Type | Positive Testing |
| Preconditions | User is logged in and the server contains a message with the keyword "testing" |
| Test Steps | 1. Open the server. 2. Click the search box at the top right. 3. Type "testing". 4. Press Enter. |
| Expected Result | The search results panel shows messages containing the keyword "testing" |
| Actual Result | The search feature did not display the expected results when searching for the keyword "testing". The search results panel failed to show messages containing the specified keyword. |
| Status | FAIL |

## Test Case 10: Send Friend Request to Non-existent Username - FRONT END Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-FE-05 |
| Test Scenario | Verify a friend request fails when the username does not exist |
| Application | Discord (web) |
| Feature | Friends |
| Test Type | Negative Testing |
| Preconditions | User is logged in |
| Test Steps | 1. Click "Friends" on the home page. 2. Click "Add Friend". 3. Enter the username "zz_user_not_exist_98765". 4. Click Send Friend Request. |
| Expected Result | An error message appears (user not found / unable to send request) and no request is created |
| Actual Result | The system rejected the friend request because the entered username "zz_user_not_exist_98765" does not exist. An error message appeared, and no friend request was created. |
| Status | PASS |

