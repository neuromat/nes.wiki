This page presents a suggestion on how to name codes that identify questions in LimeSurvey. 

To make it easy the understand and manipulate data collected using questionnaires, we recommend to use a prefix in the code (identifier) of each question. The intention of this prefix is to inform the type of the data associated with the question. For example, for a question like "How old are you?", `intAge` would be a good code. The `int` prefix indicates that the value for the age is an integer.

The following list contains prefix suggestions for the most frequent types of responses:
* Typing integer numbers (type `Numeric input`) → `int` prefix
* Typing decimal numbers (type `Numeric input`) → `dec` prefix
* Typing text (type `Free text`) → `tex` prefix
* Typing or selecting of dates (type `Date/Time`) → `dat` prefix
* Selecting `yes` or `no` (type `Yes/No`) → `yn` prefix
* Selecting a single option among many (type `List`) → `opt` prefix
* Selecting one or more option among many (type `Multiple choice`) → `lis` prefix
* Calculated value from responses given to other questions (type `Equation`) → `equ` prefix

There is a [[Portuguese version | Convenção de nomes para códigos de questão]] of this page.