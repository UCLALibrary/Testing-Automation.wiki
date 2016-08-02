# How to Add
When you want to add a test to the behat system there are **6** steps.
1. First launch the browser and go to the domain that the behat gui is on.
2. Then click on the `Home` button on the top left.
3. Then click on the `+ Create` button in the top right hand side.
4. Then enter a name in the `Name` input.
5. Then click on the `Browse` button to upload a feature template. **When you upload a file please make sure that it has the correct variables, otherwise you will get errors.**
6. Thats it.

# Execute Tests
To execute tests there are three ways to do this.
1. Execute individual tests
2. Execute by category
3. Execute on a schedule

## Execute Individual Tests
1. First launch the browser and go to the domain that the behat gui is on.
2. Then click on the `Home` button on the top left.
3. Then find the test you want to run in the table.
4. Then click on the `Execute` button for that test.
5. There will be a dropdown that shows all of the variable sets that you have in the system.
6. Then click on one of the variable sets you have created, or click on the `Default` button
7. Thats it.

## Execute Categorical Tests
1. First launch the browser and go to the domain that the behat gui is on.
2. Then click on the `Home` button on the top left.
3. Then click on the `Run by Category` button at the top of the page. It will toggle a form.
4. Then on the left side you can select one or more categories you want to execute.
5. On the right side you need to select a variable set that you want to run.
6. Click on the `Execute` button on the right side.
7. All of your tests for those categories will be queued.
8. Thats it.

## Execute Scheduled Tests
1. First launch the browser and go to the domain that the behat gui is on.
2. Then click on the `Scheduler` button on the top right.
3. Then click on the `+ Create` button on the top right.
4. Then for the `Command` input fill in `behat:execute`
5. Then for the `Parameters` input fill in the test_id and the set_id like so `1 0` or `2 1`
6. Then for frequency use the [Laravel Task Scheduling Options](https://laravel.com/docs/master/scheduling) and go down to schedule frequency options and use any of the methods that do **not** require parameters.
7. If you would like to disable the scheduler then check the `disabled` checkbox.
8. Click `Create` and the test will run on a recurring schedule.
