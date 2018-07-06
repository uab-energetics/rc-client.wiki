# Creating Forms

## Form Elements

#### Lists
A list provides support for array types. The list elements can be groups, questions, or lists themselves.

A list element specifies a _template_, which is the element that will be repeated

#### Groups
A group simply lets you declare a logical grouping of questions.

This is useful for both control the appearance and attaching meta-data to a group of questions.

#### Questions
A question is the smallest building block of a form. They are the 'leaf nodes' of a form.

Questions are one of the following types:
+ `text`
+ `number`
+ `select`
+ `multi-select`
+ `radio-button`

Each of these types can have additional meta-data attached.

## Functions and Conditionals
Let's look at how we might implement something like this:
"Question A should only display if Question B equals 'Yes'"

match('/path/to/*/questions')
  .show()
  .filter(Q => Q.parent().type !== 'select' )
  .hide()