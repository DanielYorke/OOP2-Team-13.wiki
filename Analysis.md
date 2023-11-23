# Major Requirements
The major requirements of the project are:
* a computer
* internet connection
* assignment rubric
* zipped files
* a spec to compare 

***

# Use Cases
## First Use Case
_Use Case:_ Completely Correct Submission\n

_Actor(s):_ Student _(initiator)_, Lecturer

_Type:_ primary and essential

_Purpose:_ Process and grade an assignment submission

_Overview:_ A student submits a zipped folder of their assignment via the submission box. The submission is then downloaded by the lecturer. The lecturer enters the location of where the folder is stored. The submission is assessed based on the assignment requirements and a feedback report is generated. The report is uploaded, and the submission is marked as graded.

_Typical Course of Action:_

| Actor Action  | System Response |
| ------------- | ------------- |
| 1. This use case begins when the student submits a zipped file of their assignment into the submission box.  | |
| 2. The lecturer downloads the submission  | 3. A request to enter the location of the downloaded submission is made by the system.  |
| 4. The lecturer enters the location where the folder is stored.  | 5. The system verifies the location of the folder.  |
| | 6. The folder is unzipped, and the system stores the files.  |
| | 7. A series of tests are carried out based on the assignment rubric by the system.  |
| | 8. The results are logged, and a feedback report indicating that ‘all the tests passed’ is created.  |
| | 9. A message is displayed stating the report was successfully created. The report is stored in the same location as the extracted files.  |
| 10. The lecture uploads the feedback report, and the submission is marked as graded with a perfect score.  | |

Alternatives:-

***Line 5:*** if the location of the folder is invalid then an error message is displayed.

***Line 9:*** if the feedback report was not successfully created, an error message is displayed.

## Second Use Case
_Use Case:_ Partially Correct Submission\n

_Actor(s):_ Student _(initiator)_, Lecturer

_Type:_ primary and essential

_Purpose:_ Process and grade an assignment submission

_Overview:_ A student submits a zipped folder of their assignment via the submission box. The submission is then downloaded by the lecturer. The lecturer enters the location of where the folder is stored. The submission is assessed based on the assignment requirements and a feedback report is generated. The report is uploaded, and the submission is marked as graded.

_Typical Course of Action:_

| Actor Action  | System Response |
| ------------- | ------------- |
| 1. This use case begins when the student submits a zipped file of their assignment into the submission box.  | |
| 2. The lecturer downloads the submission  | 3. A request to enter the location of the downloaded submission is made by the system.  |
| 4. The lecturer enters the location where the folder is stored.  | 5. The system verifies the location of the folder.  |
| | 6. The folder is unzipped, and the system stores the files.  |
| | 7. A series of tests are carried out based on the assignment rubric by the system.  |
| | 8. The results are logged, and a feedback report is created indicating which of the test passed and which did not.  |
| | 9. A message is displayed stating the report was successfully created. The report is stored in the same location as the extracted files.  |
| 10. The lecture uploads the feedback report, and the submission is marked as graded with a score based on the number of tests passed.  | |

Alternatives:-

***Line 5:*** if the location of the folder is invalid then an error message is displayed.

***Line 9:*** if the feedback report was not successfully created, an error message is displayed.

## Third Use Case
_Use Case:_ Completely Incorrect Submission\n

_Actor(s):_ Student _(initiator)_, Lecturer

_Type:_ primary and essential

_Purpose:_ Process and grade an assignment submission

_Overview:_ A student submits a zipped folder of their assignment via the submission box. The submission is then downloaded by the lecturer. The lecturer enters the location of where the folder is stored. The submission is assessed based on the assignment requirements and a feedback report is generated. The report is uploaded, and the submission is marked as graded.

_Typical Course of Action:_

| Actor Action  | System Response |
| ------------- | ------------- |
| 1. This use case begins when the student submits a zipped file of their assignment into the submission box.  | |
| 2. The lecturer downloads the submission  | 3. A request to enter the location of the downloaded submission is made by the system.  |
| 4. The lecturer enters the location where the folder is stored.  | 5. The system verifies the location of the folder.  |
| | 6. The folder is unzipped, and the system stores the files.  |
| | 7. A series of tests are carried out based on the assignment rubric by the system.  |
| | 8. The results are logged, and a feedback report indicating that ‘All the tests failed’ is created.  |
| | 9. A message is displayed stating the report was successfully created. The report is stored in the same location as the extracted files.  |
| 10. The lecture uploads the feedback report, and the submission is marked as graded with a failing score of zero.  | |

Alternatives:-

***Line 5:*** if the location of the folder is invalid then an error message is displayed.

***Line 9:*** if the feedback report was not successfully created, an error message is displayed.
***

# Target Students
The target students of the project are those enrolled in the Object-Oriented Programming I course.