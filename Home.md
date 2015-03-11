Notes:

- load-time-value is not implemented in the compiler:
  - need to know if we in a call to 'compile' or 'compile-file'
    - check the value of *compile-file-pathname* and/or *compile-file-truename*, if set, compile is being called from compile-file