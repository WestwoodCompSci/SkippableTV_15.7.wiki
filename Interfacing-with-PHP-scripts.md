In order to interface with PHP scripts for doing things such as registering accounts, the `PHPInterface` class has been created. Use the following process:

* Instantiate a `PHPInterface` object with a `String` url to the php script.

`PHPInterface pi = new PHPInterface("http://www.example.com/example.php");`

* Add each parameter by executing `add(String key, String value)`.

`pi.add("username", "smithJohn");`

* Use either `get()` or `post()` to retrieve the results of sending the parameters.

`String result = pi.post();`

Further documentation can be found in the source file.