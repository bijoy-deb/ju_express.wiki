# Unit Testing

Unit tests are handy for verifying the behavior of a single function, method, or class. The [test](https://pub.dev/packages/test) package provides the core framework for writing unit tests, and the [flutter_test](https://api.flutter.dev/flutter/flutter_test/flutter_test-library.html) package provides additional utilities for testing widgets.

The testing files are located inside the test directory. 
```
counter_app/
  lib/
    .
    .
  test/
    form_test.dart
```

## Test Code

```
import 'package:flutter/foundation.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:ju_express/source/utils/helper_functions.dart';
import 'dart:io';

void main() {
  
  group('Form', () {

    // Test case to validate behavior when the email is empty
    test('Empty Email Test', () {
      // Call the function with an empty string
      var result = FormValidator.validateEmail2('');
      // Expect the result to match the specific error message
      expect(result, 'Please enter an email!');
    });

    // Test case to validate behavior when the email is invalid
    test('Invalid Email Test', () {
      String input = "bijoycsepu"; // Invalid email format
      // Call the function with an invalid email string
      var result = FormValidator.validateEmail2(input);
      // Expect an error message indicating invalid email
      expect(result, 'Please enter a valid email');
    });

    // Test case to validate behavior when the email is valid
    test('Valid Email Test', () {
      String input = "bijoycsepu@gmail.com"; // Valid email format
      // Call the function with a valid email
      var result = FormValidator.validateEmail2(input);
      // Expect no errors (result should be null for valid email)
      expect(result, null);
    });

  });
}
```

## Test Result
![testing_result](https://github.com/user-attachments/assets/a58c4831-00cc-44cb-b647-90bb48f54249)


