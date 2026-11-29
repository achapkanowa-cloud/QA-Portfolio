# Bug 01: Password field accepts 4 letters and 5 trailing spaces (9 characters in total)

**Severity:** Major
**Priority** High
**Environment** Safari,macOS Monterey,MacBook Air
**Related test case** [TC-01](test-case-01.md)

## Description 
Password requirements shown by eBay: at least 8 characters, one number or symbol, 1 uppercase and 1 lowercase letter.

## Steps to reproduce 
1. Open the eBay registration page.
2. Click "Personal".
3. Enter first name: Maya
4. Enter last name: Wang
5. Enter email: example@test.com
6. Enter password: `test` + 5 trailing spaces (9 characters in total)
7. Click "Create personal account".
8. Observe the result.

##Expected result
The account is not created. An error message about the password requirements is displayed, and the user stays on the "Registration" page.

##Actual result:
The account is successfully created. 



