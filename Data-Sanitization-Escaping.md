# Sanitization & Escaping

**Sanitization** is the process of cleaning or filtering your _input data_. Whether the data is from a user or an API or web service, you use sanitizing when you don’t know what to expect or you don’t want to be strict with data validation. We should never trust the user's input 😄.

**Escaping** is the process of securing _output data_ by stripping out unwanted data, like malformed HTML or script tags, preventing this data from being seen as code by the browser.

# In this project:
For sanitization I use the `mysqli_real_escape_string` which is a method that prepares a string to be executed as an SQL query. This prevents server-side attacks like the [SQL Injection](https://www.w3schools.com/sql/sql_injection.asp).

For escaping I use the `filter_var` function which checks if a variable meets certain conditions considered "safe". When used on text, it strips it from unsafe characters and returns a valid string (which I then use to insert into the DB). And when used on a number (Integer in my case), it returns either TRUE if it's valid or FALSE, if it isn't. Thus whenever my program receives an invalid input in the "salary" box, the user is returned to the home page and absolutely nothing happens on the server-sdie (apart from closing the connection to the DB).

![An image of the form.](https://ibb.co/tbWqm2F)