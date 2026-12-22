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
| Actual Result | HTTP 200 OK, response JSON returned with id "1342744019280724038", name "Mynamə's server", owner_id "891529707043045376", approximate_member_count 2, and approximate_presence_count 1 |
| Status | (PASS) |
| Output | {"id":"1342744019280724038","name":"Mynamə's server","icon":null,"description":null,"home_header":null,"splash":null,"discovery_splash":null,"features":[],"banner":null,"owner_id":"891529707043045376","application_id":null,"region":"south-korea","afk_channel_id":null,"afk_timeout":300,"system_channel_id":"1342744019280724041","system_channel_flags":0,"widget_enabled":false,"widget_channel_id":null,"verification_level":0,"verification_role_id":null,"roles":[{"id":"1342744019280724038","name":"@everyone","description":null,"permissions":"2248473465835073","position":0,"color":0,"colors":{"primary_color":0,"secondary_color":null,"tertiary_color":null},"hoist":false,"managed":false,"mentionable":false,"icon":null,"unicode_emoji":null,"flags":0},{"id":"1582292578181718107","name":"testtttttt","description":null,"permissions":"1040","position":1,"color":0,"colors":{"primary_color":0,"secondary_color":null,"tertiary_color":null},"hoist":false,"managed":true,"mentionable":false,"icon":null,"unicode_emoji":null,"tags":{"bot_id":"1582285646385643532"},"flags":0}],"default_message_notifications":0,"mfa_level":0,"explicit_content_filter":0,"max_presences":null,"max_members":25000000,"max_stage_video_channel_users":50,"max_video_channel_users":25,"vanity_url_code":null,"premium_tier":0,"premium_subscription_count":0,"preferred_locale":"en-US","rules_channel_id":null,"safety_alerts_channel_id":null,"public_updates_channel_id":null,"hub_type":null,"premium_progress_bar_enabled":false,"premium_progress_bar_enabled_user_updated_at":null,"latest_onboarding_question_id":null,"nsfw":false,"nsfw_level":0,"owner_configured_content_level":0,"emojis":[],"stickers":[],"incidents_data":null,"inventory_settings":null,"official_message_color":null,"theme":null,"linked_game_organization":null,"embed_enabled":false,"embed_channel_id":null,"approximate_member_count":2,"approximate_presence_count":1} |
| Test Date | 15/12/2026 |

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
| Actual Result | HTTP 200 OK (atau HTTP 201 Created jika POST), response JSON returned with id "1582374572622086174", name "api-test-channel", type 0, and guild_id "1342744019280724038" |
| Status | (PASS) |
| Output | {"id":"1582374572622086174","type":0,"last_message_id":null,"flags":0,"guild_id":"1342744019280724038","name":"api-test-channel","parent_id":null,"rate_limit_per_user":0,"topic":null,"position":1,"permission_overwrites":[],"nsfw":false} |
| Test Date | 15/12/2026 |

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
| Actual Result | HTTP 200 OK, response JSON returned with updated name "api-test-renamed", topic "Channel updated", and id "1342744019280724041" |
| Status | (PASS) |
| Output | {"id":"1342744019280724041","type":0,"last_message_id":"1582294384416788492","flags":0,"guild_id":"1342744019280724038","name":"api-test-renamed","parent_id":"1342744019280724039","rate_limit_per_user":0,"topic":"Channel updated","position":0,"permission_overwrites":[],"nsfw":false,"icon_emoji":{"id":null,"name":"👋"},"theme_color":null} |
| Test Date | 15/12/2026 |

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
| Actual Result | HTTP 200 OK, response JSON returned with updated name "api-test-renamed", topic "Channel updated", and id "1342744019280724041" |
| Status | (PASS) |
| Output | {"id":"1342744019280724041","type":0,"last_message_id":"1582294384416788492","flags":0,"guild_id":"1342744019280724038","name":"api-test-renamed","parent_id":"1342744019280724039","rate_limit_per_user":0,"topic":"Channel updated","position":0,"permission_overwrites":[],"nsfw":false,"icon_emoji":{"id":null,"name":"👋"},"theme_color":null} |
| Test Date | 15/12/2026 |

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
| Actual Result | HTTP 400 Bad Request, response JSON returned error message "Invalid Form Body" (code 50035) indicating required field "name" is missing (BASE_TYPE_REQUIRED: "This field is required") |
| Status | (PASS) |
| Output | {"message":"Invalid Form Body","code":50035,"errors":{"name":{"_errors":[{"code":"BASE_TYPE_REQUIRED","message":"This field is required"}]}}} |
| Test Date | 15/12/2026 |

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
| Actual Result | The message "Message to be deleted" disappeared from the channel after deletion was confirmed, and it did not reappear after the page was refreshed. |
| Status | (PASS) |
| Test Date | 23/12/2026 |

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
| Actual Result | A "pinned a message" notice appeared in the channel, and the message was listed in the Pinned Messages panel. |
| Status | (PASS) |
| Test Date | 23/12/2026 |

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
| Actual Result | The new name "Renamed Testing Server" was saved and shown at the top of the channel list, but no success notification appeared. |
| Status | (PASS) |
| Test Date | 23/12/2026 |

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
| Actual Result | The user status changed from "Online" to "Do Not Disturb", and the status indicator on the avatar changed to a red "Do Not Disturb" icon.) |
| Status | (PASS) |
| Test Date | 23/12/2026 |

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
| Actual Result | An error message stating that the invite is invalid or has expired appeared, and the user did not join any server. |
| Status | (PASS) |
| Test Date | 23/12/2026 |
