# Test Results - Jessley

## 1. Testing Information

| Attribute | Description |
|---|---|
| Project | Discord System Testing |
| Team | Group 2 |
| Tester | Jessley |
| Application | Discord |
| API Testing Tool | Postman |
| Frontend Testing Tool | Katalon Studio |

## 2. API Testing Results

| Test Case ID | Test Scenario | Expected HTTP Status | Actual HTTP Status | Testing Date | Result |
|---|---|---|---|---|---|
| TC-BE-01 | Get Current Bot User | 200 OK | 200 OK | 09 December 2026 | PASS |
| TC-BE-02 | Get Bot Guilds | 200 OK | 200 OK | 09 December 2026 | PASS |
| TC-BE-03 | Send Message | 200 OK | 200 OK | 10 December 2026 | PASS |
| TC-BE-04 | Delete Message | 204 No Content | 204 No Content | 10 December 2026 | PASS |
| TC-BE-05 | Invalid Token | 401 Unauthorized | 401 Unauthorized | 10 December 2026 | PASS |

## 3. Frontend Testing Results

| Test Case ID | Test Scenario | Expected Result | Actual Result | Testing Date | Result |
|---|---|---|---|---|---|
| TC-FE-01 | Login with Valid Account | User successfully logs in | User successfully accessed the Discord main page | 13 December 2026 | PASS |
| TC-FE-02 | Login with Wrong Password | Login is rejected | Login was rejected and user remained on login page | 13 December 2026 | PASS |
| TC-FE-03 | Send Message in a Channel | Message appears in the channel | Message was successfully sent and displayed | 13 December 2026 | PASS |
| TC-FE-04 | Create a New Server | New server appears in the server list | New Discord server was successfully created | 13 December 2026 | PASS |
| TC-FE-05 | Logout | User is redirected to login page | User was successfully logged out | 13 December 2026 | PASS |

## 4. Overall Testing Summary

| Testing Category | Total Test Cases | Passed | Failed |
|---|---:|---:|---:|
| API Testing | 5 | 5 | 0 |
| Frontend Testing | 5 | 5 | 0 |
| **Total** | **10** | **10** | **0** |

## 5. Conclusion

All 10 assigned test cases were successfully executed.

API testing using Postman verified Discord bot information retrieval, guild retrieval, message creation, message deletion, and invalid token handling.

Frontend testing using Katalon Studio verified login functionality, message sending, server creation, and logout functionality.

Based on the recorded execution results, all 10 test cases passed successfully.
