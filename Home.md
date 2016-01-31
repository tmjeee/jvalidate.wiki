[![Build Status](https://travis-ci.org/tmjeee/mata.svg?branch=master)](https://travis-ci.org/tmjeee/mata) [![Coverage Status](https://coveralls.io/repos/github/tmjeee/mata/badge.svg?branch=master)](https://coveralls.io/github/tmjeee/mata?branch=master)[![Codacy Badge](https://api.codacy.com/project/badge/grade/49f5a6a42c1a4effadc17cb7220fa33b)](https://www.codacy.com/app/tmjeee/mata)[![Stories in Ready](https://badge.waffle.io/tmjeee/mata.svg?label=ready&title=Ready)](http://waffle.io/tmjeee/mata)

# Introduction 
Mata is a simple validation framework. 


# Usage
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
