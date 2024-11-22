
## Design Patterns Used

***

The following three Design Patterns were used:
1) Iterator
2) Observer
3) Strategy

## Iterator 
The iterator pattern was implemented by Darrion Nobbee. 
Iterator is a behavioral design pattern that lets you traverse elements of a collection without exposing its underlying representation. 
The iterator pattern was used to traverse the paths of the individual folders that were extracted from the parent zipped folder. Their paths were copied and placed in an array List to access for compilation and further testing. ZipExtractor is the concrete collection and is used to unzip the submission.zip folder uploaded and then extract the java files and place them in new folders in the parent file. It then proceeds to add the paths of the new folders to an ArrayList created. It then creates the Iterator to be used in the FileChooserDemo.

### Benefits  

- Iterator implements the Single Responsibility and Open Closed Principles
- The pattern gives easy code to understand and easy code to test.
- The iterator provided one primary method for fetching elements of the collection.
- Iterator Patter also makes it easier to scale this project to iterate through other files in a file directory.

Iterator in Project:
* [ZipExtractor](demo/src/main/java/com/example/ZipExtractor.java)
* [DirectoryIterator](demo/src/main/java/com/example/DirectoryIterator.java)
* [FileExplorerIterator](demo/src/main/java/com/example/FileExplorerIterator.java)
* [ExplorerCollection](demo/src/main/java/com/example/ExplorerContainer.java)

![image](https://github.com/user-attachments/assets/3fb1cfae-5dca-491d-bfbd-840b93049618)


Concrete Iterator

`
 public DirectoryIterator(List<String> directoryList) {
        this.directoryList = new ArrayList<>(directoryList);
        this.currentIndex = 0;
    }

    public boolean hasNext() {
        return currentIndex < directoryList.size();
    }

    public String next() {
        if (hasNext()) {
            return directoryList.get(currentIndex++);
        }
        return null;
    }`

Collection Interface
`
    public interface ExplorerCollection {

        public DirectoryIterator createDirectoryIterator();

     }
`
Iterator Interface
`
    public interface FileExplorerIterator {
        public boolean hasNext();

        public String next();
     } 
`
ZipExtractor - Concrete Collection 
`   
       
         private static List<String> studentDirectories;

        public ZipExtractor() {
            studentDirectories = new ArrayList<>();
         }
        //Zip extractor logic
       public DirectoryIterator createDirectoryIterator() {
            return new DirectoryIterator(studentDirectories);
       }

`
***

## Observer 

Observer was used to communicate the marks obtained for each test case with the Concrete Observer class (TestResults) collating all marks.
Observer in Project:
* [TestSubject](demo/src/main/java/com/example/TestSubject.java)
* [TestResultsObserver](demo/src/main/java/com/example/TestResultsObserver.java)
* [TestRunner](demo/src/main/java/com/example/TestRunner.java)
* [TestResults](demo/src/main/java/com/example/TestResults.java)

Subject interface
`   
void signal(int marks, String feedback);
    void attach(TestResultObserver t);
    void detach(TestResultObserver t);
`

Observer interface
`
void update(int marks, String feedback, String testName);
`

Concrete Subject
`
public void attach(TestResultObserver t){
        if( testResultObserver == null)
            testResultObserver = t;
    }
 public void detach(TestResultObserver t){
        if(testResultObserver == t)
            testResultObserver = null;
    }
    public void signal(int marks, String feedback){
        testResultObserver.update(marks, feedback, this.getClass().getSimpleName());
    }
`

Concrete Observer
`
public void update(int marks, String feedback, String testName){
        this.marks.add(marks);
        this.feedback.add(feedback);
        testNames.add(testName);
    }
`
### Benefits
- Flexible and reuseable
- The pattern allows for loose coupling 

## Strategy 
In the assignment the student would have to provide output that would match a certain specifications such as the prompt method in the ChatBot class and interactWithBot method in the ChatBotPlatform class. So, the strategy pattern was employed to encapsulate these multiple approaches. 
Strategy in project:
* [ValidOutputStrategy](demo/src/main/java/com/example/validoutput/ValidOutputStrategy.java)
* [ValidChatBotsList](demo/src/main/java/com/example/validoutput/ValidChatBotsList.java)
* [ValidHelloWorld](demo/src/main/java/com/example/validoutput/ValidHelloWorld.java)
* [ValidInteractions](demo/src/main/java/com/example/validoutput/ValidInteractions.java)
* [ValidResponses](demo/src/main/java/com/example/validoutput/ValidResponses.java)

Abstraction
`
public interface ValidOutputStrategy {
    public boolean isValidOutput(String output);
}
`

Context
`
public void setStrategy(ValidOutputStrategy strategy){
        validOutputStrategy = strategy;
    }
`

Implementations
`
public boolean isValidOutput(String output){
        if(output == null){
            return false;
        }
        output = output.replaceAll("\\s+", "");
        List<String> expectedBots = Arrays.asList("ChatGPT-3.5", "LLaMa", "Mistral7B", "Bard", "Claude", "Solar");
        Set<String> foundBots = new HashSet<>();
        String botPattern = "BotNumber:\\d+ChatBotName:([\\w\\-.]+)NumberMessagesUsed:\\d+";
        Pattern pattern = Pattern.compile(botPattern);
        Matcher matcher = pattern.matcher(output);
        while (matcher.find()) {
            String botName = matcher.group(1);
            foundBots.add(botName);
        }
        return foundBots.containsAll(expectedBots);
    }
public boolean isValidOutput(String output){
        return output.startsWith("Hello World!");
    }
`

### Benefits




### Conformance to SOLID
Throughout the project, specific attention was made to ensure all principles of the SOLID were followed. Single Responsibility principle and Open Close Principle were adhered to by using the design patterns.



### Class Diagram
![image](https://github.com/user-attachments/assets/e714997e-4342-44f8-a1a3-c844f57c5c46)

### PDF Generator
`
   public class TestResultsPDFGenerator {

    public static void generatePDF(TestResults[] testResultsArray, String outputFilePath) throws DocumentException, IOException {
        Document document = new Document();
        FileOutputStream fos = null;
        
        try {
            fos = new FileOutputStream(outputFilePath);
            PdfWriter.getInstance(document, fos);
            document.open();
            
            document.add(new Paragraph("Test Results Report"));
            document.add(new Paragraph("\n"));

            for (TestResults testResults : testResultsArray) {
                String resultString = testResults.toString();

                for (String line : resultString.split("\n")) {
                    document.add(new Paragraph(line));
                }
                document.add(new Paragraph("\n"));
            }
        } finally {
            if (document.isOpen()) {
                document.close();
            }
            if (fos != null) {
                fos.close();
            }
        }
    }
  }

`
The Java code defines a class, TestResultsPDFGenerator, for creating PDF reports of test results.
It uses the iText library (com.lowagie.text) for PDF generation.

The generatePDF method:
* Takes an array of TestResults objects and an output file path as inputs.
* Initializes a Document object to represent the PDF content.
* Uses a FileOutputStream to write the PDF file.
* The PDF starts with the title "Test Results Report."

The method iterates through the TestResults array:
* Converts each test result to a string using the toString method.
* Splits the string into lines and adds each line as a paragraph in the PDF.
* Inserts a blank line between test results for spacing.
* Finally, the Document and FileOutputStream are closed in a finally block to ensure proper resource cleanup, even if an error occurs


