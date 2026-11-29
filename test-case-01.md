# TC-01: Password field validation: 4 letters followed by 5 trailing spaces

**Area** Registration 
**Type** Functional 
**Behavior** Negative 
**Severity** Major 
**Priority** High
**Layer** E2E
**Automation** Manual 
**Status** Failed 
**Related bug report:** [Bug 01](bug-report-01.md)

## Description:
Password requirements shown by eBay: at least 8 characters, one number or symbol, 1 uppercase and 1 lowercase letter. 

## Pre-conditions: 
User should be on "Registration" page and click on "Personal" button.

## Steps to reproduce:
1. Enter first name: Maya
2. Enter last name: Wang
3. Enter email: example@test.com
4. Enter password: `test` + 5 trailing spaces (9 characters in total)
5. Click "Create personal account"
6. Observe the result

## Expected result: 
The account it's not created.An error message about the password requirements is displayed, and the user stays on the "Registration" page.

## Actual result:
The account is successfully created.
