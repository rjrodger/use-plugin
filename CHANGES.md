# Changes

## 14.0.0

* Validates its arguments with [shape](https://github.com/rjrodger/shape) 11,
  the renamed successor of gubu. The dependency `gubu` is removed. Results,
  error codes and error messages are the same as in 13.2.0.
* Node.js 20 or later, as shape needs (was 16 or later).
* The option `gubu` of the builder function had no effect and is removed.
* A plugin's `defaults` may be a prepared shape. As before, any function given
  as `defaults` is passed on as it is, so a framework can still see a shape
  that was built with gubu.
