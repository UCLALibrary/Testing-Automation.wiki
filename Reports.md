#How it works
The reports page is to show you all of the test results from every test ever executed. They are automatically sorted in descending order from newest to oldest.

#Left Side
The left side of that page displays the direct behat framework output. This will show you each step taken by the behat framework when interpreting your test. It will be color coded to tell you if the step executed correctly. 

## Color Key
- Red: Error
- Yellow: Typo?
- Blue: Skipped
- Green: Success

# Right Side
The right side of the page will show you some information about the test result. When the test result was created and updated. It also links to the test so that you can quickly view the test code. It will also have a panel called `Analysis of Message`, if there was an error in the test result. The analysis will try and help explain why you might have received that specific error. 

# Features to come
1.  Download a csv of result data
2. Showing no more than 20 results on each page and add support for multiple pages.
3. Filter via test.