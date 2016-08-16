### Multicast vs Unicast 

In Rx 4 streams are unicast by default, and can give you all types of issues when you're working with Cycle.
This is one of the largest reasons Staltz, and to a lesser extent I, decided we should create a library that solved this problem.

In Rx 4 it's often very common to need to use `.share()` and `.shareReplay(1)`.
Using `share()` is a necessary for multiple listeners to really get the same events.
Without it, it can be very easy to miss events from 1 listener to the next. 
In XStream, every stream is `share()`d, not by default, but **only** and **always** `share()`d to drop the possibility of running into this footgun ever.

So what about `.shareReplay(1)`, well since XStream is **always** multicast, its a simple extra operator `.remember()`

## Operator comparison

|    RX 4    |   XSTREAM  |
| -----------|------------|
| subscribe(next, error, complete) | addListener({next, error, complete}) |
| map(x => x) | map(x => x) |
| map(10) | mapTo(10) |
| filter(predicate) | filter(predicate) |
| take(1) | take(1) |
| skip(1) | drop(1) |
| last() | last() |
| startWith(x) | startWith(x) |
| takeUntil(stream) | endWhen(stream) |
| scan(fn, seed) | fold(fn, seed) |
| catch(fn) | replaceError(fn) |
| switch() | flatten() |
| let() | compose() |
| shareReplay(1) | remember() |
| doOnNext() | debug() |
| combineLatest(stream1, stream2, fn) | combine(stream1, stream2).map(fn) |

## Extra operators

|    RX 4    |   XSTREAM¹ |
| -----------|------------|
| concat(stream1, stream2) | concat(stream1, stream2) |
| debounce(60) | debounce(60) |
| delay(60) | delay(60) |
| distinctUntilChanged() | dropRepeats() |
| distinctUntilChanged(isEqual) | dropRepeats(isEqual) |
| skipUntil() | dropUntil() |
| flatMap() | flattenConcurrently() |
| - | flattenSequentially() |
| fromEvent(element, eventType) | fromEvent(element, eventType) |
| - | pairwise |
| - | split(separatorStream) |
| - | tween(config) |


¹ All extra operators must be passed as an argument to `.compose()` operator. E.g.: `stream.compose(debounce(60))`
