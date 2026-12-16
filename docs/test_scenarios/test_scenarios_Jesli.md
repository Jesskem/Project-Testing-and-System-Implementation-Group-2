# Test Scenarios - Jessley

**Application:** Discord  
**Team:** Group 2  
**PIC:** Jessley

## A. API Testing Scenarios

**Testing Tool:** Postman

| No. | Test Case ID | Test Scenario | Testing Type | Expected Output |
|---|---|---|---|---|
| 1 | TC-BE-01 | Get Current Bot User | Positive | HTTP 200 OK and bot information is returned |
| 2 | TC-BE-02 | Get Bot Guilds | Positive | HTTP 200 OK and the list of joined servers is returned |
| 3 | TC-BE-03 | Send Message | Positive | HTTP 200 OK and message is successfully created |
| 4 | TC-BE-04 | Delete Message | Positive | HTTP 204 No Content and message is deleted |
| 5 | TC-BE-05 | Invalid Token | Negative | HTTP 401 Unauthorized |

## B. Frontend Testing Scenarios

**Testing Tool:** Katalon Studio

| No. | Test Case ID | Test Scenario | Testing Type | Expected Output |
|---|---|---|---|---|
| 1 | TC-FE-01 | Login with Valid Account | Positive | User successfully logs in to Discord |
| 2 | TC-FE-02 | Login with Wrong Password | Negative | Login is rejected and user remains on login page |
| 3 | TC-FE-03 | Send Message in a Channel | Positive | Message appears in the selected channel |
| 4 | TC-FE-04 | Create a New Server | Positive | New server is created and displayed in the server list |
| 5 | TC-FE-05 | Logout | Positive | User is logged out and redirected to the login page |

## C. Scenario Summary

| Category | Total Scenarios |
|---|---:|
| API Testing | 5 |
| Frontend Testing | 5 |
| **Total** | **10** |

## D. Testing Tools

| Tool | Purpose |
|---|---|
| Postman | API Testing |
| Katalon Studio | Frontend Functional Testing |

