This page contains test scenarios for
* [Introduction page](https://github.com/fri-team/Swapify/wiki/Test-scenarios#introduction-page-scenarios)
* [Login](https://github.com/fri-team/Swapify/wiki/Test-scenarios#login-scenarios)
* [Registration](https://github.com/fri-team/Swapify/wiki/Test-scenarios#register-scenarios)
* [Change of personal number](https://github.com/fri-team/Swapify/wiki/Test-scenarios#change-personal-number-scenarios)
* [Add block](https://github.com/fri-team/Swapify/wiki/Test-scenarios/_edit#add-block-scenarios)
* [Delete block](https://github.com/fri-team/Swapify/wiki/Test-scenarios#delete-block-scenarios)


# Introduction page scenarios

## General preconditions
* Current page is "Introduction page" (/).

## References 
* `WebApp/testsGUI/scenarios/intro.spec.js`

## Test cases

### [INTRO00] Verify, if introduction page contains logo, tab menu, login form and about us page link.

**Results**
* I see Swapify logo.
* I see tab menu.
* I see login form.
* I see link to About us page in footer.

# Login scenarios

## General preconditions
* Existence of test user with **confirmed** email address. (Oleg)
* Existence of test user with **unconfirmed** email address. (Nikita)
* Test user has confirmed email address.
* Current page is "Introduction page" (/).

## References 
* `WebApp/testsGUI/scenarios/login.spec.js`

## Test cases

### [LOGIN00] Verify if login form contains fields email address, password, reset password link and login button.

**Results**
* I see email address field.
* I see password field.
* I see "forgot my password" link.
* I see login button.

### [LOGIN01] Valid email, valid password is entered.

**Steps**
1. I fill email field with **correct** email.
2. I fill password field with **correct** password.
3. I click the login button.

**Results**
* I am logged in and see timetable.

### [LOGIN02] Valid email, invalid password is entered.

**Steps**
1. I fill email field with **correct** email.
2. I fill password field with **incorrect** password.
3. I click the login button.
4. I see error message, that my password is incorrect.

**Results**
* I am not logged in.

### [LOGIN03] Invalid email, valid password is entered.

**Steps**
1. I fill email field with **incorrect** email.
2. I fill password field with **correct** password.
3. I click the login button.
4. I see error message, that mail address don't exist.

**Results**
* I am not logged in.

### [LOGIN04] Invalid email, invalid password is entered.

**Steps**
1. I fill email field with **incorrect** email.
2. I fill password field with **incorrect** password.
3. I click the login button.
4. I see error message, that mail addres don't exist.
5. I change email to be **correct**.
6. I click the login button.
7. I see error message, that my password is incorrect.

**Results**
* I am not logged in.

### [LOGIN05] Verify if "forgot my password" functionality reset password for existing email address.

**Notes**
* _Not implemented yet_

**Steps**
1. I click on "forgot my password" link.
2. I enter existing email address.
3. I see notification, that link for password reset was sent to my email address.
4. I click on link in mail to reset my password.
5. I am on password reset page.
6. I fill password field with new password.
7. I fill verification password field with same password (my new password).
8. I click "reset password" button.
9. I see notification, that my password has been changed.
10. I am on introduction page.
11. I fill email field with **correct** email.
12. I fill password field with new password.
13. I click the login button.
14. I see timetable.

**Results**
* I am logged in.

### [LOGIN06] Verify if user is not able to login until he confirms his email address.

**Notes**
* _Not implemented yet_

**Steps**
1. I fill email field with **correct** email.
2. I fill password field with **incorrect** password.
3. I click the login button.
4. I see error message, that my email address is not confirmed.

**Results**
* I am logged in.

# Register scenarios

## General preconditions
* Current page is "Introduction page" (/register).

## References 
* `WebApp/testsGUI/scenarios/registration.spec.js`

## Test cases

### [REGIS00] Verify if registration form contains fields first name, last name, email address, password, confirm password, terms of use and register button.

**Results**
* I see first name field.
* I see last name field.
* I see email address field.
* I see password field.
* I see confirm password field.
* I see checkbox with link to "Terms of use".
* I see register button.

### [REGIS01] Verify, if I am able to register.

**Steps**

**Results**
* I am registered.
* I recieved confirmation email.

# Change personal number scenarios

## General preconditions
* I am logged in.
* Current page is "Timetable" (/timetable).

## References 
* `WebApp/testsGUI/scenarios/personalNumber.spec.js`

## Test cases

### [PENUM01] Verify, if change of personal number (existing) will bring student timetable (there is at lest one block).

**Steps**

1. I click on my name in upper toolbar.
2. I see profile menu.
3. I click on "Change personal number" button.
4. I am on page /personal-number.
5. I fill number field with **existing** personal number.
6. I click "Save" button.
7. I see at least one block in my timetable.

**Results**
* I am able to change my personal number
* In my timetable, I can see my courses.

### [PENUM02] Verify, if change of personal number (not existing) will show error.

**Steps**

1. I click on my name in upper toolbar.
2. I see profile menu.
3. I click on "Change personal number" button.
4. I am on page /personal-number.
5. I fill number field with **not existing** personal number.
6. I click "Save" button.
7. I see error, which says, that entered number does not exist.

**Results**
* I am not able to change my personal number.

# Add block scenarios

## General preconditions
* I am logged in.
* Current page is "Timetable page" (/timetable).

## References 
* `WebApp/testsGUI/scenarios/addBlock.spec.js`

## Test cases

### [ADD00] Check, if click on empty field open up from for adding.

**Steps**

1. I click on empty block.
2. I see add block form. 

**Results**
* I can fill form.

### [ADD01] Add new block.

**Steps**

1. I click on empty block.
2. I see add block form. 
3. I fill course name field.
4. I choose one course from sugestions.
5. I fill teacher field.
6. I field room field.
7. I choose new block to be excercise.
8. I click "Save".

**Results**
* I see new block with entered values.

### [ADD02] Add new block with edited attributes.

**Steps**

1. I click on empty block.
2. I see add block form. 
3. I fill course name field.
4. I choose one course from sugestions.
5. I fill teacher field.
6. I field room field.
7. I select other day, that is prefilled.
8. I change start hour of block.
9. I change legth of block.
10. I choose new block to be lecture.
11. I click "Save".

**Results**
* I see new block with entered values.

# Delete block scenarios

## General preconditions
* I am logged in.
* Current page is "Introduction page" (/register).

## References 
* `WebApp/testsGUI/scenarios/deleteBlock.spec.js`

## Test cases