Time to add some questions to your lesson! Make sure that before you start
adding questions you've started a new lesson using `new_lesson()` or you've
made swirlify aware of the lesson you wish to work on using `set_lesson()`. You
should write lessons using a text editor and an R console simultaneously.
[RStudio](https://www.rstudio.com/) provides the perfect environment for writing
swirl courses.

Lessons are sequences of questions that have the following general structure:

```yaml
- Class: [type of question]
  Key1: [value1]
  Key2: [value2]

- Class: [type of question]
  Key1: [value1]
  Key2: [value2]
...
```

Each question starts with a `Class` that specifies that question's behavior
inside of swirl. To find out more about how different kinds of questions
behave see [[Types of Questions|Types of Questions]]. What follows the class is
a set of key-value pairs that will be used to render the question when a
student is using swirl.

When I created the *How to use pnorm* lesson in the *Normal Distribution 
Functions in R* course my text editor displayed a `lesson.yaml` file that
contained the following:

```yaml
- Class: meta
  Course: Normal Distribution Functions in R
  Lesson: How to use pnorm
  Author: your name goes here
  Type: Standard
  Organization: your organization's name goes here
  Version: 2.3.1
```

This is a meta question that must be the first question in every swirl lesson.
This meta question is not shown to the student, but it contains information that
swirl requires.

- `Class` is set by swirlify and should not be modified.
- `Course` must correspond to the name of the course the lesson is in.
- `Lesson` must correspond to the name of the lesson.
- `Author` should be the name of the author of the course.
- `Type` must be either `Standard` or `Coursera`. If you're developing a swirl
course in conjunction with a Coursera course see [[Linking a swirl Course with a Coursera Course|Linking a swirl Course with a Coursera Course]]
for more information. Otherwise just use `Standard`.
- `Organization` should be the name of the author's organization if there is one. Otherwise this can be blank.
- `Version` is set by swirlify and should not be modified.

Now that you've made swirlify aware of which lesson you're working on and you've
set up the meta question you can now start adding swirl questions. 