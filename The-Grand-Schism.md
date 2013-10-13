Re-organize existing code into the following projects::

```
pyjs/           <-- root/repo
  pyjs/
    native/     <-- wrappers for running apps natively (MSIE, Webkit)
    runtime/    <-- JS code/templates
      lib/      <-- python standard lib in JS
    bin/        <-- command line wrapper over translator and native runners
    translator/ <-- Python->JavaScript translator
    test/       <-- unit test base class, test runner
  tests/        <-- unit tests for pyjs
  setup.py

pyjs-pyjamas/ <-- root/repo
  pyjamas/
  setup.py
```