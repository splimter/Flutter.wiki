# Flutter FAQ

## MediaQuery.of()
### Q
Flutter Error: MediaQuery.of() called with a context that does not contain a MediaQuery

### A
You need a `MaterialApp` or a `WidgetsApp` arround your widget. They provide the MediaQuery.

[source](https://stackoverflow.com/questions/50214338/flutter-error-mediaquery-of-called-with-a-context-that-does-not-contain-a-med)

