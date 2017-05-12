### Dummy broker account

In the QA environment there is a Dummy broker available to perform tests without connecting a live broker account. All of the API interactions are stateless and return fake data. To login, select the Dummy broker and use the credentials:

Depending on the username you choose (password will always be "pass"), you can emulate the following scenarios:

| Username           | Response                                                                                    |
| -------------      | ----------                                                                                  |
| dummy              | no errorResult                                                                              |
| dummyNotMargin     | returns error response if request is to place a sell short or buy to cover                  |
| dummyNull          | returns null values for every field that can potentially return as null                     |
| dummySecurity      | returns security question response (answer is tradingticket)                                |
| dummyMultiple      | returns a user with multiple accounts                                                       |
| dummySecurityImage | returns response with challenge image (mainly used for IB)                                  |
| dummyOptionLong    | returns response with multiple options for the security question answer (answer is option1) |
| dummy600 | Used to test session expiration. Links and authenticates, then expires the session after 10 requests until the session is reauthenticated |
| dummy700 | Used to test OAuth token invalidation. Links and authenticates, then expires the OAuth token upon the first request until the broker is relinked. |
| dummyDelay | Used to reproduce the IB account activation in progress: once you link dummyDelay, the error 800 will be returned for ten minutes. |

Any other credentials will fail to authenticate.

### Testing order errors

| Order Size           | Returns                                                |
| -------------        | -------------                                          |
| quantity < 50        | review response with no warning messages               |
| 50 <= quantity < 100 | returns review response with warnings and ack messages |
| quantity >= 100      | returns error response                                 |

### Live broker accounts

Be aware that our Sandbox environment points to live broker environments. Connecting a live non-dummy broker account while pointing at our Sandbox will perform real trade requests to brokers.