# Flutter Advance

## BLOC Pattern

Its a state management system for Flutter recommended by Google developers. It helps in managing state by using **STREAMS** or **REACTIVE** approach. In general terms, data will be flowing from the **BLOC** to the **UI** or from **UI** to the **BLOC** in the form of streams, and make access of data from a central place in your project.

**We use bloc instead of StateFullWidgets to share information around our app**

`import 'dart:async';` Support for asynchronous programming, with classes such as **Future** and **Stream**.

`StreamController<T>` This controller allows sending data, error and done events on its stream. This class can be used to create a simple stream that others can listen on, and to push events to that stream.

`Stream<T>` A Stream provides a way to receive a sequence of events. Each event is either a data event, also called an element of the stream, or an error event, which is a notification that something has failed.

[`EventSink<T>`](https://docs.flutter.io/flutter/dart-async/EventSink-class.html#instance-methods) This makes it suitable for capturing the results of asynchronous computations, which can complete with a value or an error.

[`StreamTransformer<S, T>`](https://docs.flutter.io/flutter/dart-async/StreamTransformer/StreamTransformer.fromHandlers.html) To control the processing of data inside a **Stream**.


`Stream<S> transform <S>(StreamTransformer<T, S> streamTransformer)` Applies streamTransformer to this stream.

## RXDart

RxDart is an implementation of the popular reactiveX api for asynchronous programming, leveraging the native Dart Streams api.

add `rxdart: ^0.16.7` as **dependencies**.

`Observable<T>` A wrapper class that extends Stream. It combines all the Streams and StreamTransformers contained in this library into a fluent api.

[`combineLatest2<A, B, T>`](https://pub.dartlang.org/documentation/rxdart/latest/rx/Observable/combineLatest2.html) Merges the given Streams into one Observable sequence by using the combiner function whenever any of the observable sequences emits an item.

[`BehaviorSubject<T>`](https://pub.dartlang.org/documentation/rxdart/latest/rx/BehaviorSubject-class.html) A special **StreamController** that captures the latest item that has been added to the controller, and emits that as the first item to any new listener
 
### Stream Exemple

Making a Validator:
```javascript
final <var> =
	StreamTransformer<T, T>.fromHandlers(handleData: (<data>, sink) {
		if (<validat_condition>)
			sink.add(<data>);
		else
			sink.addError('msg');
});
```

Add data to Stream in **bloc**:
```javascript
Stream<T> get <varS> => <privateVar>.stream.transform(<validatorName>);
```

When the data change:
```javascript
Function(T) get <varC> => <privateVar>.sink.add;
```

Widgets use **StreamBuilders** to change their contents depending on values coming a stream.

can be used:
```javascript
stream: <bloc>.<varS>,
.
.
onChanged:  <bloc>.<varC>,
```

Checkout this [exemple](https://github.com/splimter/Flutter/tree/master/App03/lib).