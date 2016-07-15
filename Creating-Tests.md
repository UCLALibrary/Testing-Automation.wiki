# Steps
- Go to the `/` page or click on Home.
- Then click on `+ Create`
- Give the test a name & select the file location on your machine.
- Thats It.

# Running a test
There are many ways to run a test. The first and easiest:
- Go to the `/` page or click on Home.
- Click on the execute dropdown
- Select a set or click on default
- Wait a few seconds for the queue to process.
- Thats it.

The second way is to setup a scheduler
- Go to the `/schedulers` page or click on Schedulers in the navbar.
- Click on the `+ Create` button.
- Fill in the `command` input with `behat:execute`
- Fill in the `parameters` input with `<test number> <set number>`
- Fill in the `frequency` input with the [Scheduling Frequency Options](https://laravel.com/docs/5.2/scheduling) information. (Ex. everyMinute or everyFiveMinutes). *You cannot use parenthesis or and of the frequency options that require parameters yet.*
- Check the `disabled` box if you want to prevent this scheduled task from running.
- Click `Create`
- Wait for the scheduled task to happen and then you will see the results on the tests (`/`) page as well as the results (`/results`) page.
- Thats it.

# Downloading a test
- Go to the `/` page or click on Home.
- Click on the compiled dropdown
- Select a set or click on default
- The file will download to your local machine
- Thats it.