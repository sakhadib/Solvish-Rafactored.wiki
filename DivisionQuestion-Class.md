# DivisionQuestion Class

Represents a question related to division. This class extends the `Question` class and provides functionality to generate division questions with random numbers.

## Fields

- `private double number1`: The dividend in the division operation.
- `private double number2`: The divisor in the division operation.

## Constructors

### `DivisionQuestion(double number1, double number2)`

Constructs a division question with specified numbers.

- Parameters:
  - `number1`: The dividend.
  - `number2`: The divisor.

### `DivisionQuestion()`

Constructs a random division question with numbers generated between 10 and 10000 (inclusive). The divisor is generated to be between 10 and the value of the dividend.

## Methods

### `checkAnswer(String givenAnswer)`

Checks the provided answer for correctness.

- Parameters:
  - `givenAnswer`: The answer provided by the user.
- Throws:
  - `NumberFormatException`: If the provided answer is not a valid number.

### `show()`

Displays the division question.

## Author

Adib Sakhawat

## Version

1.0
