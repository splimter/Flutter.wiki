# Flutter Data
### Dependencies

`sqflite` SQLite plugin for Flutter. Supports both iOS and Android.

`path_provider` A Flutter plugin for finding commonly used locations on the filesystem. Supports iOS and Android.

`http` A composable, Future-based library for making HTTP requests.

dependencies:
```bash
  sqflite: ^1.1.3
  path_provider: ^0.5.0
  http: ^0.12.0+1
```

_Not Finished ;(_

_Not Finished ;(_

_Not Finished ;(_

# Shared Preference
Wraps NSUserDefaults (on iOS) and SharedPreferences (on Android), providing a persistent store for simple data. 

Add the dependencies: `shared_preferences: ^0.5.1+2`.
Import: `import 'package:shared_preferences/shared_preferences.dart';`

### Initialization
```javascript
SharedPreferences sharedPreferences;

  save() async {
    sharedPreferences = await SharedPreferences.getInstance();
    setState(() {
      sharedPreferences.set<Type>(<key>, <TextEditingController>.text);
    });
  }

  load() async {
    sharedPreferences = await SharedPreferences.getInstance();
    setState(() {
      <TextEditingController>.text = sharedPreferences.getString(<key>);
    });
  }
```
### hint
* Use a ` TextEditingController` variable to get the input from `TextField`.
* Use the `controller` atribute to assing that varibale.

Checkout this [exemple](https://github.com/splimter/Flutter/tree/master/SharedPref).

# SQLite

Sarting by define our database, check the [Helper](https://github.com/splimter/Flutter/blob/master/Helper/DBHelper.dart) file:

note: CM will be the class object that you want to add into your DB e.g: Note ...

CM class should use private **properties**:
```java
class CM {

  int _id;
  <Type> _<prop>;

  // Ctor
  CM(this._<prop>);

  CM.withId(this._id, this.<prop>);

  //Getters
  int get id => _id;
  String get <prop> => _<prop>;

  //Setters
  set <prop>(<Type> <arg>) {
      this.<prop> = <arg>;
  }


  // Convert a CM object into a Map object
  Map<String, dynamic> toMap() {

    var map = Map<String, dynamic>();
    if (id != null) {
      map['id'] = _id;
    }
    map['<prop>'] = _<prop>;

    return map;
  }

  // Extract a CM object from a Map object
  CM.fromMapObject(Map<String, dynamic> map) {
    this._id = map['id'];
    this._<prop> = map['<prop>'];
  }
}
```

# Firebase CRUD
## Setup
* Goto [Firebase](https://console.firebase.google.com) make a project, enable `test mode`.
* In Database make a Collection sample.
* In Project Overview, Add Firebase to your Android app.
In you working dir goto `android\app\src\main\AndroidManifest.xml` file, then copy the package name and use it in **Andoid Package Name**.
* Download the config file and palce it in `android\app`.
* Follow the instruction.
* In Project Overview, Add Firebase to your IOS app.
In you working dir goto `android\app\src\main\AndroidManifest.xml` file, then copy the package name and use it in **Andoid Package Name**.
* Download the config file and palce it in `ios\runner`.
* Skip all
* goto `pubspec.yaml` file and add `cloud_firestorm: ^0.9.13+1` under **dependencies**.

## Operate
In order to use the firebase in your app add the `import 'package:cloud_firestore/cloud_firestore.dart';`.

To be able to do the **CRUD** on your database, you need to make a variable that will control it.

```javascript
DocumentReference documentReference = Firestore.instance.collection("<collection-name>").document('document-name');
```

* Create
```javascript
Map<String, dynamic> <var> = {
      <feild_name>: <val>,
    };

documentReference.setData(<var>); //silent

documentReference.setData(<var>).whenComplete((){
	<todo_when_created>;
});
```

* Read
```javascript
documentReference.get().then((datasnapshot){
	datasnapshot.data[<feild_name>]; //value of <feild_name>
});
```
* Update
```javascript
//same as Create
```

* Delete
```javascript
documentReference.delete(); //silent

documentReference.delete().whenComplete((){
	<todo_when_deleted>;
});
```

Snippet that show all db documents:
```javascript
StreamBuilder(
  stream: Firestore.instance.collection("<collection_name>").snapshots(),
  builder: (context, snapshot) {
    return ListView.builder(
      shrinkWrap: true,
      itemCount: snapshot.data.documents.length,
      itemBuilder: (context, i) {
        DocumentSnapshot ds = snapshot.data.documents[i];
        return Row(
          children: <Widget>[
            Expanded(
              child: Text(ds["<feild_name>"].toString()),
            ),
          ],
        );
      },
    );
  },
),
```

Checkout this [exemple](https://github.com/splimter/Flutter/tree/master/Firebase%20Exemple).

## Upload && Download

After Setting up the firebase and link it with the app add in 
* `android\gradle.properties`:
```javascript
android.useAndroidX=true
android.enableJetifier=true
```
* `android\build.gradle`:
```javascript
subprojects {
    project.configurations.all {
        resolutionStrategy.eachDependency { details ->
            if (details.requested.group == 'com.android.support'
                    && !details.requested.name.contains('multidex') ) {
                details.useVersion "26.1.0"
            }
        }
    }
}

```


```javascript
Future<File> _downloadFile(String url, String filename) async {
  var request = await httpClient.getUrl(Uri.parse(url));
  var response = await request.close();
  var bytes = await consolidateHttpClientResponseBytes(response);
  String dir = (await getApplicationDocumentsDirectory()).path;
  File file = new File('/storage/emulated/0/Download/$filename');
  await file.writeAsBytes(bytes);
  return file;
}
```

```javascript
_downloadFile(
    '<url>',
    '<filename>');
```