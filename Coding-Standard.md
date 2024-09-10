# Coding Standards: (Dart and Flutter)


## Naming Conventions
### Variable Name:
Variable names should use camelCase. This means the first word is in lowercase, and the first letter of subsequent words is capitalized.<br />
**Example**:<br />

var selectedSeatsPrice;<br />
bool isSuccessfulPayment = true;<br />
bool hasSeatBookPermission = false;<br />

For boolean variables, prefix with is/has/should/was, following the convention of reflecting their true/false nature.<br />


### Constant Names:
Constants should be written in lowerCamelCase. If it’s a global or class-level constant, mark it as const.<br />
**Example:**<br />

const maxSeatSelected = 6;<br />

### Method Name:
Method names should be in camelCase. The method names should be descriptive but concise.<br />
**Example:**<br />

void processPayment() {<br />
	//print(“Payment Successful”);<br />
}<br />
## Class Name:
Class names should use PascalCase, with each word capitalized.<br />
**Example:**<br />

class TicketDetails {<br />
  var PNR = “AND/240123321”;<br />
}<br />

### Exception Names:
Like classes, exceptions should use PascalCase or Error to clarify that the class represents an exception.<br />
**Example:**<br />

class InvalidInputError implements Exception {<br />
  String errorMessage() => 'Invalid input provided.';<br />
}<br />

## Package and File Names:
Package names and filenames should be all lowercase, with words separated by underscores. It should be short and descriptive.<br />
**Example:**<br />

package: my_app/utils/helper.dart<br />

### Widget Naming:
Widget class names should be in PascalCase, following the class naming convention.<br />
**Example:**<br />

class CustomButton extends StatelessWidget {<br />
  @override<br />
  Widget build(BuildContext context) {<br />
    return ElevatedButton(onPressed: () {}, child: Text('Click Me'));<br />
  }<br />
}<br />
### Comments
Single-line comments use // and multi-line comments use /* */.<br />
Documentation comments use ///, especially for functions and classes.<br />
**Example:**<br />

/// This function returns the sum of two numbers.<br />
int addNumbers(int a, int b) {<br />
  return a + b;<br />
}<br />

## Flutter Specific Guidelines:<br />
### Build Methods:<br />
Keep your widget build methods clean. Use helper methods or break down large widgets into smaller widgets.<br />
**Example:**<br />

@override<br />
Widget build(BuildContext context) {<br />
  return Scaffold(<br />
    appBar: AppBar(<br />
      title: Text('Home'),<br />
    ),<br />
    body: _buildBody(),<br />
  );<br />
}<br />

Widget _buildBody() {<br />
  return Column(<br />
    children: [<br />
      Text('Welcome to Flutter'),<br />
      _buildButton(),<br />
    ],<br />
  );<br />
}<br />

Widget _buildButton() {<br />
  return ElevatedButton(onPressed: () {}, child: Text('Click Me'));<br />
}<br />
### Code Length:
80 characters is a good maximum line length. For longer lines, consider breaking them.<br />

