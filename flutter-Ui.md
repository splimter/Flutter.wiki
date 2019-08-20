# Flutter UI
## Scaffold

## AppBar

```dart
appBar: AppBar(
  leading: CircleAvatar(child: Text("AB"),),
  elevation: 10,
  actionsIconTheme: IconThemeData(color: Colors.deepPurple),
  title: Text("Title"),
  centerTitle: true,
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
```

### SliverAppBar

```dart
Scaffold(
  body: NestedScrollView(
    headerSliverBuilder: (BuildContext context, bool innerBoxIsScrolled) {
      return <Widget>[
        SliverAppBar(
          expandedHeight: 200.0,
          floating: false,
          pinned: true,
          flexibleSpace: FlexibleSpaceBar(
              centerTitle: true,
              title: Text("Collapsing Toolbar",
                  style: TextStyle(
                    color: Colors.white,
                    fontSize: 16.0,
                  )),
              background: Image.network(
                "https://images.pexels.com/photos/396547/pexels-photo-396547.jpeg?auto=compress&cs=tinysrgb&h=350",
                fit: BoxFit.cover,
              )),
        ),
      ];
    },
    body: Center(
      child: Text("Sample Text"),
    ),
  ),
)
```

## bottomNavigationBar

```dart
class _MyHomePage extends State<MyHomePage> {
  int _selectedIndex = 0;

  void _onItemTap(int value) {
    setState(() {
      _selectedIndex = value;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      bottomNavigationBar: BottomNavigationBar(
        items: <BottomNavigationBarItem>[
          BottomNavigationBarItem(
            icon: Icon(Icons.mail),
            title: Text('Inbox'),
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.people),
            title: Text('Contacts'),
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.calendar_today),
            title: Text('Calendar'),
          ),
        ],
        fixedColor: Colors.deepPurple,
        onTap: _onItemTap,
        currentIndex: _selectedIndex,
      ),
      body: [
        Inbox(),
        Contacts(),
        Calendar(),
      ].elementAt(_selectedIndex),
    );
  }
}
```

`Inbox`, `Contacts` and `Calendar` are all same.

```dart
class Inbox extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Container(
      child: Center(
        child: Text("This Is Inbox"),
      ),
    );
  }
}
```

## Custom Loading Widget
[Flutter Spinkit](https://pub.dev/packages/flutter_spinkit), A collection of loading indicators animated with flutter. Heavily inspired by @tobiasahlin's SpinKit.