# Login scenario

## [LOGIN01] Test case valid email, valid password is entered.
1. I am on introduction page.
2. I fill email field with **correct** email.
3. I fill password field with **correct** password.
4. I click the login button.
5. I see timetable.

## [LOGIN02] Test case valid email, invalid password is entered.
1. I am on introduction page.
2. I fill email field with **correct** email.
3. I fill password field with **incorrect** password.
4. I click the login button.
5. I see error message, that my password is incorrect.

## [LOGIN03] Test case invalid email, valid password is entered.
1. I am on introduction page.
2. I fill email field with **incorrect** email.
3. I fill password field with **correct** password.
4. I click the login button.
5. I see error message, that mail address don't exist.

## [LOGIN04] Test case invalid email, invalid password is entered.
1. I am on introduction page.
2. I fill email field with **incorrect** email.
3. I fill password field with **incorrect** password.
4. I click the login button.
5. I see error message, that mail addres don't exist.
6. I change email to be **correct**.
7. I click the login button.
8. I see error message, that my password is incorrect.

## [LOGIN05] Test case verify if "forgot my password" functionality reset password for existing email address.
1. I am on introduction page.
2. I click on "forgt my password" link.
3. I enter existing email address.
4. I see notification, that link for password reset was sent to my email address.
5. I click on link in mail to reset my password.
6. I am on password reset page.
7. I fill password field with new password.
8. I fill verification password field with same password (my new password).
9. I click "reset password" button.
10. I see notification, that my password has been changed.
11. I am on introduction page.
12. I fill email field with **correct** email.
13. I fill password field with new password.
14. I click the login button.
15. I see timetable.