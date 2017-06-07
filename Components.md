# Components

&emsp;["Component"](https://angular.io/docs/ts/latest/api/core/index/Component-decorator.html) is a specific decorator in Angular that marks a class as an Angular Component.

## app.component.ts
&emsp;A simple shell that hosts the other components. Routes to the other components using the \<router-outlet\>. This displays the title "College Place High School" on all pages, this title is currently hard-coded in. In a real-world situation, the title would likely be requested from a database instead.

## teachers.component.ts
&emsp;Displays a list of teachers upon startup. This is used to simulate a Google login page, what we actually wanted to use. Due to access restrictions, we couldn't use an actual login. In future use, this component could be used for administration use. Admins could see the list of teachers in that school and/or district and go from there.

&emsp;The main function of this component is to access the data in the CSV files. In a real application, obtaining the data could be done when authentication is verified when logging in. A slight delay in loading the page while reading in the data wouldn't be a huge issue when it's during login.

Function Overviews
* onSelectTeacher(): The function that handles actions taken when the user selects a teacher ("logs in"). It sets a selected teacher so that the specific IDs for that teacher are used, and then calls the function to read the student data. It then routes to student.component, passing the selected teacher ID as well which can be seen in the URL.
* ngOnInit(): A [life-cycle hook](https://angular.io/docs/ts/latest/guide/lifecycle-hooks.html) called only once. It calls the functions to read in the teacher and test data.
* getClassTests(): Gets the tests of a certain class into an array (ClassTESTS)
* calculateSchoolAVG(): Calculate school average for each test.
* calculateClassAVG(): Calculate class average for each test.

&emsp;The following functions are the CSV reading ones, ideally a database would have been used between the application and the files Skyward Skybuild exports. The one used is based on the one [here](http://blog.sodhanalibrary.com/2016/10/read-csv-data-using-angular-2.html), but would not be used for anything past a proof of concept. Slight modifications were made based on what we needed done. The source code is licensed under [GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.en.html)
* readTeacherCsvData()/readStudentCsvData()/readTestCsvData()
* extractTeacherData()/extractStudentData()/extractTestData()
* handleError()  

## student.component.ts
&emsp;Displays the list of students a teacher has in a class. There is currently only one class per teacher, but a teacher would have multiple classes in the real world. There are many different ways someone could do a display with multiple classes, but as a proof of concept none are visited due to time constraints. 

&emsp;This component is largely just to display the students. However, a feature we were not able to add that we wanted was the ability to display a graph on this page as well. It could be a line graph similar to the ones on the student's individual pages, displaying the class and school averages for tests. Changes were made during the overall design process to allow for this to happen, changing when the test data was accessed so that this component could also access that data. Putting in a graph was not done, however.

Function Overviews
* onSelectStudent(): The function that handles actions taken when the user selects a student. Similar to onSelectTeacher() from teacher.component. Sets a selected student, then calls the function getTestData(). Routes to graph.component, passing the selected student ID into the URL.
* getStudents(): Calls the student.service function that returns the array of students.
* ngOnInit(): A [life-cycle hook](https://angular.io/docs/ts/latest/guide/lifecycle-hooks.html) called only once. It calls getStudents().
* getTestData(): Gets the individual student tests into an array (StudentTESTS)

## graph.component.ts
&emsp;A component that shows an individual student's standardized test data in a way that is simple and easy to read. This component is responsible for filtering the data that is fed into the line graph and the radar chart. It also acts as the page the radar chart, the line graph, and the student's testing trends are displayed on. The dropdowns present on the page allow the user to interact with the graphs/charts and select which data they would like present on each.

Function Overviews
* sortTestBySubject(): Function to sort the tests by subject, same as function used to sort students by last name.
* compareTestLevels(): Function that compares the level obtained on a test to the previous one and determines how they compare. It sets the compareText and compareColor based on the results. 
* ngOnInit(): A [life-cycle hook](https://angular.io/docs/ts/latest/guide/lifecycle-hooks.html) called only once. It calls sortTestBySubject(), compareTestLevels(), changeTests(), and changeRadarData().
* changeTests(): Changes the selected tests being fed into the line graph to match up with whatever category is selected in the drop down near the line graph.
* changeRadarData(): Changes the selected data being fed into the radar chart to match up with whatever category is selected in the drop down near the radar chart.
* buildRadarData(): Packages the test data so that the radar chart component can read the correct values.

## line-graph.component.ts
&emsp;A component that draws a line graph based off of an array of tests passed to the component. The component receives a set of all the tests in a certain category (such as math or English) and draws lines corresponding to the individual student's performance over time, the individual's class's performance over time, and the individual's school's performance over time in the specified test category.

Function Overviews
* ngOnInit(): A [life-cycle hook](https://angular.io/docs/ts/latest/guide/lifecycle-hooks.html) called only once. It calls initSvg().
* ngAfterViewChecked(): A [life-cycle hook](https://angular.io/docs/ts/latest/guide/lifecycle-hooks.html) called when the data is changed and has finished being received. It calls resetGraph(), initAxis(), drawAxis(), and drawLine().
* convertDate(Test): An accessor function that returns a JavaScript Date type equal to the date the test was taken.
* convertPercent(Test): An accessor function that returns a number equal to the percentage the student scored on the test.
* getClassAverage(Test): An accessor function that returns a number equal to the percentage the class averaged on the test.
* getSchoolAverage(Test): An accessor function that returns a number equal to the percentage the school averaged on the test.
* initSvg(): Initializes the blank image that the line graph is drawn in.
* initAxis(): Initializes the horizontal and vertical axes. The horizontal axis' scale is determined by what dates the student's tests were taken.
* drawAxis(): Draws the appropriate markings onto the image based upon the scales of the axes defined by the initAxis() function.
* drawLine(): Draws lines for the student scores, the class averages, and the school averages based off of the data that is given to the component. 
* resetGraph(): Erases the graph, called after the data given to the graph is changed, allowing the graph to reflect what data it has been given by being redrawn.

## radar-chart.component.ts
&emsp;A component that draws a radar chart and a legend based off of an array of RadarData objects. It draws a polygon for each object passed to it. It shows the most recent performance for each test category for the individual student and either the individual's class's average or the individual's school's average.

Function Overviews
* ngAfterViewChecked(): A [life-cycle hook](https://angular.io/docs/ts/latest/guide/lifecycle-hooks.html) called when the data is changed and has finished being received. It calls initSvg(), fillLabels(), drawChart(), buildLegend(), and resetChart().
* fillLabels(): Used to update the labels used by the legend, this needs to be called whenever the data is changed so that the legend will reflect what data is being displayed on the chart.
* initSvg(): Initializes the image that the chart will be drawn in.
* drawChart(): Draws the chart, giving it a "polygon" for each category passed to it. This also draws the labels on the chart and the "levels" showing how high each "point" is.
* buildLegend(): Draws a legend that associates each "polygon" on the radar chart with its category.
* resetChart(): Erases the chart and the legend. Called after the data is changed, allowing the radar chart and its legend to be redrawn using the data it is currently supplied with.