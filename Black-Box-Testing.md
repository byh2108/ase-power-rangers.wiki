The main operation is the total_price() function in /toy_system/choose/models.py. This is the function that calculates the total price of a given customer's order. The equivalence partitions essentially consist of testing positive, zero, negative, integer, and non-integer quantities, as well as negative prices.

Valid inputs are considered to be non-negative integer quantities and non-negative float prices.

Invalid inputs have an expected output of -1.

### Equivalence Partitions

(And example test cases)

#### 1. Negative Prices

Item 1 (-$100.00) * 2

Item 2 ($50.00) * 2

Expected Output: -1

#### 2. Negative Integer Quantities

Item 1 ($100.00) * -2

Item 2 ($50.00) * -2

Expected Output: -1

#### 3. Positive Integer Quantities

Item 1 ($100.00) * 2

Item 2 ($50.00) * 2

Expected Output: 300.00

#### 4. Mix of Negative & Positive Integer Quantities

Item 1 ($100.00) * -2

Item 2 ($50.00) * 2

Expected Output: -1

#### 5. Zero Quantities

Item 1 ($100.00) * 0

Item 2 ($50.00) * 0

Expected Output: 0.00

#### 6. Non-Integer Quantities

Item 1 ($100.00) * 2.3

Item 2 ($50.00) * 2.00

Expected Output: 300.00 (program rounds quantities down to nearest integer)