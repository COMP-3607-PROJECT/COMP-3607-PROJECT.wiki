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


## Implementation
### How to Run
//add Instructions


### Setup Instructions
/ add more instructions


## Testing and Evaluation
### Test Cases and Suites 
For the purposes of testing and evaluating the effectiveness of this application, 7 distinct test cases were used, which were tested against a test suite containing 5 sample submissions.

TestExtractor was designed to test the functionality of the file extractor aspect of the program, where sample zip student submissions were checked to see if they could be extracted properly. This was done by testing whether a zip file could be extracted and verifying that the new directory existed.

TestCompiler was then run on the extracted submissions. This test case was designed to test if those files submitted could then be compiled. This was done by attempting to compile the code and returning a value of True or False based on whether it was successful.

TestPDF was designed to evaluate the output being placed into the PDF regarding the performance of a student. This test case served to evaluate whether the output was accurate for the student and placed in the correct directory.

Finally, 4 distinct testing classes were created to test against the test suite, which evaluated student submissions in order to determine if the code produced accurately implemented what was conveyed in the Assignment 1 rubric.

All tests were designed to be run either individually or collectively by running them through the testing interface integrated into Visual Studio Code.


### Demo video link

//To be added soon when video is posted.