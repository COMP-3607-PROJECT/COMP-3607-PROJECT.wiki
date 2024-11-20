Welcome to the COMP-3607-PROJECT wiki!

* Darrion Nobbee (1 day)
* Jaheim Caesar (1 day)
* Michael Benacia (1 day)
* Caleb Ramdath (2 days)
* Sabrina Kassie (1 day)


6 bonus days will be used.

## INTRODUCTION
### Team Names
* Darrion Nobbee 
* Jaheim Caesar 
* Michael Benacia 
* Caleb Ramdath 
* Sabrina Kassie 

### Project Scope
The creation, implementation, testing, and demonstration of an Automated Judge System 
(AJS) for Object-Oriented Programming 1 assignments. The AJS will automate the 
evaluation of Java assignments, resulting in efficient, objective, and consistent grading. It will 
receive a zipped file containing one or more Java software files, compare their correctness to 
a collection of predefined test cases based on assignment specifications, and produce a 
thorough PDF report. 


### Project Purpose
The purpose of this project is to create an Automated Judge System (AJS) for OOP1 assignments. 
Its goal is to automate the evaluation of Java programming assignments, guaranteeing that 
grading is efficient, consistent, and objective. The AJS meets the requirement for more efficient
assignment handling, faster feedback delivery, and less manual involvement, which benefits both students and instructors.


## ANALYSIS
### Major requirements and Use Cases
This codespace was designed to be run in a JDK 23 environment.
// add in bit about use cases and more information



### Target Students
The Target Students for this application are COMP 2603 ( Object Oriented Programming I ) Students at the University of the West Indies. It serves as the primary basis for which their Assignment 1 ( Design and Implementation of a Basic ChatBot ) would be graded, against a specific set of test cases and rules specified in the Assignment Rubric.


## Design
### Design Patterns Used
Three Design Patterns were used:
* Iterator - Iterator was used when the individual zipped folders from the parent zipped folder was extracted their location paths were copied and placed in an array List to access to compile the files and conduct any grading. 
* Observer - Observer was used to communicate the marks obtained for each test case with the Concrete Observer class (TestResults) collating all marks.
* Strategy - In the assignment the student would have to provide output that would match a certain specifications such as the prompt method in the ChatBot class and interactWithBot method in the ChatBotPlatform class. So, the strategy pattern was employed to encapsulate these multiple approaches. 
// add information about all



### Conformance to SOLID
Throughout the project, specific attention was made to ensure all principles of the SOLID were followed
// Add more infromation about all



### Class Diagram
// Add Diagram

## Implementation
### How to Run
//add Instrctions


### Setup Instructions
/ add more instructions


## Testing and Evaluation
### Test Cases and Suites 
For the purposes of Testing and Evaluating the effectiveness of this Application, 7 distinct Test cases were used, which was tested agaisnt a test suite containing 5 sample submissions.

TestExtractor was deisgned to test the fuctionality of the file extractor aspect of the program, where sample zip student submissions were checked to see if they could be extracted properly. This was done by testing to see if a zip file could be extracted, and if that new directory existed.

TestCompiler was then ran on the extracted submissions. This test case was designed to test if those files submitted could then be compiled. This was done by attempting to compile the code, and returning a value of True or False if it was sucessful.

TestPDF was deigned to evaulate the output being placed into the PDF reguarding the performance of a student. This test case served to evaluate if the output was accurate to the student, and placed in the correct directory

Finally, 4 distinct testing classes were created to test against the Test suite which evaluated student submissions, inorder to determine if the code produced accurately implemented what was conveyed in the Assignment 1 rubric.

All Tests were designed to be ran either indivudally or collectively, buy running them thorugh the Testing Interface integrated into Visual Studio Code.


### Demo video link

//To be added soon when video is posted.