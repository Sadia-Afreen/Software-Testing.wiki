# Coding Standard: (PHP)
### Spacing & Indentations:
* Functions, Loops, Conditional statements should be properly indented
* Maximum usage of brackets
* Tabs are 8 characters, and thus indentations are also 8 characters.
* Put a space after control keywords like if and for

<h4>Example:</h4>
if ($variable > n) { <br>
  // ... <br>
} else if ($variable === null) { <br>
  // ... <br>
} else { <br>
  // ... <br>
} <br>

Here the brackets usage is the standard amount. Even for one-line brackets should be used for clear understanding.

### Comments:
* Use "//" comments inside function and method bodies.

### Language Styles:
* Use "<?php", not the "<?" short form. Omit the closing "?>" tag.
* Prefer casts like (string) to casting functions like strval().
* Prefer type checks like $v === null to type functions like is_null().

### Naming Conventions:
### Variable Name:
* Variable name starts with the $ sign, followed by the name of the variable
* A variable name must start with a letter or the underscore character
* A variable name cannot start with a number
* A variable name can only contain alpha-numeric characters and underscores (A-z, 0-9, and _ )
* Variable names are case-sensitive ($age and $AGE are two different variables)

<h4>Example:</h4>
$string = "First PHP";<br>
$a = 2;<br>
$b = 2.5;

### Constants Name:
Constants are usually defined on a module level and start with a letter or underscore.
To create a constant, use the define() function:<br>
define(name, value, case-insensitive)

<h4>Example:</h4>
define("GREETING", "Hello World!", true)

### Method Name:
A user-defined function declaration starts with the word function. A function name must start with a letter or an underscore. Function names are not case-sensitive.

<h4>Example:</h4>
function writeMsg() { <br>
  echo "Hello world!"; <br>
}<br>
writeMsg();

### Class & Objects:
A class is defined by using the class keyword, followed by the name of the class and a pair of curly braces ({}). All its properties and methods go inside the braces.

<h4>Example:</h4>
class Parent { <br>
  // code <br>
}<br>
Objects of a class are created using the new keyword.
<h4>Example:</h4>
class Fruit {<br>
  public $name;<br>
  public $color;<br>

  function set_name($name) {<br>
    $this->name = $name;<br>
  }<br>
  function get_name() {<br>
    return $this->name;<br>
  }<br>
}<br>

$apple = new Fruit();<br>
$apple->set_name('Apple');<br>
echo $apple->get_name();
### Exception Names:
The throw statement allows a user defined function or method to throw an exception. When an exception is thrown, the code following it will not be executed. the try...catch statement is used to catch exceptions and continue the process.

<h4>Example:</h4>
try {<br>
  code that can throw exceptions<br>
} catch(Exception $e) {<br>
  code that runs when an exception is caught<br>
}







