# BOOK 1, CHAPTER 2: Variables and Types

## Goal
By the end of this chapter you can store information in a variable, pick the right type for it, and predict what a program prints after values change.

## The core idea
A variable is a labelled box that holds one value. The label is the name. The value is what is inside. The type is the kind of thing the box is allowed to hold.

See the diagram file `ch2_variables.svg`.

## Rule 1: Create a variable with a type, a name, and a value

```dart
int age = 21;
String name = 'Nathanael';
double height = 1.75;
bool isStudent = true;
```

Read each line as: "Make a box of this type, call it this name, put this value in it."

## Rule 2: The four basic types

| Type | Holds | Example |
|------|-------|---------|
| int | Whole numbers | 7, -3, 1000 |
| double | Numbers with decimals | 3.14, 0.5 |
| String | Text, in quotes | 'hello' |
| bool | Only true or false | true |

Why types exist: they stop mistakes. Dart will refuse to put text into an int box, because arithmetic on text makes no sense.

## Rule 3: A variable can change, but only to the same type

```dart
int score = 10;
score = 15;        // fine, still an int
score = 'high';    // ERROR, text cannot go in an int box
```

Assignment (`=`) means: work out the right side first, then put the result in the box on the left.

## Rule 4: var lets Dart pick the type
```dart
var city = 'Harare';
```
Dart sees text, so the box becomes a String box permanently. It is not "any type". It is "Dart works out the type for me, once".

## Rule 5: final and const mean "cannot change"
```dart
final String course = 'Computer Science';
```
Use `final` when a value is set once and never changes. If you try to reassign it, Dart gives an error.

## Rule 6: Put variables inside text with $
```dart
String name = 'Nathanael';
int age = 21;
print('$name is $age years old');
```
Output: `Nathanael is 21 years old`. For calculations, wrap them: `${age + 1}`.

## Tracing with variables
Use a table with one column per variable and one row per line. Update the value each time it changes.

```dart
void main() {
  int a = 5;
  int b = 2;
  a = a + b;
  b = a - b;
  print('$a $b');
}
```

| After line | a | b |
|------------|---|---|
| int a = 5; | 5 | - |
| int b = 2; | 5 | 2 |
| a = a + b; | 7 | 2 |
| b = a - b; | 7 | 5 |

Output: `7 5`.

## How to redraw the diagram by hand
1. Draw four rectangles in a row. These are boxes.
2. Above each box, write its name (age, name, height, isStudent).
3. Inside each box, write its value (21, 'Nathanael', 1.75, true).
4. Below each box, write its type (int, String, double, bool).
5. Draw a lock symbol next to any box declared `final`.

## Common mistakes
1. Putting text in an int or double box.
2. Using a variable before creating it.
3. Forgetting quotes around text: `String x = hello;` fails, `'hello'` works.
4. Writing `=` when you mean "is equal to". In comparisons Dart uses `==`.

## Exercises
1. Create variables for your name, age, city, and whether you are a student. Print one sentence using all four.
2. Trace this and write the final output:
```dart
void main() {
  int x = 4;
  int y = 10;
  x = y - x;
  y = x * 2;
  print('$x $y');
}
```
3. Which line is an error, and why?
```dart
int count = 3;
String label = 'items';
count = label;
```
4. Why would you choose `final` for a student's birth year?

## Answer key
1. Example: `String name='Nathanael'; int age=21; String city='Harare'; bool student=true; print('$name, $age, $city, $student');`
2. x = 10 - 4 = 6, then y = 6 * 2 = 12. Output: `6 12`.
3. `count = label;` because a String cannot go into an int box.
4. A birth year never changes, so `final` protects it from accidental edits.
