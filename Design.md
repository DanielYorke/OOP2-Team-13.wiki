# Design Patterns Used
### 1. Strategy 
JaccardSimilarityChecker.java acting as the Concrete Strategy. 
ClassEvaluation.java acting as the Context. 
TextSimilarityChecker.java acting as the Strategy interface. 

### 2. Template
ClassEvaluation.java as the Abstract Class and JaccardEvaluator.java as the concrete class

### 3. Adapter
ProcessFiles.java adapts the files into a format that works with ClassEvaluation.java


# Conformance to SOLID
### Single Responsibility Principle (SRP)
Not fully conformed, there are instances of methods and classes having more than one responsibility. Such as the ReadInZipFile class, its first method extracts and processes student submissions. But the Feedback class does conform in that all it does is provide and fetch feedback for the output

### Open-Closed Principle (OCP)
The abstract class TextSimilarityChecker is open to extension for other text similarity algorithms and it does not have any methods laying around to be edited later.

### Liskov Substitution Principle (LSP)
There are no real supertypes that can be instantiated as they are abstract. Just their concrete classes.

### Interface Segregation Principle (ISP)
Seems fully conformed in regards to the fact that while there is only one interface it does not force anything to have dead methods. An argument can be made that there should be more methods however.

### Dependency Inversion Principle (DIP)
There aren’t any situations within the code where a supertype relies on a subtype. Subtypes found rely on their abstractions.

# Class Diagram

![Team13-ClassDiagram](https://github.com/DanielYorke/OOP2-Team-13/assets/100068619/cf198f3c-f4f1-4ae3-a328-7a5892fcb198)
