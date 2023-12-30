# TimedExam Class

The `TimedExam` class represents a timed exam, extending the abstract `Exam` class. It allows the user to run the exam with a specified time limit, displaying questions, receiving answers, and showing results. This class can be instantiated with a pre-defined list of questions or an empty list.

## Fields

- `int timeLimit`: The time limit for the timed exam in minutes.

## Constructors

### `TimedExam(List<Question> questions, int timeLimit)`

Constructs a `TimedExam` with a pre-defined list of questions and a time limit.

- Parameters:
  - `questions`: The list of questions for the exam.
  - `timeLimit`: The time limit for the exam in minutes.

### `TimedExam(int timeLimit)`

Constructs a `TimedExam` with a time limit and an empty list of questions.

- Parameters:
  - `timeLimit`: The time limit for the exam in minutes.

## Methods

### `runExam()`

Runs the timed exam by displaying questions, receiving answers within the time limit, and showing results.

## Author

Adib Sakhawat

## Version

1.0
