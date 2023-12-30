# MultiplicationQuestion Class

Represents a question related to multiplication. This class extends the `Question` class and provides functionality to generate multiplication questions with random numbers.

## Fields

- `private double number1`: The first number in the multiplication operation.
- `private double number2`: The second number in the multiplication operation.

## Constructors

### `MultiplicationQuestion(double number1, double number2)`

Constructs a multiplication question with specified numbers.

- Parameters:
  - `number1`: The first number.
  - `number2`: The second number.

### `MultiplicationQuestion()`

Constructs a random multiplication question with numbers generated between 10 and 10000 (inclusive).

## Methods

### `checkAnswer(String givenAnswer)`

Checks the provided answer for correctness.

- Parameters:
  - `givenAnswer`: The answer provided by the user.
- Throws:
  - `NumberFormatException`: If the provided answer is not a valid number.

### `show()`

Displays the multiplication question.

## Author

Adib Sakhawat

## Version

1.0
