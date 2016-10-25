[![Build Status](https://travis-ci.org/tmjeee/mata.svg?branch=master)](https://travis-ci.org/tmjeee/mata) 
[![Coverage Status](https://coveralls.io/repos/github/tmjeee/mata/badge.svg?branch=master)](https://coveralls.io/github/tmjeee/mata?branch=master) 
[![Codacy Badge](https://api.codacy.com/project/badge/grade/49f5a6a42c1a4effadc17cb7220fa33b)](https://www.codacy.com/app/tmjeee/mata)
[![Stories in Ready](https://badge.waffle.io/tmjeee/mata.svg?label=ready&title=Ready)](http://waffle.io/tmjeee/mata) 
[![Join the chat at https://gitter.im/tmjeee/mata](https://badges.gitter.im/tmjeee/mata.svg)](https://gitter.im/tmjeee/mata?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)
[![ReviewNinja](https://app.review.ninja/50481591/badge)](https://app.review.ninja/tmjeee/mata)


# Introduction 
Mata is a small and simple java validation framework that can run in normal java app and Android app.


# Objective
This project is also to experiment and demonstrate the tools / frameworks / infrastructures 
that could be used to cultivate a remote & distributed collaboration between developers.

To collaborate effectively in a remote environment, we'd need :-

### [GitHub](www.github.com)

### [Travis CI](www.travis.org)

### [Coveralls](www.coveralls.io)

### [Codacy](www.codacy.com)

### [Waffle IO](www.waffle.io)

### [Review Ninja](www.review.ninja)

### [Gitter](www.gitter.im)

### Contribution Workflow 


# Usage
### General 
To add validators and validate using a common root object `testObject` :
```java
 Integer anInteger = getService().findMyInteger(); // an integer from some source

 try {
   new ValidationBuilder()
     .using(testObject)
        .withField("field1")  // eg. int field, in a testObject
           .addValidator(Validators.notEmpty())
           .addValidator(Validators.lessThan(10))
        .withMethod("method") // eg. method(), must not have arguments
           .addValidator(Validators.notEmpty())
           .addValidator(Validators.lessThan(10))
        .withPair("anInteger", anInteger)  // validate against an adhoc anInteger object
           .addValidator(Validators.notEmpty())
           .addValidator(Validators.lessThan(10))
     .build()  // now we have a Validation object
     .validate();
 } catch(ValidationException e) {
   // if we get this exception, we have some validation error
   List<String> errorMessages = e.getMessages();
 }
```

### Switch `Resolver` 
To change the way we gather validation, we plugin in a `Resolver` eg. in Android app we can do :
```
   Validation validation = 
       new ValidationBuilder()
         .using(testObject)
            .withField("balance")  
               .addValidator(Validators.notEmpty())
               .addValidator(Validators.lessThan(10))
            .withMethod("limit") 
               .addValidator(Validators.notEmpty())
               .addValidator(Validators.lessThan(10))
            .withPair("threshold", anInteger)  
               .addValidator(Validators.notEmpty())
               .addValidator(Validators.lessThan(10))
         .build()

   validation.validate(new Resolver() {
       @Override
       public void registerError(String name, String error) {
           if ("balance".equals(name)) {
              TextView  balanceTextView = (TextView) findViewById(R.id.balance);
              balanceTextView.setError(error);
           }
           ...
       }
       @Override
       public void done() {
         // get called once after all the validations are done.
       }
   });
```

Or 

```
  new ValidatorBuilder() 
      .withPair("parameter1", getParameter1())
          .addValidator(Validators.notEmpty())
          .addValidator(Validators.greaterThan(5))
      .withPair("parameter2", getParameter1())
          .addValidator(Validators.greaterThan(5))
          .addValidator(Valdiators.lessThan(10))
      .build()
      .validate(new Resolver() {
           @Override
           public void registerError(String name, String error) {
                switch(name) {
                     case "parameter1": {
                         EditText param1EditText = (EditText) findViewById(R.id.param1);
                         param1EditText.setError(error);
                     }
                     case "parameter2": {
                         EditText param2EditText = (EditText) findViewById(R.id.param2);
                         param2EditText.setError(error);
                     }
                }
           }
           @Override public void done() {}
      });
```

### Custom validator
To use a custom `Validator` just extends it from `Validator` interface
```
 public class MyValidator implements Validator {
     public void validate(Object o, String name, Resolver r) {
        // o = the actual object to validate against
        // name = the logical name given 
        // r = the resolver that we use to register error (if any)
      
       if (!isValid(o)) {
           r.registerError(name, 
               format("%s has been flagged as an error, given value %s is invalid", 
                     name, o));
       }
     }

     private boolean isValid(Object o) {
       // perform validation on o
     }
 }
```

# Build in Validators
| Validator | Description |
| --------- | ----------- |
| `Validators.notEmpty()` | validated parameter should not be null or empty (it's `toString()`) method |
| `Validators.lessThan(int)` | validated parameter should be less than int given, if it is null or empty, it is ignored |
| `Validators.lessThanOrEquals(int)` | validated parameter should be less than or equals int given, if it is null or empty, it is ignored |
| `Validators.greaterThan(int)` | validated parameter should be greater than int given, if it is null or empty, it is ignored |
| `Validators.greaterThanOrEquals(int)` | validated parameter should be greater than or equals int given, if it is null or empty, it is ignored |