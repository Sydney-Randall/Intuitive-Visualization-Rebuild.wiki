# CSV Files

&emsp;Data used in the application are stored in CSV files, originally created in Excel. The software College Place School District uses, Skyward, has a system that will export data into CSV files. Originally, we wanted to just hook into those files, or use a database as well. In order to get testing done, multiple files were created with the intent to not use them in the final project.

&emsp;Due to FERPA, we were not allowed to touch the data from the software at all. These files were created as close to the files that would actually be used and the data we would have had. But they should not be used in a real-world application because they are not exactly the same.

## MathTest.csv 
&emsp;This contains the data for the first two math test results created. Originally, only the "SBA" test was contained in this file, and then the second test from MathTest2 was added. This file was discarded in favor of the complete file StudentTestResults. We left it in to show how the data grew from our first ideas.

## MathTest2.csv
&emsp;Originally, the first two math tests results were in different files. This CSV contains the second math test. The data is the same as the data for this test in MathTest and the base for the one in StudentTestResults (which contains some additional information). We left it in to show how the data grew from our first ideas.

## StudentFields.csv
&emsp;Contains the data for the students.  
100 Students, each with their own SSID. All are part of the same grade, district, and school. DistrictID and SchoolID aren't used in the application, but could have been used. The ClassID links to the TeacherFields, each teacher has a single class and each student is part of one of the classes.

## StudentTestResults.csv
&emsp;Contains the final test result data used in the application.

## TeacherFields.csv
&emsp;This file contains the data for the teachers.

## TestData.csv
&emsp;A test CSV file that just has a school with a name and IDs attached. It was not used in the application, although it could have been used in the [app.component](https://github.com/Sydney-Randall/Intuitive-Visualization-Rebuild/wiki/Components#appcomponentts) as the title. The file would have to be parsed, data put into objects, and then used.