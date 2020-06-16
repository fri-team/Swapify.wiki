# Continuous integration (CI)
GitHub Actions help automate software development workflows in the same place as stored code and collaborate on pull requests.
Workflows are custom automated processes that can be set up in repository to build, test, package, release, or deploy any code project on GitHub.
In our case so far, workflow is set up to build and run tests of our code. It's triggered on every push to github repository. Our develop branch is set so that if a pull request has a failed workflow run, merge won't be allowed.

Complete github actions documentation could be find on:

    https://help.github.com/en/actions

### Location of workflow:
Our workflow can be find at:

    Swapify/.github/workflows/github_actions.yml

### Location of builds:

    https://github.com/fri-team/Swapify/actions

### Workflow explanation
>Workflows must have at least one job, and jobs contain a set of steps that perform individual tasks.

The name of workflow. GitHub displays the names of your workflows on repository's actions page. If you omit name, GitHub sets it to the workflow file path relative to the root of the repository.

    name: GitHub Actions

***

Workflow triggers on push. You can provide a single event or multiple events. It is also possible to specify branches.

    on:
        push:

***

A workflow run is made up of one or more jobs. Jobs run in parallel by default. Currently we run everything in one job.

    jobs:
Declaration of job name and setting job to run on windwos latest version.

    build-and-test:
        name: github_actions_build-and-test
        runs-on: windows-latest

***

Steps can run commands or use an action. You can create your own actions or use actions shared by the GitHub community and customize them as needed.

    steps:

The checkout action is a standard action that you must include in your workflow before other actions:

    - name: 1. Checkout github actions
      uses: actions/checkout@v2

Setupping dotnet with version 3.1.100:

    - name: 2. Setup dotnet
      uses: actions/setup-dotnet@v1
      with:
       dotnet-version: '3.1.100'

Building of project:

    - name: 3. Build dotnet
      run: dotnet build ./Swapify.sln
      
Running of backend tests:

    - name: 4. Run BackendTest
      run: dotnet test Tests/BackendTest/BackendTest.csproj
    
Setupping node with version 12.11.1:

    - name: 5. Setup node
      uses: actions/setup-node@v1
      with:
        node-version: 12.11.1

Entering WebApp folder and run npm install there:    

    - name: 6. npm install
      run: |
        cd WebApp
        npm install

Run tests frontend test located in WebApp/src folder:
            
    - name: 7. npm test
      run: |
        cd WebApp
        npm test -t src/

### Badge:
Status badges show whether a workflow is currently failing or passing.

Syntax for adding badge of default branch:

    ![](https://github.com/<OWNER>/<REPOSITORY>/workflows/<WORKFLOW_NAME>/badge.svg`)

Our current badge for develop branch and with a redirection link to the builds:

    [![Build Status](https://github.com/fri-team/Swapify/workflows/GitHub%20Actions/badge.svg?branch=develop)](https://github.com/fri-team/Swapify/actions?query=branch%3Adevelop)`

### ToDo:
>Currently automated gui tests aren't tested by github actions.