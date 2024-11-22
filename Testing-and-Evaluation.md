# Test Cases and Suites 
For the purposes of Testing and Evaluating the effectiveness of this Application, 7 distinct Test cases were used, which was tested agaisnt a test suite containing 5 sample submissions.

## Test Suite for Evaulating System Perfomance
TestExtractor was deisgned to test the fuctionality of the file extractor aspect of the program, where sample zip student submissions were checked to see if they could be extracted properly. This was done by testing to see if a zip file could be extracted, and if that new directory existed.
```Java
  @Test  //Test a valid submission against the extractor, and compares if the output file is created, meaning the file was exctracted sucessfully
    public void testValidCompile() throws IOException {
        File testSub = new File("demo\\src\\test\\java\\com\\example\\Jaheim_Caesar_816035438_A1.zip");
        String dirLoc = "demo\\src\\test\\java\\com\\example\\Jaheim_Caesar_816035438_A1_extracted";
        
        ZipExtractor.extractSubmissionZip(testSub.getPath(), dirLoc);
        boolean result =Compiler.compile(dirLoc);
        assertTrue(result,"Compilation Failed");
    }
```


TestCompiler was then ran on the extracted submissions. This test case was designed to test if those files submitted could then be compiled. This was done by attempting to compile the code, and returning a value of True or False if it was sucessful.

```Java
@Test  //Test a valid submission against the compiler, observes if the class was sucessfully compiled thorugh the compile method
    public void testValidCompile() throws IOException {
        File testSub = new File("demo\\src\\test\\java\\com\\example\\Jaheim_Caesar_816035438_A1.zip");
        String dirLoc = "demo\\src\\test\\java\\com\\example\\Jaheim_Caesar_816035438_A1_extracted";
        
        ZipExtractor.extractSubmissionZip(testSub.getPath(), dirLoc);
        boolean result =Compiler.compile(dirLoc);
        assertTrue(result,"Compilation Failed");
    }

```

TestPDF was deigned to evaulate the output being placed into the PDF reguarding the performance of a student. This test case served to evaluate if the output was accurate to the student, and placed in the correct directory

Finally, 4 distinct testing classes were created to test against the Test suite which evaluated student submissions, inorder to determine if the code produced accurately implemented what was conveyed in the Assignment 1 rubric.

All Tests were designed to be ran either indivudally or collectively, buy running them thorugh the Testing Interface integrated into Visual Studio Code.

## Test Sample Data
Jaheim’s Assignment 1 from COMP 2603 serves as the basis for the 5 sample data from which all were created.  Jahiem Ceaser’s assignment represented a fully working assignment, Nicholas Mendez expressed an empty assignment, and Caleb Ramdath, Jane Doe, and John Doe were all sample assignments derived from Jahiem’s Assignment


# Demo video link

//To be added soon when video is posted.