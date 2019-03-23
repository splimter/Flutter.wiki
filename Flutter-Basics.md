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

* **[Text](https://docs.flutter.io/flutter/widgets/Text-class.html)**: widget displays a string of text with single style.

**[MaterialApp](https://docs.flutter.io/flutter/material/MaterialApp-class.html)**: A convenience widget that wraps a number of widgets that are commonly required for material design applications.

`runApp(<Widget_app>)` Inflate the given widget and attach it to the screen.

### An Exemple of using Scaffold

```javascript
var app = MaterialApp(
    home: Scaffold(
      appBar: AppBar(
        title: Text('This is Title Bar'),
      ),

      floatingActionButton: FloatingActionButton(
      	//child: Text('+'),
      	child: Icon(Icons.add),
        onPressed: () { print("cliked me"); },
      ),
    ),
  );
```
**[Scaffold](https://docs.flutter.io/flutter/material/Scaffold-class.html)**: Implements the basic material design visual layout structure.

* **[AppBar](https://docs.flutter.io/flutter/material/AppBar-class.html)**: which is a horizontal bar typically shown at the top of an app using the `appBar` property.
* * **title**: The primary widget displayed in the appbar.

* **[FloatingActionButton](https://docs.flutter.io/flutter/material/FloatingActionButton-class.html)**: which is a circular button typically shown in the bottom right corner of the app using the `floatingActionButton` property.
* * **child**: The widget below this widget in the tree.
* * * **Icon**: Creates an icon, Icons.<material_icons(1)>
* * **onPressed**: called when the button is tapped.

### Using custom Widget

On the custom Widget (app.dart):
```javascript
import 'package:flutter/material.dart';

class <Widget_Name> extends StatelessWidget{
  Widget build(context){
    return MaterialApp(...);
  }
}
```

On The Main:
```javascript
import 'package:flutter/material.dart';
import '<path_to_Widget>/<Widget_File>.dart';

void main(){
  runApp(<Widget_Name>());
}
```

_Flutter [Documentation](https://docs.flutter.io/index.html) && [Material Compenents](https://flutter.dev/docs/development/ui/widgets/material)_

_Material [(1)icons](https://material.io/tools/icons/)_