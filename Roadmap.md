* Cleanup repository:
 * Drop support for deprecated browsers.
 * Organize project structure to follow standard Python project practices and other best practices.
 * Use automated processes to cleanup python source to follow a single style guide (e.g. [PyLint](http://stackoverflow.com/questions/1318799/tool-to-enforce-python-code-style-standards) as a pre-commit or pre-push hook).
* Redesign the webpage:
 * Make examples more prominent
* Split project up into several bite sized sub-projects, such as:
 * Python to JavaScript Compiler and Standard Library
 * GWT Port
 * PYJD - WebKit/GObject
 * PYJD - WebKit/Mac
 * PYJD - IE/COM
* Continuous integration:
 * Automatically generate examples, online documentation, Website in general, run coding style checks ([Jenkins](http://packages.python.org/python-jenkins/)-like), etc. upon code changes/commits.
 * Improve unit tests and code coverage. Run all tests upon every commit using integration server.
 * Consider starting automation of front-end tests (Selenium; e.g. with the help of [Sauce Labs](http://saucelabs.com/)).
* Rewriting any non-Apache Licensed code to fix current licensing incompatibilities. Ensuring that any future contributions are Apache Licensed.