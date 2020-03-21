# Basic App

### Basic exemple.

```dart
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

Oversimplified [exemple](https://flutter.dev/docs/get-started/codelab)

### Flutter Layouts

The core of Flutter’s layout mechanism is widgets. In Flutter, almost everything is a widget—even layout models are widgets. The images, icons, and text that you see in a Flutter app are all widgets. But things you don’t see are also widgets, such as the rows, columns, and grids that arrange, constrain, and align the visible widgets.

![](https://flutter.dev/assets/ui/layout/sample-flutter-layout-46c76f6ab08f94fa4204469dbcf6548a968052af102ae5a1ae3c78bc24e0d915.png)

More on [Layouts in Flutter](https://flutter.dev/docs/development/ui/layout).

More on [Layout widgets](https://flutter.dev/docs/development/ui/widgets/layout).

### An Exemple of using Scaffold

```dart
MaterialApp(
  home: Scaffold(
  appBar: AppBar(
    title: Text("Title"),
    backgroundColor: Colors.blueGrey[400],
    actions: <Widget>[
      IconButton(
        icon: Icon(Icons.add),
        onPressed: () {},
      ),
      IconButton(
        icon: Icon(Icons.remove),
        onPressed: () {},
      ),
    ],
  ),
  bottomNavigationBar: BottomNavigationBar(
    items: [
      BottomNavigationBarItem(
        icon: Icon(Icons.cloud_off),
        title: Text("Disable"),
      ),
      BottomNavigationBarItem(
        icon: Icon(Icons.cloud),
        title: Text("Enable"),
      ),
    ],
    onTap: (int i) => print('page $i taped'),
    fixedColor: Colors.red,
    // if you have more icons that couldn't fit
    type: BottomNavigationBarType.fixed,
  ),
  floatingActionButton: FloatingActionButton(
    //child: Text('+'),
    child: Icon(Icons.add),
    onPressed: () {
      print("cliked me");
    },
  ),
  body: Text('body'),
));
```
**[Scaffold](https://docs.flutter.io/flutter/material/Scaffold-class.html)**: Implements the basic material design visual layout structure.

* **[AppBar](https://docs.flutter.io/flutter/material/AppBar-class.html)**: which is a horizontal bar typically shown at the top of an app using the `appBar` property.

![](https://flutter.github.io/assets-for-api-docs/assets/material/app_bar.png)

* **body**: The primary content of the scaffold.

* **[FloatingActionButton](https://docs.flutter.io/flutter/material/FloatingActionButton-class.html)**: which is a circular button typically shown in the bottom right corner of the app using the `floatingActionButton` property.
* * **child**: The widget below this widget in the tree.
* * * **Icon**: Creates an icon, `Icons.<material_icons(1)>`
* * **onPressed**: called when the button is tapped.

### Images
```dart
// from network
Image.network(URL)

// short way
Image.asset('images/dice1.png')

// more controlle
Image(
  width: 200,
  image: AssetImage('images/dice1.png'),
)
```

### Using custom Widget

On the custom Widget:
```javascript
import 'package:flutter/material.dart';

class <Widget_Name> extends StatelessWidget{
  Widget build(context){
    return MaterialApp(...);
  }
}
```

The custome widget must be imported in order to be used.

On The Main:
```javascript
import 'package:flutter/material.dart';
import '<path_to_Widget>/<Widget_File>.dart';

void main(){
  runApp(<Widget_Name>());
}
```

### Snackbar (Toast)

```javascript
Scaffold.of(context).showSnackBar(new SnackBar(
  content: new Text("Sending Message"),
));
```

### Forms

Basic TextField:
```javascript
TextField(
  autocorrect: true,
  autofocus: true,
  decoration: InputDecoration(
    icon: Icon(Icons.perm_identity),
    hintText: 'User name',
    labelText: 'Your name'
  ),
);
```

```javascript
  Widget Field(){
    return TextFormField(
      keyboardType: TextInputType.emailAddress,
      //obscureText: true,
      decoration: InputDecoration(
        labelText: 'Email Adress',
        hintText: 'you@company.com',
      ),
    );
  }
```

`TextFormField` A **FormField** that contains a TextField.
* `InputDecoration` The border, labels, icons, and styles used to decorate a Material Design text field, using the **decoration** property.
* * `labelText` Text that describes the input field.
* * `hintText` Text that suggests what sort of input the field accepts.
* * `errorText` Text that appears below the input child and the border.

* `TextInputType.<KeybordType>` The [type]((https://docs.flutter.io/flutter/services/TextInputType-class.html#constants)) of information for which to optimize the text input control, using the **keyboardType** property.
* `obscureText: <boolean>` if true it will show DOT for password usage, by default flase.

```javascript
Widget submitField(){
  return RaisedButton(
    child: Text('Login'),
    onPressed: (){},
  );
}
```

[`RaisedButton`](https://docs.flutter.io/flutter/material/RaisedButton/RaisedButton.html) A material design "raised button".

To perform a Form validation we need a key that store the submite data, `final <keyName> = GlobalKey<FormState>();`.

`GlobalKey` A key that is unique across the entire app.

`FormState` A FormState object can be used to **`save`**, **`reset`**, and **`validate`** every **FormField** that is a descendant of the associated **Form**.

To store a Form data into a varibale:
```javascript
onSaved: (value){
  <var> = value;
},
```

To validate a Form data:
```javascript
validator: (value) {
    if (<valid_cond>)
      return <not_isValidated>;
    return <isValidated>; //usualy null
}
```

To call them you can use the onPressed property:
```javascript
onPressed: () {
  if (<keyName>.currentState.validate())
      <keyName>.currentState.save();
    <keyName>.currentState.reset();
},
```

`currentState` The State for the widget in the tree that currently has this global key.


Checkout this, [exemple 1](https://github.com/splimter/Flutter/tree/master/App02), [exemple 2](https://github.com/splimter/Flutter/tree/master/Button%20and%20Input).


### HTTP request

To send a [get](https://pub.dartlang.org/documentation/http/latest/http/get.html) reqest:
```javascript
void func() async{
    var res = await get('<url>');
    var data = json.decode(res.body);
}
```

`get` Sends an HTTP GET request with the given headers to the given URL.

`json.decode` Converts data in JSON format into a data object.

If you want to specify a model for the parsed Json:

```javascript
class <Model> {
  <type> <var_name>;

  //Ctor

  Model.fromJson(Map<String, dynamic> parsedJson){
    <var_name> = parsedJson['<API_Key_Name>'];
  }
}
```

### ListView

```dart
ListView(
  children: <Widget>[
    TaskItem('task#1'),
    TaskItem('task#2'),
    TaskItem('task#3'),
  ],
)
```

```dart
Widget build(context) {
    return ListView.builder(
        itemCount: <num_of_item>,
        itemBuilder: (context, index){
          return <Widget>[index];
        }
    );
  }
```

`ListView.builder` Creates a scrollable, linear array of widgets that are created on demand.

* The `itemCount` callback will be called only with indices greater than or equal to zero and less than itemCount.
* The `itemBuilder` should actually create the widget instances when called.

For better desing use the `ListeTile` as a child, a line separator can be added by changing `ListView.builder` to `ListView.separated` and adding `separatorBuilder: (BuildContext context, int index)=>Divider(),`.
```dart
class CustomList extends StatelessWidget {
  final names = ["Alpha", "Beta", "Gamma"];

  @override
  Widget build(BuildContext context) {
    return Container(
      child: ListView.builder(
        itemCount: names.length,
        itemBuilder: (BuildContext context, int index) {
          return ListTile(
            leading: CircleAvatar(
              child: Text(names[index].substring(0,1)),
            ),
            title: Text(names[index]),
            subtitle: Text("More Details"),
            trailing: CircleAvatar(
              child: Icon(Icons.remove_circle),
            ),
          );
        },
      ),
    );
  }
}
```

_note:_ if the `listview` was in **Row/Column** widget wrap it using `Expanded()`.

### Container

`Container` A convenience widget that combines common painting, positioning, and sizing widgets.

* `decoration` The decoration to paint behind the child.
* * [`BoxDecoration`](https://docs.flutter.io/flutter/painting/BoxDecoration-class.html)  The BoxDecoration class provides a variety of ways to draw a box.
* * `margin` Empty space to surround the decoration and child.
* * `padding` Empty space to inscribe inside the decoration. The child, if any, is placed inside this padding.
* * `child` The child contained by the container. This widget can only have one child. To lay out multiple children, let this widget's child be a widget such as [Row](https://docs.flutter.io/flutter/widgets/Row-class.html), [Column](https://docs.flutter.io/flutter/widgets/Column-class.html), or [Stack](https://docs.flutter.io/flutter/widgets/Stack-class.html), which have a [**`children`**](https://docs.flutter.io/flutter/widgets/MultiChildRenderObjectWidget/children.html) property, and then provide the children to that widget.


Checkout the [exemple](https://github.com/splimter/Dart/blob/master/App01/src/ImgList.dart).

## Understanding Layout

let's set a widget for testing purpose.
```dart
class CTest1 extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Column(
      children: <Widget>[
        Text("Block 1 "),
        Text("Block 2 "),
        Text("Block 3 "),
      ],
    );
  }
}
```

In body we have a `Container` that has a `Column` let's start.

If we want to represent our widget like this:
```
X
X
    X
    X
        X
        X
```

Since a widget is above other widget the keep in mind that the main parrent has a `Column` widget.

```dart
Align(
  alignment: Alignment.centerLeft,
  child: Column(
    children: <Widget>[
       CTest1(),
      CTest1(),
    ],
  ),
),
Align(
  alignment: Alignment.center,
  child: Column(
    children: <Widget>[
      CTest1(),
      CTest1(),
    ],
  ),
),
Align(
  alignment: Alignment.centerRight,
  child: Column(
    children: <Widget>[
      CTest1(),
      CTest1(),
    ],
  ),
),
```

If we want to represent our widget like this:
```
XX
    XX
        XX
```

Since a widget is above other widget the keep in mind that the main parrent has a `Row` widget.

```dart
Row(
  mainAxisAlignment: MainAxisAlignment.start,
  children: <Widget>[
    CTest1(),
    CTest1(),
  ],
),
Row(
  mainAxisAlignment: MainAxisAlignment.center,
  children: <Widget>[
    CTest1(),
    CTest1(),
  ],
),
Row(
  mainAxisAlignment: MainAxisAlignment.end,
  children: <Widget>[
    CTest1(),
    CTest1(),
  ],
),
```

* The `mainAxisAlignment` in a `Column` will set your widget **up** or **down** (Y axe), while in a `Row` it will set them **left** or **right** (X axe).
* The `crossAxisAlignment` in a `Column` will set your widget **left** or **right** (X axe), while in a `Row` it will set them **up** or **down** (Y axe).
 
### GestureDetector
```dart
new GestureDetector(
  child:  Text('Body Text'),
  onDoubleTap: ()=>print('double tap'),
  onTap: ()=>print('single tap'),
  onLongPress: ()=>print('long tap'),
)
```

### Navigation
```dart
// Straight forward way
Navigator.push(context, MaterialPageRoute(builder: (context) {
  return Screen2();
}));

Navigator.pop(context);

// Using routes
return MaterialApp(
  initialRoute: '/',
  routes: {
    '/': (context) => Screen0(),
    '/first': (context) => Screen1(),
    '/second': (context) => Screen2(),
  },
);

Navigator.pushNamed(context, '/first');
```

_Flutter [Documentation](https://docs.flutter.io/index.html) && [Material Compenents](https://flutter.dev/docs/development/ui/widgets/material)_

_Material [(1)icons](https://material.io/tools/icons/)_

[_Visual Layout Desing_](https://flutterstudio.app/)
