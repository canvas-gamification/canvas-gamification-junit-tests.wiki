## Injections
For an example of how to use injections in input tests refer to (https://github.com/canvas-gamification/canvas-gamification-junit-tests/pull/54)
## Minor Issues
### Question Type Notation
Make sure to place a comment under the test class declaration to signify what type of question it is testing. The format of doing so will be:
```java
public class ExampleTest extends BaseTest {
// <Question_Type>
...
}
```
Where `Question_Type` must be one of these:
- `Parsons`
- `Parsons with distractors`
- For Java questions, omit the question type comment entirely

### About Assert Messages
Make sure your assert messages are grammatically sound sentences, that are written in good English, and end with punctuations.

### IntelliJ formatting
Make sure to use `CTRL+ALT+L` to autoformat all of your files before committing changes to ensure consistency.

### Use of Delta
When we use delta in assert equals to compare decimals try to constrain the delta value to be `10^n` where `n` is the number of decimal places expected in the question.
For example, if the expected decimal value has 2 decimal digits after the point, the delta value would be `0.01 = 10^(-2)`.