# Your Two-Book Plan

## Why two books
Flutter is written in a language called Dart. If Dart is weak, Flutter feels like magic you cannot fix. So:

- **Book 1: Dart and Programming Thinking** (about 120 pages). Teaches how to read and write code.
- **Book 2: Flutter From Zero to a Real App** (about 180 pages). Builds apps using what Book 1 taught.

End goal: you can read any piece of Flutter code, explain what it does, and fix it when it breaks.

## Book 1 contents
1. How a program runs (this file contains Chapter 1)
2. Variables and types
3. Decisions: if, else, switch
4. Loops
5. Functions
6. Lists, sets, maps
7. Classes and objects
8. Inheritance and interfaces
9. Null safety
10. Async: Future, await, streams
11. Errors and exceptions
12. Reading other people's code (a skill, not a talent)

## Book 2 contents
1. Setup and your first running app
2. Widgets: everything is a widget
3. Layout: Row, Column, Stack
4. Stateless vs stateful widgets
5. Navigation
6. Forms and input
7. Lists and scrolling
8. State management (Provider)
9. Local storage (offline-first basics)
10. Talking to a backend (PocketBase)
11. Testing
12. Building and shipping the btb_app demo

## Rules every chapter follows
1. State the goal in one sentence before any detail.
2. Teach the rule, show why it works, then apply it step by step.
3. Every diagram comes with steps to redraw it by hand.
4. Every chapter ends with exercises and an answer key.

---

# BOOK 1, CHAPTER 1: How a Program Runs

## Goal
By the end of this chapter you can predict, line by line, what a tiny program prints, without running it.

## The core idea
A program is a list of instructions. The computer reads them from top to bottom, one at a time, and does exactly what each says. It never guesses and never skips.

## Rule 1: Order matters
The computer starts at the first line of `main()` and moves down.

```dart
void main() {
  print('A');
  print('B');
  print('C');
}
```

Output:
```
A
B
C
```

Why it works: each `print` is one instruction. The computer finishes one before starting the next.

## Rule 2: Every instruction ends in a semicolon
The `;` tells Dart where one instruction ends. Forgetting it is the most common beginner error. The error message will mention "Expected ';'". Add it and rerun.

## Rule 3: Curly braces group instructions
`{ ... }` wraps a block. `main()` is the block Dart runs first.

## Tracing: the skill that replaces talent
Tracing means pretending to be the computer. Follow these steps on any program:

1. Draw a table with two columns: "Line" and "What happens".
2. Start at the first line inside `main()`.
3. Write what that line does.
4. Move to the next line and repeat.
5. Stop at the closing brace.

Example program:

```dart
void main() {
  print('Start');
  print(2 + 3);
  print('End');
}
```

| Line | What happens |
|------|--------------|
| print('Start'); | Shows: Start |
| print(2 + 3); | Computes 5, shows: 5 |
| print('End'); | Shows: End |

Output: Start, 5, End.

## Diagram: the flow of a program

```
  main() begins
       |
       v
  [ line 1 ]  -->  does its job
       |
       v
  [ line 2 ]  -->  does its job
       |
       v
  [ line 3 ]  -->  does its job
       |
       v
  main() ends
```

### How to redraw it by hand
1. Draw a rounded box at the top. Write "main() begins".
2. Draw an arrow pointing down.
3. Draw a rectangle. Write "line 1". Add an arrow to the right labelled "does its job".
4. Draw another downward arrow, then repeat for line 2 and line 3.
5. Finish with a rounded box labelled "main() ends".

## Common mistakes
1. Missing semicolon.
2. Forgetting `main()`: Dart has nowhere to start.
3. Mismatched braces: every `{` needs a `}`.

## Exercises
1. Write a program that prints your name, then your course, then your city, on three lines.
2. Trace this and write the output:
```dart
void main() {
  print(10 - 4);
  print('Done');
  print(3 * 3);
}
```
3. This program has two errors. Find them:
```dart
void main() {
  print('Hello')
  print('World');
```

## Answer key
1. Example: `print('Nathanael'); print('Computer Science'); print('Harare');` inside `main()`, each ending with a semicolon.
2. Output: 6, Done, 9.
3. The first `print` is missing a semicolon, and the closing `}` for `main()` is missing.
