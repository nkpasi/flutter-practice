# BOOK 1, CHAPTER 3: Decisions (if, else, switch)

## Goal
By the end of this chapter you can write code that chooses between actions, and trace which branch runs for any given value.

## The core idea
So far the computer ran every line, top to bottom. A decision lets it skip some lines. The computer asks a yes or no question. If the answer is yes it runs one block. If no, it runs another or nothing.

See the diagram file `ch3_decision_flow.svg`.

## Rule 1: A condition is a question that has a bool answer
A condition always produces `true` or `false`. You build conditions with comparison operators.

| Operator | Meaning | Example | Result |
|----------|---------|---------|--------|
| == | equal to | 5 == 5 | true |
| != | not equal to | 5 != 5 | false |
| > | greater than | 7 > 3 | true |
| < | less than | 7 < 3 | false |
| >= | greater or equal | 4 >= 4 | true |
| <= | less or equal | 4 <= 3 | false |

Warning: `=` stores a value. `==` asks a question. Mixing them up is the most common decision error.

## Rule 2: if runs a block only when the condition is true

```dart
int mark = 72;
if (mark >= 50) {
  print('Pass');
}
```

Steps the computer follows:
1. Evaluate `mark >= 50`. With mark = 72 this is true.
2. Because it is true, run the block inside the braces.
3. If it were false, skip the block entirely.

## Rule 3: else runs when the condition is false

```dart
if (mark >= 50) {
  print('Pass');
} else {
  print('Fail');
}
```

Exactly one of the two blocks runs. Never both, never neither.

## Rule 4: else if chains several questions
Dart checks them from top to bottom and runs the first one that is true, then skips the rest.

```dart
int mark = 72;
if (mark >= 75) {
  print('Distinction');
} else if (mark >= 60) {
  print('Credit');
} else if (mark >= 50) {
  print('Pass');
} else {
  print('Fail');
}
```

Output for 72: `Credit`. Why: 72 >= 75 is false, so move on. 72 >= 60 is true, so print Credit and stop checking.

Order matters. If you put `mark >= 50` first, every pass would print "Pass", even 90, because it is checked first and true. Always put the strictest condition first.

## Rule 5: Combine conditions with && and ||

| Symbol | Meaning | True when |
|--------|---------|-----------|
| && | and | both sides are true |
| \|\| | or | at least one side is true |
| ! | not | flips true and false |

```dart
int age = 20;
bool hasId = true;
if (age >= 18 && hasId) {
  print('Allowed in');
}
```

## Rule 6: switch compares one value against fixed options

```dart
String day = 'Sat';
switch (day) {
  case 'Sat':
  case 'Sun':
    print('Weekend');
    break;
  case 'Mon':
    print('Back to work');
    break;
  default:
    print('Midweek');
}
```

Use `switch` when one variable is compared with many exact values. Use `if` for ranges like `mark >= 60`. The `default` block runs when no case matches.

## Tracing decisions
Use a table with a column for the condition result.

```dart
void main() {
  int x = 8;
  if (x > 10) {
    print('A');
  } else if (x > 5) {
    print('B');
  } else {
    print('C');
  }
  print('D');
}
```

| Line | Condition | Result | Action |
|------|-----------|--------|--------|
| if (x > 10) | 8 > 10 | false | skip block A |
| else if (x > 5) | 8 > 5 | true | print B |
| else | not checked | n/a | skipped |
| print('D') | none | n/a | print D |

Output: `B` then `D`. Note that `D` is outside the chain, so it always runs.

## How to redraw the diagram by hand
1. Draw a rounded box at the top labelled "Start".
2. Draw an arrow down to a diamond. Write the condition inside, for example "mark >= 50?".
3. From the diamond draw two arrows: one labelled "yes" to the left, one labelled "no" to the right.
4. At the end of the "yes" arrow draw a rectangle: print 'Pass'. At the end of "no" draw a rectangle: print 'Fail'.
5. Draw arrows from both rectangles down to one rounded box labelled "Continue".

## Common mistakes
1. Using `=` instead of `==`.
2. Putting a loose condition before a strict one in an else if chain.
3. Forgetting `break` in a switch case that has code.
4. Missing braces, so only one line belongs to the if.

## Exercises
1. Write a program that stores a temperature and prints "Cold" if below 15, "Warm" if 15 to 25, and "Hot" above 25.
2. Trace and give the output:
```dart
void main() {
  int a = 12;
  if (a % 2 == 0) {
    print('even');
  } else {
    print('odd');
  }
  if (a > 10 && a < 12) {
    print('in range');
  }
  print('end');
}
```
(Hint: `%` gives the remainder after division.)
3. Why is this chain wrong, and how do you fix it?
```dart
if (mark >= 50) { print('Pass'); }
else if (mark >= 75) { print('Distinction'); }
```
4. Write a switch on a variable `grade` that prints "Excellent" for 'A', "Good" for 'B', and "Try again" for anything else.

## Answer key
1. Example: `if (t < 15) {print('Cold');} else if (t <= 25) {print('Warm');} else {print('Hot');}`
2. 12 % 2 is 0, so `even`. For the second if, 12 > 10 is true but 12 < 12 is false, so && is false and nothing prints. Then `end`. Output: even, end.
3. Any mark of 50 or more matches the first condition, so the Distinction branch can never run. Fix by checking `mark >= 75` first.
4. Example: `switch (grade) { case 'A': print('Excellent'); break; case 'B': print('Good'); break; default: print('Try again'); }`
