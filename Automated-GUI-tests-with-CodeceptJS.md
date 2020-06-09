# Introduction

Through development proces, it's necessary to test our application not only with unit tests but also from user's view angle. We can do that manually (test application as user), what can be very time-consuming. Most (not every) features or functions can be tested automatically via test software. For our application, we chose _CodeceptJS_ automation tool, which provide us main benefits of automated GUI testing:
* consistency of tests
* increased efficiency
* time saving

GUI tests help us find bugs, that can be unclear to find. Most of them will be connected with frontend code (_React_), where they are and also will be written, but can also point out backend bugs.

**When to write new GUI test ?**

Every time, when new feature is created on frontend. In case, new feature will affect some other functionality, **don't forget to update all affected tests**.

**When to run tests ?**

Always before commit changes to code. Steps, how to run test are [here](https://github.com/fri-team/Swapify/wiki/Automated-GUI-tests-with-CodeceptJS#run-existing-tests).

# Install packages

To be able to create and run tests it’s needed to install all the packages in folder `testsGUI`. Make sure you are in `WebApp` folder.

```
cd testsGUI
npm install
```

# Files and directories description

## Directories

### /output
* screenshots of failed GUI tests

### /scenarios
* files representing particular test scenarios
* each file (test scenario) contains several test cases

## Files

### codecept.conf.js
* configuration file for _CodeceptJS_ framework and it's plugins

### helpers.js and puppeteer_helper.js
* helper functions, that can be used in test scripts

### steps_file.js
* file, where can be added user defined functions, which represent some sequence of commonly used steps, f.e. **login**

### steps.d.ts
* all predefined functions usable during writing tests scenarios

# Run existing tests

Before running _CodeceptJS_ it's necessary to have backend and frontend launched. After that, you can run tests from `testsGUI` folder.

### Steps before
1. Start new instance of terminal.
2. Change directory to `testsGUI` folder (if not already).

```
cd testsGUI
```

## Simple run all tests

```
npx codeceptjs run
```

**Example of output**
```
$ npx codeceptjs run
CodeceptJS v2.5.0
Using test root "D:\FRI\ING\I. SEMESTER\ING PROJEKT\WebApp\testsGUI"

Introduction --
  [INTRO00] Verify, if introduction page contains logo, tab menu, login form and ...
Login --
  [LOGIN00] Verify if login form contains fields email address, password, reset ...
  [LOGIN01] Valid email, valid password is entered. in 7388ms
...
```

## Run all tests with showing current steps

```
npx codeceptjs run --steps
```

**Example of output**
```
$ npx codeceptjs run --steps
CodeceptJS v2.5.0
Using test root "D:\FRI\ING\I. SEMESTER\ING PROJEKT\WebApp\testsGUI"

Introduction --
[INTRO00] Verify, if introduction page contains logo, tab menu, login form and ...
I am on page "/"
I see element .logo
I see element .PageSwitcher
I see element {"react":"TextField","props":{"label":"E-Mailová adresa","type":"email"}}
I see element {"react":"TextField","props":{"label":"Heslo","type":"password"}}
I see element {xpath: .//*[contains(concat(' ', normalize-space(./@class), ' '), ...
I see element {xpath: .//*[contains(concat(' ', normalize-space(./@class), ' '), ...
I see element {xpath: .//*[contains(concat(' ', normalize-space(./@class), ' '), ...
  OK in 469ms
...
```

## Run specific test case

```
npx codeceptjs run --grep "\[TAG_NAME\]"
```

**Example of output**
```
$ npx codeceptjs run --grep "\[LOGIN01\]"
CodeceptJS v2.5.0
Using test root "D:\FRI\ING\I. SEMESTER\ING PROJEKT\WebApp\testsGUI"

Login --
  [LOGIN01] Valid email, valid password is entered. in 1624ms

OK  | 1 passed   // 6s
```

# Create new test

All tests scripts specification can be found in `/scenarios` directory. Each of them represent one test scenario. Every test scenario contains various test cases.

**Steps**
1. Create new file in `/scenarios` directory a name it as `"scenario_name".spec.js`. In this example it will be `login.spec.js`.
2. Name scenario in "Feature()" function.
```javascript
Feature('Login');
```
3. In "Before()" function define prerequisites for this scenario.
```javascript
Before((I) => {
    I.amOnPage('/');
});
```
4. Create test case. It is good practice to give test tag name (in squared brackets), which can be later easily used to identify specific test and short description.
> Test case is created in function "Scenario()", what may be confusing.
```javascript
Scenario('[LOGIN01] Valid email, valid password is entered.', async (I) => {
    I.fillField('input[type="email"]', 'Oleg@swapify.com');
    I.fillField('input[type="password"]', 'Heslo123');
    I.click(locate('button').withText('Prihlásiť sa'));
    I.seeElement({ react: 'Timetable' });
});
```
All the possible methods, that can be called are in file `steps.d.td`.
5. And that's it. Now you can run your test.

# Mongo2Go DB configuration

You can change testing data stored in _Mongo2Go_ database by changing them in running web application - _Swapify_. After that, when your data are ready, open terminal window, change directory to `/Tests/FixedDB` folder and perform export of database. In terminal window run

> Backend application must be running.

> Don't forget to change `<PC_USER_NAME>` and `<COLLECTON_NAME>`.

```
C:\Users\<PC_USER_NAME>\.nuget\packages\mongo2go\2.2.8\tools\mongodb-win32-x86_64-2008plus-ssl-4.0.2\bin\mongoexport.exe /db:Swapify /collection:<COLLECTON_NAME> /out:<COLLECTON_NAME>.json
```
Run command above for all changed collections. To avoid errors perform export for all collections (**BlockChangeRequest, Course, Notification, Student, users**).

# Useful links
* CodeceptJS [https://codecept.io](https://codecept.io)
* CodeceptJS Documentation on W3cubDocs [https://docs.w3cub.com/codeceptjs/](https://docs.w3cub.com/codeceptjs/)
* PDF documentation [https://drive.google.com/file/d/1P271f6OonxZ3ZSaoCk9xsIuqUSf-lDaS/view?usp=sharing](https://drive.google.com/file/d/1P271f6OonxZ3ZSaoCk9xsIuqUSf-lDaS/view?usp=sharing)