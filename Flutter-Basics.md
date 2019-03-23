# Basic App

### This exemple will show a TextBox.

```javascript
import 'package:flutter/material.dart';

void main(){
  var app = MaterialApp(
    home: Text('Salam')
  );

  runApp(app);
}
```
The first thing to do is to import a Library from Flutter to get content on screen.

`import 'package:flutter/material.dart';` Flutter widgets implementing Material Design.

`void main(){...}` a function that run when our app starts.

**home**: This is the route that is displayed first when the application is started normally.

* **Text**: widget displays a string of text with single style.

**MaterialApp**: A convenience widget that wraps a number of widgets that are commonly required for material design applications.

`runApp(<Widget_app>)` Inflate the given widget and attach it to the screen.

### An Exemple of using Scaffold

```javascript
var app = MaterialApp(
    home: Scaffold(
      appBar: AppBar(
        title: Text('This is Title Bar'),
      ),
    ),
  );
```
**[Scaffold](https://docs.flutter.io/flutter/material/Scaffold-class.html)**: Implements the basic material design visual layout structure.

* **[AppBar](https://docs.flutter.io/flutter/material/AppBar-class.html)**: which is a horizontal bar typically shown at the top of an app.

* * **title**: The primary widget displayed in the appbar.



Flutter [Documentation](https://docs.flutter.io/index.html) && [Material Compenents](https://flutter.dev/docs/development/ui/widgets/material)