# Exam Class

The `Exam` class is an abstract class representing a generic exam consisting of a list of questions. It provides methods to add questions, set questions, get the number of correct, incorrect, and unanswered questions, calculate the exam score, run the exam, and display the results. This class is meant to be extended by specific exam implementations.

## Fields

- `List<Question> questions`: The list of questions in the exam.

## Methods

### `addQuestion(Question question)`

Adds a question to the exam.

- Parameters:
  - `question`: The question to add to the exam.

### `setQuestions(List<Question> questions)`

Sets the list of questions for the exam.

- Parameters:
  - `questions`: The list of questions to set for the exam.

### `getCorrect()`

Gets the number of correct answers in the exam.

- Returns: The number of correct answers.

### `getIncorrect()`

Gets the number of incorrect answers in the exam.

- Returns: The number of incorrect answers.

### `getUnanswered()`

Gets the number of unanswered questions in the exam.

- Returns: The number of unanswered questions.

### `getScore()`

Calculates the exam score based on correct and incorrect answers.

- Returns: The exam score.

### `runExam()`

Abstract method to be implemented by specific exam implementations. It represents the process of running the exam.

### `showResults()`

Displays the results of the exam, including the number of correct, incorrect, and unanswered questions, and the score. Saves the exam using ExamSaver.

## Author

Adib Sakhawat

## Version

1.0
