# Documentation Tool: dart doc
The dart doc command generates HTML reference documentation for Dart source code.<br />

## Installation Process:<br />
$ cd my_package<br />
$ dart pub get<br />
$ dart doc .<br />
Documenting my_package...<br />
...</br>
Success! Docs generated into /Users/me/projects/my_package/doc/api<br />

## View local docs<br />
dart pub global activate dhttpd<br />
dart pub global run dhttpd --path doc/api<br />

To then read the generated docs in your browser, open the link that dhttpd outputs, usually <br />
http://localhost:8080.<br />

Check details on here<<br />
Link: [dart doc](https://dart.dev/tools/dart-doc)<br />

## Source Code Documentation Example:
#### Source Code:
<img width="1423" alt="documentation" src="https://github.com/user-attachments/assets/58e4eced-6413-4589-b523-0793b851631a">


## HTML Documentation:
![doc_html](https://github.com/user-attachments/assets/f812b1b7-ee76-471b-bcf3-d5fff498fe2f)



