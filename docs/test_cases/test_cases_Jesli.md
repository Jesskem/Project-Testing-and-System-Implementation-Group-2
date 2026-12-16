# Test Cases - Jesli

Aplikasi: Discord
Tools: Postman (API), Katalon Recorder (Interface)

---

# BAGIAN API (Postman)

## Test Case 1: Get Current Bot User - API Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-BE-01 |
| Test Scenario | Verify current bot user information |
| API Endpoint | /api/v10/users/@me |
| HTTP Method | GET |
| Preconditions | A valid Discord bot token is available |
| Test Steps | 1. Open Postman. 2. Set method to GET. 3. Enter the endpoint. 4. Add header Authorization: Bot {token}. 5. Send the request. |
| Expected Result | HTTP 200 OK, response JSON contains id, username, and bot = true |
| Actual Result | HTTP 200 OK. Response JSON successfully returned bot information, including bot ID and username. |
| Status | PASS |
| Output | {        "id": "1580429265214640130","username": "dc system testing","avatar": null,"discriminator": "9467","public_flags": 0,"flags": 0,"bot": true,"banner": null,"accent_color": null,"global_name": null,"avatar_decoration_data": null,"collectibles": null,"display_name_styles": null, "banner_color": null,"clan": null,"primary_guild": null,"mfa_enabled": false,"locale": "en-US","premium_type": 0,"email": null,"verified": true,"bio": "" }    |
| Testing Date | 09 Desember 2026  |
## Test Case 2: Get Bot Guilds - API Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-BE-02 |
| Test Scenario | Verify the list of servers the bot has joined |
| API Endpoint | /api/v10/users/@me/guilds |
| HTTP Method | GET |
| Preconditions | Valid bot token, bot already added to at least one server |
| Test Steps | 1. Open Postman. 2. Set method to GET. 3. Enter the endpoint. 4. Add Authorization header. 5. Send the request. |
| Expected Result | HTTP 200 OK, response is a JSON array of guilds |
| Actual Result | HTTP 200 OK. Response JSON successfully returned the list of Discord servers joined by the bot, including guild ID and server name (NOCTRA) |
| Status | PASS |
| Output | [ {"id": "1564595677189902346","name": "NOCTRA","icon": "6a190262d7d86378a698edd707a83933","banner": null,"owner": false,"permissions": "2248473465835073","features": ["SOUNDBOARD"]}]  |
| Testing Date | 09 Desember 2026 |

## Test Case 3: Send Message - API Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-BE-03 |
| Test Scenario | Verify the bot can send a message to a channel |
| API Endpoint | /api/v10/channels/{channel_id}/messages |
| HTTP Method | POST |
| Preconditions | Valid bot token, bot has Send Messages permission in the channel |
| Test Steps | 1. Open Postman. 2. Set method to POST. 3. Enter the endpoint with a valid channel_id. 4. Add Authorization header. 5. In Body (raw JSON) enter {"content": "Hello from system testing"}. 6. Send the request. |
| Expected Result | HTTP 200 OK, response contains the message id and the content sent, message appears in the channel |
| Actual Result | HTTP 200 OK. The API successfully returned the message details, including message ID and the correct message content. |
| Status | PASS |
| Output | {"type":0,"content":"Hello from Jesli - System Testing Discord!","mentions":[],"mention_roles":[],"attachments":[],"embeds":[],"timestamp":"2026-12-10T08:46:35.315000+00:00","edited_timestamp":null,"flags":0,"components":[],"id":"1580506002237948056","channel_id":"1564690258954551388","author":{"id":"1580429265214640130","username":"dc system testing","avatar":null,"discriminator":"9467","public_flags":0,"flags":0,"bot":true,"banner":null,"accent_color":null,"global_name":null,"avatar_decoration_data":null,"collectibles":null,"display_name_styles":null,"banner_color":null,"clan":null,"primary_guild":null},"pinned":false,"mention_everyone":false,"tts":false} |
| Testing Date | 10 Desember 2026 |

## Test Case 4: Delete Message - API Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-BE-04 |
| Test Scenario | Verify the bot can delete a message it sent |
| API Endpoint | /api/v10/channels/{channel_id}/messages/{message_id} |
| HTTP Method | DELETE |
| Preconditions | Valid bot token, message_id from Test Case 3 |
| Test Steps | 1. Open Postman. 2. Set method to DELETE. 3. Enter the endpoint with channel_id and message_id. 4. Add Authorization header. 5. Send the request. |
| Expected Result | HTTP 204 No Content, message disappears from the channel |
| Actual Result | HTTP 204 No Content. The Discord API successfully processed the message deletion request. |
| Status | PASS |
| Output |1.[] |
| Testing Date | 10 Desember 2026 |

## Test Case 5: Invalid Token - API Discord (Negative Test)

| Attribute | Description |
|---|---|
| Test Case ID | TC-BE-05 |
| Test Scenario | Verify the API rejects a request with an invalid token |
| API Endpoint | /api/v10/users/@me |
| HTTP Method | GET |
| Preconditions | None |
| Test Steps | 1. Open Postman. 2. Set method to GET. 3. Enter the endpoint. 4. Add header Authorization: Bot invalidtoken123. 5. Send the request. |
| Expected Result | HTTP 401 Unauthorized, response contains an authorization error message |
| Actual Result | HTTP 401 Unauthorized. The API returned the message 401: Unauthorized with error code 0 |
| Status | PASS |
| Output | {"message": "401: Unauthorized","code": 0} |
| Testing Date | 10 Desember 2026 |

---

# BAGIAN INTERFACE (Katalon Recorder, functional)

## Test Case 6: Login with Valid Account - FRONT END Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-FE-01 |
| Test Scenario | Verify the user can log in with a valid dummy account |
| Application | Discord (web) |
| Feature | Login |
| Test Type | Positive Testing |
| Preconditions | A registered dummy account exists |
| Test Steps | 1. Open discord.com/login. 2. Enter the email. 3. Enter the password. 4. Click Log In. 5. Wait for the main page to load. |
| Expected Result | User is redirected to the Discord main page  |
| Actual Result | User successfully logged in and accessed the Discord main page |
| Status | PASS |
| Testing Date | 13 Desember 2026 |

## Test Case 7: Login with Wrong Password - FRONT END Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-FE-02 |
| Test Scenario | Verify login is rejected with a wrong password |
| Application | Discord (web) |
| Feature | Login |
| Test Type | Negative Testing |
| Preconditions | A registered dummy account exists |
| Test Steps | 1. Open discord.com/login. 2. Enter the valid email. 3. Enter a wrong password. 4. Click Log In. |
| Expected Result | An error message appears (login or password is invalid), user stays on the login page |
| Actual Result | Login was rejected because of the incorrect password, and the user remained on the login page |
| Status | PASS |
| Testing Date | 13 Desember 2026 |

## Test Case 8: Send Message in a Channel - FRONT END Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-FE-03 |
| Test Scenario | Verify the user can send a text message in a channel |
| Application | Discord (web) |
| Feature | Messaging |
| Test Type | Positive Testing |
| Preconditions | User is logged in and has access to a text channel |
| Test Steps | 1. Open a text channel. 2. Click the message box. 3. Type "Test message system testing". 4. Press Enter. |
| Expected Result | The message appears in the channel with the user's name and timestamp |
| Actual Result | The message was successfully sent and displayed in the selected Discord text channel using Katalon Studio. |
| Status | PASS |
| Testing Date | 13 Desember 2026 |

## Test Case 9: Create a New Server - FRONT END Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-FE-04 |
| Test Scenario | Verify the user can create a new server |
| Application | Discord (web) |
| Feature | Server Management |
| Test Type | Positive Testing |
| Preconditions | User is logged in |
| Test Steps | 1. Click the "+" (Add a Server) button in the sidebar. 2. Choose "Create My Own". 3. Choose "For me and my friends". 4. Enter the server name "Testing Server". 5. Click Create. |
| Expected Result | The new server appears in the server list and opens with default channels |
| Actual Result | A new Discord server was successfully created and appeared in the server list |
| Status | PASS |
| Testing Date | 13 Desember 2026 |

## Test Case 10: Logout - FRONT END Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-FE-05 |
| Test Scenario | Verify the user can log out |
| Application | Discord (web) |
| Feature | Logout |
| Test Type | Positive Testing |
| Preconditions | User is logged in |
| Test Steps | 1. Click User Settings (gear icon). 2. Scroll to the bottom of the menu. 3. Click Log Out. 4. Confirm Log Out. |
| Expected Result | User is logged out and redirected to the login page |
| Actual Result | The user was successfully logged out and redirected to the Discord login page. |
| Status | PASS |
| Testing Date | 13 Desember 2026 |
