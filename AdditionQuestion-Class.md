# AdditionQuestion Class

Represents a question related to addition. This class extends the `Question` class and provides functionality to generate addition questions with random numbers.

## Fields

- `private double number1`: The first number in the addition operation.
- `private double number2`: The second number in the addition operation.

## Constructors

### `AdditionQuestion(double number1, double number2)`

Constructs an addition question with specified numbers.

- Parameters:
  - `number1`: The first number.
  - `number2`: The second number.

### `AdditionQuestion()`

Constructs a random addition question with numbers generated between 10 and 10000 (inclusive).

## Methods

### `checkAnswer(String givenAnswer)`

Checks the provided answer for correctness.

- Parameters:
  - `givenAnswer`: The answer provided by the user.
- Throws:
  - `NumberFormatException`: If the provided answer is not a valid number.

### `show()`

Displays the addition question.

## Author

Adib Sakhawat

## Version

1.0
