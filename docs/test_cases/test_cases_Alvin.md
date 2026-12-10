# Test Cases - Alvin

Aplikasi: Discord
Tools: Postman (API), Katalon Recorder (Interface)

---

# BAGIAN API (Postman)

## Test Case 1: Get Channel Information - API Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-BE-01 |
| Test Scenario | Verify channel information can be retrieved |
| API Endpoint | /api/v10/channels/{channel_id} |
| HTTP Method | GET |
| Preconditions | Valid bot token, bot has access to the channel |
| Test Steps | 1. Open Postman. 2. Set method to GET. 3. Enter the endpoint with a valid channel_id. 4. Add header Authorization: Bot {token}. 5. Send the request. |
| Expected Result | HTTP 200 OK, response JSON contains id, name, type, and guild_id matching the channel |
| Actual Result | (isi setelah test dijalankan) |
| Status | (PASS / FAIL) |

## Test Case 2: Get Channel Messages - API Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-BE-02 |
| Test Scenario | Verify recent messages in a channel can be retrieved |
| API Endpoint | /api/v10/channels/{channel_id}/messages?limit=5 |
| HTTP Method | GET |
| Preconditions | Valid bot token, bot has Read Message History permission, channel has at least one message |
| Test Steps | 1. Open Postman. 2. Set method to GET. 3. Enter the endpoint with channel_id and query limit=5. 4. Add Authorization header. 5. Send the request. |
| Expected Result | HTTP 200 OK, response is a JSON array with at most 5 message objects, each containing id, content, and author |
| Actual Result | (isi setelah test dijalankan) |
| Status | (PASS / FAIL) |

## Test Case 3: Edit Message - API Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-BE-03 |
| Test Scenario | Verify the bot can edit a message it sent |
| API Endpoint | /api/v10/channels/{channel_id}/messages/{message_id} |
| HTTP Method | PATCH |
| Preconditions | Valid bot token, a message sent by the bot already exists (message_id available) |
| Test Steps | 1. Open Postman. 2. Set method to PATCH. 3. Enter the endpoint with channel_id and message_id. 4. Add Authorization header. 5. In Body (raw JSON) enter {"content": "Message edited by system testing"}. 6. Send the request. |
| Expected Result | HTTP 200 OK, response content equals the new text and edited_timestamp is not null, message in the channel shows "(edited)" |
| Actual Result | (isi setelah test dijalankan) |
| Status | (PASS / FAIL) |

## Test Case 4: Add Reaction to Message - API Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-BE-04 |
| Test Scenario | Verify the bot can add a reaction to a message |
| API Endpoint | /api/v10/channels/{channel_id}/messages/{message_id}/reactions/{emoji}/@me |
| HTTP Method | PUT |
| Preconditions | Valid bot token, bot has Add Reactions permission, message_id available, emoji is URL-encoded (e.g. %F0%9F%91%8D for 👍) |
| Test Steps | 1. Open Postman. 2. Set method to PUT. 3. Enter the endpoint with channel_id, message_id, and encoded emoji. 4. Add Authorization header. 5. Send the request. |
| Expected Result | HTTP 204 No Content, the reaction appears on the message in the channel |
| Actual Result | (isi setelah test dijalankan) |
| Status | (PASS / FAIL) |

## Test Case 5: Send Empty Message - API Discord (Negative Test)

| Attribute | Description |
|---|---|
| Test Case ID | TC-BE-05 |
| Test Scenario | Verify the API rejects a message with empty content |
| API Endpoint | /api/v10/channels/{channel_id}/messages |
| HTTP Method | POST |
| Preconditions | Valid bot token, bot has Send Messages permission in the channel |
| Test Steps | 1. Open Postman. 2. Set method to POST. 3. Enter the endpoint with a valid channel_id. 4. Add Authorization header. 5. In Body (raw JSON) enter {"content": ""}. 6. Send the request. |
| Expected Result | HTTP 400 Bad Request, response contains an error message (cannot send an empty message), no message appears in the channel |
| Actual Result | (isi setelah test dijalankan) |
| Status | (PASS / FAIL) |

---

# BAGIAN INTERFACE (Katalon Recorder, functional)

## Test Case 6: Login with Empty Fields - FRONT END Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-FE-01 |
| Test Scenario | Verify login is rejected when email and password are empty |
| Application | Discord (web) |
| Feature | Login |
| Test Type | Negative Testing |
| Preconditions | Login page is accessible |
| Test Steps | 1. Open discord.com/login. 2. Leave the email field empty. 3. Leave the password field empty. 4. Click Log In. |
| Expected Result | A "This field is required" error appears under the fields, user stays on the login page |
| Actual Result | (isi setelah test dijalankan) |
| Status | (PASS / FAIL) |

## Test Case 7: Create a Text Channel - FRONT END Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-FE-02 |
| Test Scenario | Verify the user can create a new text channel in a server |
| Application | Discord (web) |
| Feature | Channel Management |
| Test Type | Positive Testing |
| Preconditions | User is logged in and owns a server (or has Manage Channels permission) |
| Test Steps | 1. Open the server. 2. Click the "+" beside the Text Channels category. 3. Choose "Text" as channel type. 4. Enter the channel name "testing-channel". 5. Click Create Channel. |
| Expected Result | The channel "testing-channel" appears under Text Channels and opens automatically |
| Actual Result | (isi setelah test dijalankan) |
| Status | (PASS / FAIL) |

## Test Case 8: Edit a Message - FRONT END Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-FE-03 |
| Test Scenario | Verify the user can edit a message they sent |
| Application | Discord (web) |
| Feature | Messaging |
| Test Type | Positive Testing |
| Preconditions | User is logged in and has sent a message in a text channel |
| Test Steps | 1. Open the text channel. 2. Hover over the user's own message. 3. Click the Edit (pencil) icon. 4. Replace the text with "Message edited by testing". 5. Press Enter. |
| Expected Result | The message text is updated and shows the "(edited)" label |
| Actual Result | (isi setelah test dijalankan) |
| Status | (PASS / FAIL) |

## Test Case 9: Delete a Message - FRONT END Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-FE-04 |
| Test Scenario | Verify the user can delete a message they sent |
| Application | Discord (web) |
| Feature | Messaging |
| Test Type | Positive Testing |
| Preconditions | User is logged in and has sent a message in a text channel |
| Test Steps | 1. Open the text channel. 2. Hover over the user's own message. 3. Click the "More" (three dots) icon. 4. Click Delete Message. 5. Confirm by clicking Delete. |
| Expected Result | The message disappears from the channel |
| Actual Result | (isi setelah test dijalankan) |
| Status | (PASS / FAIL) |

## Test Case 10: Search Message in a Channel - FRONT END Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-FE-05 |
| Test Scenario | Verify the user can search for a message using the search bar |
| Application | Discord (web) |
| Feature | Search |
| Test Type | Positive Testing |
| Preconditions | User is logged in and the channel contains a message with the keyword "testing" |
| Test Steps | 1. Open the server and text channel. 2. Click the search bar at the top right. 3. Type "testing". 4. Press Enter. |
| Expected Result | The search results panel shows messages containing the keyword "testing" |
| Actual Result | (isi setelah test dijalankan) |
| Status | (PASS / FAIL) |
