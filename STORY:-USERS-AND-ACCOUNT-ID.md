## STORY ID: *001* ([View Implementation Progress](#implementation-progress))

### ENTITY #001/1: USERS and ACCOUNT ID

| ENTITY_ID | STORY                                              | ILLUSTRATION                                          |
|-----------| -------------------------------------------------- | ------------------------------------------------------|
| 1         | **USER** creates an **ACCOUNT ID** <br/>*ACCOUNT ID* is a unique identifier like email address. <br/>*USER* is a global identifier for all unique *ACCOUNT ID* | **SAMUEL** registers with **samuel.adeshina@houseafrica.io** |
| 2         | **USER** is linked to **ACCOUNT TYPES** <br/>*MULTIPLE ACCOUNT TYPES* is an enumeration of all supported user groups for propvat. The relationship between *USER* entities and *ACCOUNT TYPES* is one-to-many | **SAMUEL** links to **PERSONAL_USER** Account Type. After a while, **SAMUEL** is further linked to *LAWYER* Account Type and *VALUER* Account Type |
| 3         | **USER** adds **TEAM MEMBERS** <br/>*TEAM MEMBERS* entity is a collection of *ACCOUNT ID* that are authorized to perform *ACTIONS* on *USER* entity | **SAMUEL** adds *john.doe@houseafrica.io* to his *USER Account* as a *TEAM MEMBER* and sets necessary *PERMISSIONS* for what the added account can do. <br/>(This is especially useful for families, businesses, partnerships, etc.) |


 ### PROCESS #001/1: USER VERIFICATION

| PROCESS_ID | STORY                                              | ILLUSTRATION                                          |
|------------| -------------------------------------------------- | ------------------------------------------------------|
| 1          | *USER* must **VERIFY EMAIL** to carry out **LEVEL 0 ACTIONS** <br/>E.g.: Access Account | |
| 2          | *USER* must **VERIFY PHONE NUMBER** to carry out **LEVEL 1 ACTIONS** <br/>E.g.: Register a property on the platform | |
| 3          | *USER* must fullfil other KYC requirements to carry out **LEVEL 2 ACTIONS** <br/>E.g.: Accept valuation request | |

**ENTITIES**: USER, ACCOUNT ID, ACCOUNT TYPE, TEAM MEMBER, USER ACTIONS, PERMISSION.

---

## IMPLEMENTATION PROGRESS

| S/N | ITEM_ID      | BACK END | FRONT END | AUDITED |
| --- | -------------| ---------| ----------| --------|
| 1   | **E**001/1/1 | &check;  | &cross;   | &cross; |
| 2   | **E**001/1/2 | &check;  | &cross;   | &cross; |
| 3   | **E**001/1/3 | &check;  | &cross;   | &cross; |
| 4   | **P**001/1/1 | &cross;  | &cross;   | &cross; |
| 5   | **P**001/1/2 | &cross;  | &cross;   | &cross; |
| 6   | **P**001/1/3 | &cross;  | &cross;   | &cross; |