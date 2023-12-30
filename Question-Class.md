# Question Class

The `Question` class is a base class for representing a question. Subclasses must implement the abstract methods `checkAnswer(String)` and `show()`. This class provides methods to check if an answer is correct, determine if the question has been answered, and retrieve the given and correct answers.

## Fields

- `public double answer`: The correct answer to the question.
- `double givenAnswer`: The answer provided by the user.

## Methods

### `isCorrect()`

Checks if the given answer is correct.

- Returns: `true` if the answer is correct within a tolerance of 0.01, `false` otherwise.
- Throws: `NullPointerException` if the answer is not a number.

### `isAnswered()`

Checks if the question has been answered.

- Returns: `true` if the question has been answered, `false` otherwise.

### `getGivenAnswer()`

Gets the given answer as a string.

- Returns: The given answer as a string.

### `getCorrectAnswer()`

Gets the correct answer as a string.

- Returns: The correct answer as a string.

### `checkAnswer(String givenAnswer)`

Abstract method to check the provided answer.

### `show()`

Abstract method to display the question.

## Author

Adib Sakhawat

## Version

1.0
