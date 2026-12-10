# Test Cases - Alvin

**Aplikasi:** Discord
**Tools:** Postman (API), Katalon Recorder (Interface)

---

# BAGIAN API (Postman)

## Test Case 1: Get Guild with Member Count - API Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-BE-01 |
| Test Scenario | Verify the bot can retrieve the details of a server along with its member count |
| API Endpoint | `/api/v10/guilds/{guild_id}?with_counts=true` |
| HTTP Method | GET |
| Preconditions | Valid bot token, bot is a member of the guild |
| Test Steps | 1. Open Postman.<br>2. Set method to GET.<br>3. Enter the endpoint with a valid guild_id and query with_counts=true.<br>4. Add header `Authorization: Bot {token}`.<br>5. Send the request. |
| Expected Result | HTTP 200 OK, response JSON contains id, name, owner_id, and approximate_member_count |
| Actual Result | (isi setelah test dijalankan) |
| Status | (PASS / FAIL) |

## Test Case 2: Create Guild Channel - API Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-BE-02 |
| Test Scenario | Verify the bot can create a new text channel in a server |
| API Endpoint | `/api/v10/guilds/{guild_id}/channels` |
| HTTP Method | POST |
| Preconditions | Valid bot token, bot has Manage Channels permission in the guild |
| Test Steps | 1. Open Postman.<br>2. Set method to POST.<br>3. Enter the endpoint with a valid guild_id.<br>4. Add Authorization header.<br>5. In Body (raw JSON) enter `{"name": "api-test-channel", "type": 0}`.<br>6. Send the request.<br>7. Save the returned channel id. |
| Expected Result | HTTP 201 Created, response contains the new channel id, name "api-test-channel", and type 0, channel appears in the server |
| Actual Result | (isi setelah test dijalankan) |
| Status | (PASS / FAIL) |

## Test Case 3: Modify Channel - API Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-BE-03 |
| Test Scenario | Verify the bot can rename a channel and set its topic |
| API Endpoint | `/api/v10/channels/{channel_id}` |
| HTTP Method | PATCH |
| Preconditions | Valid bot token, bot has Manage Channels permission, channel_id from Test Case 2 |
| Test Steps | 1. Open Postman.<br>2. Set method to PATCH.<br>3. Enter the endpoint with channel_id.<br>4. Add Authorization header.<br>5. In Body (raw JSON) enter `{"name": "api-test-renamed", "topic": "Channel updated via Postman"}`.<br>6. Send the request. |
| Expected Result | HTTP 200 OK, response name is "api-test-renamed" and topic is "Channel updated via Postman" |
| Actual Result | (isi setelah test dijalankan) |
| Status | (PASS / FAIL) |

## Test Case 4: Delete Channel - API Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-BE-04 |
| Test Scenario | Verify the bot can delete a channel it created |
| API Endpoint | `/api/v10/channels/{channel_id}` |
| HTTP Method | DELETE |
| Preconditions | Valid bot token, bot has Manage Channels permission, channel_id from Test Case 2 |
| Test Steps | 1. Open Postman.<br>2. Set method to DELETE.<br>3. Enter the endpoint with channel_id.<br>4. Add Authorization header.<br>5. Send the request. |
| Expected Result | HTTP 200 OK, response contains the deleted channel object, channel disappears from the server |
| Actual Result | (isi setelah test dijalankan) |
| Status | (PASS / FAIL) |

## Test Case 5: Create Channel Without Name - API Discord (Negative Test)

| Attribute | Description |
|---|---|
| Test Case ID | TC-BE-05 |
| Test Scenario | Verify the API rejects channel creation when the required name field is missing |
| API Endpoint | `/api/v10/guilds/{guild_id}/channels` |
| HTTP Method | POST |
| Preconditions | Valid bot token, bot has Manage Channels permission in the guild |
| Test Steps | 1. Open Postman.<br>2. Set method to POST.<br>3. Enter the endpoint with a valid guild_id.<br>4. Add Authorization header.<br>5. In Body (raw JSON) enter `{"type": 0}`.<br>6. Send the request. |
| Expected Result | HTTP 400 Bad Request, response contains error code 50035 (Invalid Form Body) stating that name is required, no channel is created |
| Actual Result | (isi setelah test dijalankan) |
| Status | (PASS / FAIL) |

---

# BAGIAN INTERFACE (Katalon Recorder, Functional)

## Test Case 6: Delete a Message - FRONT END Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-FE-01 |
| Test Scenario | Verify the user can delete a message they sent |
| Application | Discord (web) |
| Feature | Messaging |
| Test Type | Positive Testing |
| Preconditions | User is logged in and has sent a message "Message to be deleted" in a text channel |
| Test Steps | 1. Hover over the message "Message to be deleted".<br>2. Click the "More" (three dots) icon.<br>3. Click "Delete Message".<br>4. Click Delete in the confirmation dialog. |
| Expected Result | The message disappears from the channel and no longer appears after the page is refreshed |
| Actual Result | (isi setelah test dijalankan) |
| Status | (PASS / FAIL) |

## Test Case 7: Pin a Message - FRONT END Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-FE-02 |
| Test Scenario | Verify the user can pin a message in a channel |
| Application | Discord (web) |
| Feature | Pinned Messages |
| Test Type | Positive Testing |
| Preconditions | User is logged in, owns the server (or has Manage Messages permission), and a message exists in a text channel |
| Test Steps | 1. Hover over a message.<br>2. Click the "More" (three dots) icon.<br>3. Click "Pin Message".<br>4. Confirm the pin if a dialog appears.<br>5. Click the "Pinned Messages" icon in the channel header. |
| Expected Result | A "pinned a message" notice appears in the channel and the message is listed in the Pinned Messages panel |
| Actual Result | (isi setelah test dijalankan) |
| Status | (PASS / FAIL) |

## Test Case 8: Rename a Server - FRONT END Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-FE-03 |
| Test Scenario | Verify the server owner can change the server name in Server Settings |
| Application | Discord (web) |
| Feature | Server Settings |
| Test Type | Positive Testing |
| Preconditions | User is logged in and owns a server |
| Test Steps | 1. Click the server name at the top of the channel list.<br>2. Click "Server Settings".<br>3. In Overview, clear the Server Name field.<br>4. Type "Renamed Testing Server".<br>5. Click "Save Changes". |
| Expected Result | A success notification appears and the new name "Renamed Testing Server" is shown at the top of the channel list |
| Actual Result | (isi setelah test dijalankan) |
| Status | (PASS / FAIL) |

## Test Case 9: Change User Status to Do Not Disturb - FRONT END Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-FE-04 |
| Test Scenario | Verify the user can change their online status |
| Application | Discord (web) |
| Feature | User Status |
| Test Type | Positive Testing |
| Preconditions | User is logged in |
| Test Steps | 1. Click the user avatar at the bottom left.<br>2. Click the current status (Online) in the menu.<br>3. Select "Do Not Disturb". |
| Expected Result | The status indicator on the avatar changes to a red "Do Not Disturb" icon |
| Actual Result | (isi setelah test dijalankan) |
| Status | (PASS / FAIL) |

## Test Case 10: Join Server with Invalid Invite Link - FRONT END Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-FE-05 |
| Test Scenario | Verify joining a server fails when the invite link is invalid |
| Application | Discord (web) |
| Feature | Invite / Join Server |
| Test Type | Negative Testing |
| Preconditions | User is logged in |
| Test Steps | 1. Click the "+" (Add a Server) button in the sidebar.<br>2. Click "Join a Server".<br>3. Enter the invite link `https://discord.gg/invalidcode12345`.<br>4. Click Join Server. |
| Expected Result | An error message appears (invite is invalid or expired) and the user does not join any server |
| Actual Result | (isi setelah test dijalankan) |
| Status | (PASS / FAIL) |
