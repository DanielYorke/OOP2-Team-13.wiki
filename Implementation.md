# Set Up Requirements
This API requires a Java Integrated Development Environment (IDE) for proper functioning. Examples: 
- Visual Studio Code with Java extensions installed 
- GitHub codespaces (online VS Code with Java Extensions installed). 

# How to Run
### Step 1:

To run the code, simply head to the ‘App’ class and click the option run above the title of the class. 
![1](https://github.com/DanielYorke/OOP2-Team-13/assets/100068619/d256c86c-c2fa-4a0f-bb0d-f5bd2704aff1)

### Step 2:
Wait for the IDE to configure
![2](https://github.com/DanielYorke/OOP2-Team-13/assets/100068619/18764dd3-ef19-4433-8042-af3df15a3d5a)

### Step 3:
A terminal should show up with a prompt to input the name of a zip file.
![3](https://github.com/DanielYorke/OOP2-Team-13/assets/100068619/73a1e2c2-c010-4fd4-9e48-a4a0ccfec265)

### Step 4:
Enter the name of the zip file to be tested.
![4](https://github.com/DanielYorke/OOP2-Team-13/assets/100068619/8b3abf2a-8589-4a2e-b7a1-051f7a6683f5)

### Step 5:

#API DOCUMENTATION

![T1](https://github.com/DanielYorke/OOP2-Team-13/assets/70714890/90344dc0-cf9b-4021-bb22-9a1ad7d283e5)
![image](https://github.com/DanielYorke/OOP2-Team-13/assets/70714890/6b81951f-eab0-48ab-a8f3-b3766c8ad9ae)
![image](https://github.com/DanielYorke/OOP2-Team-13/assets/70714890/37985be3-f6df-49a0-ad6e-ebaadd248ef3)
![image](https://github.com/DanielYorke/OOP2-Team-13/assets/70714890/6f432bcd-8899-4926-8934-03da4543a289)
![image](https://github.com/DanielYorke/OOP2-Team-13/assets/70714890/50d6781a-db6e-45a0-999a-5c4a0f73b099)

Classes and Methods
App.java
public class App
public static void main(String[] args)


Feedback.java
public class FeedBack
public FeedBack(int similarityMetric, double similarity)
public String getTestType()
public String getEvaluationFeedback()

Jaccard.java
public class Jaccard implements SimilarityMetric
public double measure(String p1, String p2)

JaccardEvaluator.java
public class JaccardEvaluator extends ClassEvaluation
public JaccardEvaluator(int currentSimilarityMetric, String file1, String file2, String classTestName)
public void setEvaluator()
JaccardSimilarityChecker.java
public class JaccardSimilarityChecker extends TextSimilarityChecker
public JaccardSimilarityChecker()
public JaccardSimilarityChecker(int similarityMetric) 
public double calculateSimilarity(String text1, String text2)

PdfGenerator.java
public class PdfGenerator
public void createPDF(ArrayList<String> pdfInformation, String name)

ProcessFiles.java
public class ProcessFiles
public ProcessFiles(ArrayList<ClassEvaluation> al, ArrayList<String> file1, String file2)
public void processFiles()

ReadInZipFile.java
public class ReadInZipFile
public static void extractAndProcessStudentSubmissions(String zipFileName, String outputFolder) throws IOException
public static String processStudentSubmission(String submissionPath)

SimilarityMatric.java
public interface SimilarityMetric
public double measure(String s1, String s2)

TextSimilarityChecker.java
public abstract class TextSimilarityChecker
public TextSimilarityChecker(int similarityMetric)
public double evaluate(String filename1, String filename2)
protected abstract double calculateSimilarity(String text1, String text2)
 protected Set<String> tokenize(String text)
