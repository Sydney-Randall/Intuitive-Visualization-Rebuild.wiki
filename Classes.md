# Object Classes

&emsp;Classes that are used specifically for objects. These hold both the variables a class has and functions it uses, as well as the declaration of various arrays needed.

## data-entry.ts
&emsp; A class that is used to construct the radar data class. Each data entry holds a test category and a corresponding percentage. This is used by the radar chart.

## radar-data.ts
&emsp; A class used to pass data from the graph component to the radar chart component. Part of this class is an array of data entry objects.

## student.ts
&emsp;A class that holds student data. STUDENTS is an array that holds the students a teacher has.  
Students have multiple variables, all obtained from the CSV file. May need to be modified further when using actual data, as some of the variables may need to be changed or more variables added.

## teacher.ts
&emsp;A class that holds teacher data. TEACHERS is an array of teachers.  
Teachers have multiple variables, all obtained from the CSV file. May need to be modified further when using actual data, as some of the variables may need to be changed or more variables added.

## tests.ts
&emsp;A class that holds test data. TESTS is every test available in the CSV file. StudentTESTS is an array of the tests only held by a student. ClassTESTS is an array of the tests held by an entire class.

&emsp;tests has a lot more variables than students and teachers, and not all of them are obtained from the CSV file. 

Function Overviews
* convertToPercentage(): When bringing in the data from the CSV file, they're all strings. We don't want to use strings for the D3 graphing. This takes the score and maxScore, typeset as numbers, and sets the percentage variable as the percentage result.
* setLevelText(): Level is a string "L(#)", which isn't as useful to teachers as the text representation of the level. This checks what the level is at, and sets the levelText and levelColor variables accordingly. Text is based on the official ones given in the [Washington State Testing FAQ](http://www.k12.wa.us/Assessment/StateTesting/FAQ.aspx#14).
* levelToNumber(): Sets a variable to the actual number a level represents. When doing a comparison, using an actual number like this is more useful.

## student.service.ts
&emsp;A simple class that provides methods to return students. 

Function Overviews 
* getStudents() returns the entire array of STUDENTS.  
* getStudent(id) returns a specific student based on the ID passed into it.