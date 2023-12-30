# SubtractionQuestion Class

Represents a question related to subtraction. This class extends the `Question` class and provides functionality to generate subtraction questions with random numbers.

## Fields

- `private double number1`: The minuend in the subtraction operation.
- `private double number2`: The subtrahend in the subtraction operation.

## Constructors

### `SubtractionQuestion(double number1, double number2)`

Constructs a subtraction question with specified numbers.

- Parameters:
  - `number1`: The minuend.
  - `number2`: The subtrahend.

### `SubtractionQuestion()`

Constructs a random subtraction question with numbers generated between 10 and 10000 (inclusive). The subtrahend is generated to be between 10 and the value of the minuend.

## Methods

### `checkAnswer(String givenAnswer)`

Checks the provided answer for correctness.

- Parameters:
  - `givenAnswer`: The answer provided by the user.
- Throws:
  - `NumberFormatException`: If the provided answer is not a valid number.

### `show()`

Displays the subtraction question.

## Author

Adib Sakhawat

## Version

1.0
