# ExamSaver Class

The `ExamSaver` class is responsible for managing exam results, including saving, displaying, and deleting exam history records.

## Author
Adib Sakhawat

## Version
1.0

## Methods

### `getInstance()`
Gets the singleton instance of the ExamSaver.

- Returns: The singleton instance of the ExamSaver.

### `checkAndCreateFolder()`
Checks and creates the necessary folder and file structure for storing exam history data.

### `saveExam(Exam e)`
Saves exam results to the exam history file.

- Parameters:
  - `e`: The exam whose results need to be saved.

### `showHistory()`
Displays exam history by reading and presenting data from the exam history file.

### `deleteHistory()`
Deletes the exam history file.

## Constants

- `String drive = "C:\\"`: The drive where exam history data is stored.
- `String folder = "solvishR\\"`: The folder where exam history data is stored.
- `String file = "exam.txt"`: The file where exam history data is stored.

## Usage

```java
// Example usage of ExamSaver
ExamSaver examSaver = ExamSaver.getInstance();
examSaver.checkAndCreateFolder();
examSaver.saveExam(myExam);
examSaver.showHistory();
examSaver.deleteHistory();
```
