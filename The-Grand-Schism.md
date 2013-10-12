Re-organize existing code into the following projects::

```
pyjs/           <-- root/repo
  pyjs/
    runtime/    <-- JS code/templates
      lib/      <-- python standard lib in JS
    bin/        <-- command line wrapper over translator
    translator/ <-- Python->JavaScript translator
    test/       <-- unit test base class, test runner
  tests/        <-- unit tests for pyjs
  setup.py

pyjs-pyjamas/ <-- root/repo
  pyjamas/
  setup.py

pyjs-native/ <-- root/repo
  pyjsm, pyv8, etc
```