This page presents a suggestion on how to name codes that identify questions in LimeSurvey. 

To make it easy the understand and manipulate data collected using questionnaires, we recommend to use a prefix in the code (identifier) of each question. The intention of this prefix is to inform the type of the data "collected" by the question. For example, for a question like "How old are you?", `intAge` would be a good code. The `int` prefix indicates that the value for the age is an integer number.

The following list contains prefix suggestions for the most frequent types of responses:
* All types of single choice question → `lst` prefix
* All types of multiple choice questions → `mul` prefix
* All types of text questions → `txt` prefix
* Array (Numbers) → `int` or `dec` prefix
* Array (Text) → `txt` prefix
* Other types of array → `lst` prefix
* Date/Time → `dat` prefix
* Equation → `equ` prefix
* Numerical input → `int` or `dec` prefix
* Multiple numerical input → `int` or `dec` prefix
* Yes/No → `yn` prefix
* Other types of question → `txt` prefix

There is a [[Portuguese version | Convenção de nomes para códigos de questão]] of this page.