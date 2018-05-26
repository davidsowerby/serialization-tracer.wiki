
# Change Log for serialization-tracer


# [0.7.0.0](https://github.com/davidsowerby/serialization-tracer/tree/) (2018-05-26)

## Summary

- Fix [7](https://github.com/davidsowerby/serialization-tracer/issues/7) The stacktrace for a non-Serialization exception is logged


## Issues closed

### Enhancements
- [7](https://github.com/davidsowerby/serialization-tracer/issues/7) Log stacktrace for exceptions which are not about Serialization 
 


## Detail

Fix [7](https://github.com/davidsowerby/serialization-tracer/issues/7) The stacktrace for a non-Serialization exception is logged

- ``SerializationTracer.shouldNotHaveAnyDynamicFailures()`` added (just ignores failures from static analysis)
-  ``SerializationTracer.trace()`` returns this for fluency.  In Kotlin this enables:


---
---

# [0.6.0.2](https://github.com/davidsowerby/serialization-tracer/tree/0.6.0.2) (2018-05-24)

## Summary

- Updated Readme - note on original spelling


## Issues closed
   None

## Detail

Updated Readme - note on original spelling


---
---

# [0.6.0.1](https://github.com/davidsowerby/serialization-tracer/tree/0.6.0.1) (2018-05-24)

## Summary

- Updated Readme


## Issues closed
   None

## Detail

Updated Readme


---
---

# [0.6.0.0](https://github.com/davidsowerby/serialization-tracer/tree/0.6.0.0) (2018-05-21)

## Summary

- Cannot download versions 0.3.1.0, 0.4.0.0, 0.5.0.0  -  try uploading a new version


## Issues closed
   None

## Detail

Cannot download versions 0.3.1.0, 0.4.0.0, 0.5.0.0  -  try uploading a new version


---
---

# [0.5.0.0](https://github.com/davidsowerby/serialization-tracer/tree/0.5.0.0) (2018-05-13)

## Summary

- SerializedLambda was not being detected correctly.  Also improved the logic, so that it captures InvalidClassExceptions correctly.


## Issues closed
   None

## Detail

SerializedLambda was not being detected correctly.  Also improved the logic, so that it captures InvalidClassExceptions correctly.


---
---

# [0.4.0.0](https://github.com/davidsowerby/serialization-tracer/tree/0.4.0.0) (2018-04-30)

## Summary

- Fix [4](https://github.com/davidsowerby/serialization-tracer/issues/4) Accepts SerializedLambda
- Fixed bintrayUpload (user was mssing from build.gradle).  Updated Kotlin


## Issues closed

### Fixes
- [4](https://github.com/davidsowerby/serialization-tracer/issues/4) Not handling SerializedLambda
 


## Detail

Fix [4](https://github.com/davidsowerby/serialization-tracer/issues/4) Accepts SerializedLambda


---

Fixed bintrayUpload (user was mssing from build.gradle).  Updated Kotlin


---
---

# [0.3.1.0](https://github.com/davidsowerby/serialization-tracer/tree/0.3.1.0) (2018-04-29)

## Summary

- Removed surplus space from exception message


## Issues closed
   None

## Detail

Removed surplus space from exception message


---
---

# [0.3.0.0](https://github.com/davidsowerby/serialization-tracer/tree/0.3.0.0) (2018-04-29)

## Summary

- Updated readme
- Fix [2](https://github.com/davidsowerby/serialization-tracer/issues/2) AssertionError contains failure description


## Issues closed
   None

## Detail

Updated readme


---

Fix [2](https://github.com/davidsowerby/serialization-tracer/issues/2) AssertionError contains failure description


---
---

# [0.2.0.0](https://github.com/davidsowerby/serialization-tracer/tree/0.2.0.0) (2018-04-23)

## Summary

- Fix [1](https://github.com/davidsowerby/serialization-tracer/issues/1) Trap invalid cast to Class and mark as not serialisable
- Corrected Readme, '<' not showing


## Issues closed

### Fixes
- [1](https://github.com/davidsowerby/serialization-tracer/issues/1) Cast error
 


## Detail

Fix [1](https://github.com/davidsowerby/serialization-tracer/issues/1) Trap invalid cast to Class and mark as not serialisable


---

Corrected Readme, '<' not showing


---
---

# [0.1.0.1](https://github.com/davidsowerby/serialization-tracer/tree/0.1.0.1) (2018-04-23)

## Summary

- Gradle / Maven downloads added to Readme


## Issues closed
   None

## Detail

Gradle / Maven downloads added to Readme


---
---
