These are some naming conventions that are used throughout the API.

## When

*When* is used for "valves" that will trigger a series of events.

* `when(Stream<bool> toggle)`. Delivers values when the `toggle` valve is true.
* `bufferWhen(Stream<bool> toggle)`. Delivers buffered values and new values when the `toggle` valve is true.

## On

*On* is used when a single value should be produced when another stream produces a value.

* `isWaitingOn(Stream other)`. Delivers `true` or `false`.
* `sampleOn(Stream other)`. Delivers a value when `other` delivers a value.

## Each

*Each* is used when a value should be produced at deterministic events.

* `sampleEachPeriod(Duration duration)`. Delivers an event at each interval.
* `bufferEachPeriod(Duration durration)`. Delivers an event of buffered values at each interval.
* `bufferEachCount(int count)`. Delivers an event of buffered values when the buffer hits `count`.

## Until

*Until* is used when a stream should be start/stop.

* `skipUntil(Stream stream)`. Skips values until `stream` produces a value.
* `takeUntil(Stream stream)`. Takes values until `stream` produces a value.