# Design Patterns Used
### 1. Strategy 
JaccardSimilarityChecker.java acting as the Concrete Strategy. 
ClassEvaluation.java acting as the Context. 
TextSimilarityChecker.java acting as the Strategy interface. 

### 2. Template
ClassEvaluation.java as the Abstract Class and JaccardEvaluator.java as the concrete class

### 3. Adapter
ProcessFiles.java adapts the files into a format that works with ClassEvaluation.java