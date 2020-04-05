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