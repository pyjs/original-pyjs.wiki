Re-organize existing code into the following projects:

```
pyjs/           <-- root/repo
  pyjs/
    native/     <-- wrappers for running apps natively (MSIE, Webkit)
    runtime/    <-- JS code/templates
      stdlib/      <-- python standard lib in JS
    translator/ <-- Python->JavaScript translator
    test/       <-- unit test base class, test runner
  tests/        <-- unit tests for pyjs
  setup.py

pyjs-gwt/ <-- root/repo
  gwt/
  setup.py
```