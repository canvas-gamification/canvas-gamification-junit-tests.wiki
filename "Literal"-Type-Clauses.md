# `StringLiteral`
This clause is intended to be used when there is a constant section of text that is part of the program's output that you want to separate from the rest of the sentence.
## Parameters
| Name | Type | Description
| :--- | --- | --- |
| `text` | `String` | The case-sensitive regex text that needs to be matched in the final sentence|
| `name` (optional) | `String` | Name that can be used to retrieve the value during testing|

## Example Usage
### Without name
```java
public Clause[] testSentence() {
    return new Clause[]{
        new StringLiteral("This is a simple test.")
    };
}
```
### With name
```java
public Clause[] testSentence() {
    return new Clause[]{
        new StringLiteral("This is a simple test.", "exampleText")
    };
}
```
where `exampleText` is the name for the StringLiteral.

# `IntegerLiteral`
This clause is intended to be used when there is an integer that is part of the program's output that you want to separate from the rest of the sentence.
## Parameters
| Name | Type | Description
| :--- | --- | --- |
| `value` | `int` | The integer that needs to be matched in the final sentence|
| `name` (optional) | `String` | Name that can be used to retrieve the value during testing|

## Example Usage
### Without name
```java
public Clause[] testSentence() {
    return new Clause[]{
        new IntegerLiteral(42)
    };
}
```
### With name
```java
public Clause[] testSentence() {
    return new Clause[]{
        new IntegerLiteral(42, "number1")
    };
}
```
where `number1` is the name for the IntegerLiteral.