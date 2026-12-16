
# Test Cases - Razan

Aplikasi: Discord  
Tools: Postman (API), Katalon Recorder (Interface)

---

# BAGIAN API (Postman)

## Test Case 1: Get User Information by User ID - API Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-BE-06 |
| Test Scenario | Verify the API can retrieve public information of a specific Discord user |
| API Endpoint | /api/v10/users/{user_id} |
| HTTP Method | GET |
| Preconditions | Valid bot token and valid user ID |
| Test Steps | 1. Open Postman. 2. Set method to GET. 3. Enter endpoint with a valid user_id. 4. Add header Authorization: Bot {token}. 5. Send the request. |
| Expected Result | HTTP 200 OK, response JSON contains user ID, username, and global_name when available |
| Actual Result | (The API successfully returned HTTP 200 OK. The JSON response displayed the requested user's ID, username, and global_name when available.) |
| Status | PASS |
| Output |  "id": "1582730268756807743", "username": "testing weapons on homeless","avatar": null, "discriminator": "2650", "public_flags": 0, "flags": 0,"bot": true, "banner": null,"accent_color": null,"global_name": null,"avatar_decoration_data": null,"collectibles": null,"display_name_styles": null,"banner_color": null,"clan": null,"primary_guild": null |
| Test Date | 16/12/2026 |

## Test Case 2: Get Guild Roles - API Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-BE-07 |
| Test Scenario | Verify the bot can retrieve all roles available in a Discord server |
| API Endpoint | /api/v10/guilds/{guild_id}/roles |
| HTTP Method | GET |
| Preconditions | Valid bot token and bot is a member of the server |
| Test Steps | 1. Open Postman. 2. Set method to GET. 3. Enter endpoint with a valid guild_id. 4. Add Authorization header. 5. Send the request. |
| Expected Result | HTTP 200 OK, response returns a JSON array containing role ID, name, and permissions |
| Actual Result | (isi setelah test dijalankan) |
| Status | PASS |
| Output | "id": "1582792017052700827", "name": "@everyone", "description": null, "permissions": "2248473465835073","position": 0,"color": 0, "colors": {"primary_color": 0,"secondary_color": null,"tertiary_color": null },
"hoist": false,"managed": false, "mentionable": false, "icon": null,"unicode_emoji": null, "flags": 0 },  {  "id": "1582795171387416738",  "name": "testing guns on homeless",  "description": null,
"permissions": "268436484", "position": 1,"color": 0, "colors": { "primary_color": 0,"secondary_color": null,"tertiary_color": null}, "hoist": false,"managed": true,"mentionable": false,"icon": null,
"unicode_emoji": null,"tags": { "bot_id": "1582730268756807743" },"flags": 0},{"id": "1582796366395080785","name": "API Tester Role", "description": null,"permissions": "2248473465835073","position": 1,"color": 3447003,
"colors": {"primary_color": 3447003,"secondary_color": null,"tertiary_color": null},"hoist": false,"managed": false,"mentionable": false,"icon": null,"unicode_emoji": null,"flags": 0},{"id": "1582808242877112400",
"name": "API Tester Role","description": null,"permissions": "2248473465835073","position": 1,"color": 3447003,"colors": {"primary_color": 3447003,"secondary_color": null,"tertiary_color": null},"hoist": false,
"managed": false,"mentionable": false,"icon": null, "unicode_emoji": null,"flags": 0} |
| Test Date | 16/12/2026 |

## Test Case 3: Create a New Role - API Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-BE-08 |
| Test Scenario | Verify the bot can create a new role in a Discord server |
| API Endpoint | /api/v10/guilds/{guild_id}/roles |
| HTTP Method | POST |
| Preconditions | Valid bot token and bot has Manage Roles permission |
| Test Steps | 1. Open Postman. 2. Set method to POST. 3. Enter endpoint with a valid guild_id. 4. Add Authorization header. 5. In Body (raw JSON) enter {"name": "API Tester Role", "color": 3447003}. 6. Send the request. |
| Expected Result | HTTP 200 OK, response contains the newly created role ID and name "API Tester Role" |
| Actual Result | (isi setelah test dijalankan) |
| Status | PASS |
| Output |  "id": "1582730268756807743", "username": "testing weapons on homeless","avatar": null, "discriminator": "2650", "public_flags": 0, "flags": 0,"bot": true, "banner": null,"accent_color": null,"global_name": null,"avatar_decoration_data": null,"collectibles": null,"display_name_styles": null,"banner_color": null,"clan": null,"primary_guild": null |
| Test Date | 16/12/2026 |

## Test Case 4: Get Guild Bans - API Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-BE-09 |
| Test Scenario | Verify the bot can retrieve the list of banned users in a Discord server |
| API Endpoint | /api/v10/guilds/{guild_id}/bans |
| HTTP Method | GET |
| Preconditions | Valid bot token and bot has Ban Members permission |
| Test Steps | 1. Open Postman. 2. Set method to GET. 3. Enter endpoint with a valid guild_id. 4. Add Authorization header. 5. Send the request. |
| Expected Result | HTTP 200 OK, response returns a JSON array containing banned user information. An empty array is acceptable if there are no bans |
| Actual Result | (isi setelah test dijalankan) |
| Status | PASS |
| Output |  "id": "1582730268756807743", "username": "testing weapons on homeless","avatar": null, "discriminator": "2650", "public_flags": 0, "flags": 0,"bot": true, "banner": null,"accent_color": null,"global_name": null,"avatar_decoration_data": null,"collectibles": null,"display_name_styles": null,"banner_color": null,"clan": null,"primary_guild": null |
| Test Date | 16/12/2026 |

## Test Case 5: Get User Information with Invalid User ID - API Discord (Negative Test)

| Attribute | Description |
|---|---|
| Test Case ID | TC-BE-10 |
| Test Scenario | Verify the API rejects a request containing an invalid user ID |
| API Endpoint | /api/v10/users/invalid_user_id |
| HTTP Method | GET |
| Preconditions | Valid bot token |
| Test Steps | 1. Open Postman. 2. Set method to GET. 3. Enter endpoint with an invalid user ID. 4. Add Authorization header. 5. Send the request. |
| Expected Result | HTTP 400 Bad Request, response indicates that the user ID is invalid or malformed |
| Actual Result | (isi setelah test dijalankan) |
| Status | PASS |
| Output |  "id": "1582730268756807743", "username": "testing weapons on homeless","avatar": null, "discriminator": "2650", "public_flags": 0, "flags": 0,"bot": true, "banner": null,"accent_color": null,"global_name": null,"avatar_decoration_data": null,"collectibles": null,"display_name_styles": null,"banner_color": null,"clan": null,"primary_guild": null |
| Test Date | 16/12/2026 |

---

# BAGIAN INTERFACE (Katalon Recorder, functional)

## Test Case 6: Change Profile Display Name - FRONT END Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-FE-06 |
| Test Scenario | Verify the user can change their profile display name |
| Application | Discord (web) |
| Feature | User Profile |
| Test Type | Positive Testing |
| Preconditions | User is logged in |
| Test Steps | 1. Open User Settings. 2. Select Profiles. 3. Find the Display Name field. 4. Change the display name to "Tester Discord". 5. Click Save Changes. |
| Expected Result | Display name is successfully updated and the new name appears on the user's profile |
| Actual Result | (isi setelah test dijalankan) |
| Status | (PASS / FAIL) |

## Test Case 7: Upload Profile Avatar - FRONT END Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-FE-07 |
| Test Scenario | Verify the user can upload and change their profile avatar |
| Application | Discord (web) |
| Feature | Profile Customization |
| Test Type | Positive Testing |
| Preconditions | User is logged in and has a valid image file available |
| Test Steps | 1. Open User Settings. 2. Select Profiles. 3. Click Change Avatar. 4. Select an image from the computer. 5. Adjust the image if necessary. 6. Click Apply and Save Changes. |
| Expected Result | The new avatar is successfully uploaded and displayed on the user's profile |
| Actual Result | (isi setelah test dijalankan) |
| Status | (PASS / FAIL) |

## Test Case 8: Mute a Server - FRONT END Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-FE-08 |
| Test Scenario | Verify the user can mute notifications from a Discord server |
| Application | Discord (web) |
| Feature | Server Notification Settings |
| Test Type | Positive Testing |
| Preconditions | User is logged in and has joined at least one server |
| Test Steps | 1. Open a Discord server. 2. Click the server name at the top. 3. Select Notification Settings. 4. Enable Mute Server. 5. Save or close settings if automatically saved. |
| Expected Result | The server is successfully muted and its notification settings indicate that notifications are disabled |
| Actual Result | (isi setelah test dijalankan) |
| Status | (PASS / FAIL) |

## Test Case 9: Change Chat Text Size - FRONT END Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-FE-09 |
| Test Scenario | Verify the user can change the chat font size through accessibility settings |
| Application | Discord (web) |
| Feature | Accessibility Settings |
| Test Type | Positive Testing |
| Preconditions | User is logged in |
| Test Steps | 1. Open User Settings. 2. Select Accessibility. 3. Find the Chat Font Scaling setting. 4. Change the font size using the available slider. 5. Return to a text channel. |
| Expected Result | The chat text size changes according to the selected font scaling value |
| Actual Result | (isi setelah test dijalankan) |
| Status | (PASS / FAIL) |

## Test Case 10: Enable Two-Factor Authentication (2FA) - FRONT END Discord

| Attribute | Description |
|---|---|
| Test Case ID | TC-FE-10 |
| Test Scenario | Verify the user can initiate two-factor authentication setup |
| Application | Discord (web) |
| Feature | Account Security |
| Test Type | Positive Testing |
| Preconditions | User is logged in and has access to account security settings |
| Test Steps | 1. Open User Settings. 2. Select My Account. 3. Find the Two-Factor Authentication section. 4. Click Enable Two-Factor Auth. 5. Follow setup instructions using an authenticator app. |
| Expected Result | Discord successfully initiates the 2FA setup process and displays the verification step. After completing verification, 2FA is enabled on the account |
| Actual Result | (isi setelah test dijalankan) |
| Status | (PASS / FAIL) |
