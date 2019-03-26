# Flutter Advance

## BLOC Pattern

Its a state management system for Flutter recommended by Google developers. It helps in managing state by using **STREAMS** or **REACTIVE** approach. In general terms, data will be flowing from the **BLOC** to the **UI** or from **UI** to the **BLOC** in the form of streams, and make access of data from a central place in your project.

`import 'dart:async';` Support for asynchronous programming, with classes such as **Future** and **Stream**.

`StreamController<T>` This controller allows sending data, error and done events on its stream. This class can be used to create a simple stream that others can listen on, and to push events to that stream.

`Stream<T>` A Stream provides a way to receive a sequence of events. Each event is either a data event, also called an element of the stream, or an error event, which is a notification that something has failed.

[`EventSink<T>`](https://docs.flutter.io/flutter/dart-async/EventSink-class.html#instance-methods) This makes it suitable for capturing the results of asynchronous computations, which can complete with a value or an error.

[`StreamTransformer<S, T>`](https://docs.flutter.io/flutter/dart-async/StreamTransformer/StreamTransformer.fromHandlers.html) To control the processing of data inside a **Stream**.
* 

`Stream<S> transform <S>(StreamTransformer<T, S> streamTransformer)` Applies streamTransformer to this stream.



 