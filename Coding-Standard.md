# Coding Standards: (Dart and Flutter)


## Naming Conventions
### Variable Name:
Variable names should use camelCase. This means the first word is in lowercase, and the first letter of subsequent words is capitalized.<br />
Example:<br />

var selectedSeatsPrice;<br />
bool isSuccessfulPayment = true;<br />
bool hasSeatBookPermission = false;<br />

For boolean variables, prefix with is/has/should/was, following the convention of reflecting their true/false nature.<br />


### Constant Names:
Constants should be written in lowerCamelCase. If it’s a global or class-level constant, mark it as const.
Example:

const maxSeatSelected = 6;

### Method Name:
Method names should be in camelCase. The method names should be descriptive but concise.
Example:

void processPayment() {
	//print(“Payment Successful”);
}
Class Name:
Class names should use PascalCase, with each word capitalized.
Example:

class TicketDetails {
  var PNR = “AND/240123321”;
}

### Exception Names:
Like classes, exceptions should use PascalCase or Error to clarify that the class represents an exception.
Example:

class InvalidInputError implements Exception {
  String errorMessage() => 'Invalid input provided.';
}

## Package and File Names:
Package names and filenames should be all lowercase, with words separated by underscores. It should be short and descriptive.
Example:

package: my_app/utils/helper.dart

### Widget Naming:
Widget class names should be in PascalCase, following the class naming convention.
Example:

class CustomButton extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return ElevatedButton(onPressed: () {}, child: Text('Click Me'));
  }
}
### Comments
Single-line comments use // and multi-line comments use /* */.
Documentation comments use ///, especially for functions and classes.
Example:

/// This function returns the sum of two numbers.
int addNumbers(int a, int b) {
  return a + b;
}

## Flutter Specific Guidelines:
### Build Methods:
Keep your widget build methods clean. Use helper methods or break down large widgets into smaller widgets.
Example:

@override
Widget build(BuildContext context) {
  return Scaffold(
    appBar: AppBar(
      title: Text('Home'),
    ),
    body: _buildBody(),
  );
}

Widget _buildBody() {
  return Column(
    children: [
      Text('Welcome to Flutter'),
      _buildButton(),
    ],
  );
}

Widget _buildButton() {
  return ElevatedButton(onPressed: () {}, child: Text('Click Me'));
}
### Code Length:
80 characters is a good maximum line length. For longer lines, consider breaking them.

