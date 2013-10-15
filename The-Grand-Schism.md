Re-organize existing code into the following projects:

```
pyjs/           <-- root/repo
  pyjs/
    run/        <-- wrappers for running apps natively (MSIE, Webkit)
    translate/  <-- Python->JavaScript translator
      stdlib/   <-- python standard lib in JS
    lib/        <-- shared lib between native runtimes and JS
    test/       <-- unit test base class, test runner
  tests/        <-- unit tests for pyjs
  setup.py

pyjs-gwt/ <-- root/repo
  gwt/
  setup.py
```