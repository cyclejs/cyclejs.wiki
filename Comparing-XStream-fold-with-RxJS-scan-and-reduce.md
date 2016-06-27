#XStream v. RxJS fold, scan and reduce

## Conclusions

The following are identical

| xstream | rxjs |
| --- | --- |
| xs.fold(f, i) | rxjs.startWith(i).scan(f) |
| xs.fold(f, i).drop(1) | rxjs.scan(f,i) |
| xs.fold(f, i).drop(1).last().replaceError(() => xs.empty()) | rxjs.reduce(f, i) |

I have not yet confirmed this, but assuming that f has no side-effects, and that i is a left-identity under f.

| xstream | rxjs |
| --- | --- |
| xs.fold(f, i).drop(1) | rxjs.scan(f) |
| xs.fold(f, i).drop(1).last().replaceError(() => xs.empty())  | rxjs.reduce(f) |

## XStream fold

```typescript
const stream$ = xs.fromArray(<Array>);
const f = (acc, curr) => `f(${acc}, ${curr})`;
stream$.fold(f, "i");
```

| Array | Output Stream |
| --- | --- |
| [] | --`i`\ |
| [1] | --`i`--`f(i, 1)`\ |
| [1, 2] | --`i`--`f(i, 1)`--`f(f(i, 1), 2)`\ |
| [1,2,3] | --`i`--`f(i, 1)`--`f(f(i, 1), 2)`--`f(f(f(i, 1), 2), 3)`\  |

Interesting difference is that xstream leads with the singleton initializer.
Rxjs does not.

## Rxjs 5 scan

```typescript
const stream$ = Observable.from(<Array>);
const f = (acc, curr) => `f(${acc}, ${curr})`;
stream$.scan(f, "i");
```

| Array | Output Stream |
| --- | --- |
| [] | --\ |
| [1] | -- `f(i, 1)`\ |
| [1, 2] | -- `f(i, 1) `-- `f(f(i, 1), 2)`\ |
| [1,2,3] |  -- `f(i, 1)` -- `f(f(i, 1), 2)` -- `f(f(f(i, 1), 2), 3)`\ |

Note that scan handles the empty input stream with an initializer differently than reduce.

## Rxjs 5 scan with startWith and no initializer

```typescript
const stream$ = Observable.from(<Array>);
const f = (acc, curr) => `f(${acc}, ${curr})`;
stream$
   .startWith("i")
   .scan(f);
```

| Array | Output Stream |
| --- | --- |
| [] | --`i`\ |
| [1] | -- `i`--`f(i, 1)`\ |
| [1, 2] | --  `i`--`f(i, 1) `-- `f(f(i, 1), 2)`\ |
| [1,2,3] |  -- `i`-- `f(i, 1)` -- `f(f(i, 1), 2)` -- `f(f(f(i, 1), 2), 3)`\ |

Note that these results are identical to the xstream `fold`.

## Rxjs 5 scan without initializer

```typescript
const stream$ = Observable.from(<Array>);
const f = (acc, curr) => `f(${acc}, ${curr})`
stream$.scan(f);
```

| Array | Output Stream |
| --- | --- |
| [] | --\ |
| [1] | -- `1`\ |
| [1, 2] | -- `1` -- `f(1, 2)`\ |
| [1,2,3] |  -- `1` -- `f(1, 2)` -- `f(f(1, 2), 3)` \ |



## Rxjs 5 reduce

```typescript
const stream$ = Observable.from(<Array>);
const f = (acc, curr) => `f(${acc}, ${curr})`
stream$.reduce(f, "i");
```

| Array | Result** |
| --- | --- |
| [] | --`i`\|
| [1] | --`f(i, 1)`\ |
| [1, 2] | -- `f(f(i, 1), 2)` |
| [1,2,3] |  -- `f(f(f(i, 1), 2), 3)`\ |


## Rxjs 5 reduce without initializer

```typescript
const stream$ = Observable.from(<Array>);
const f = (acc, curr) => `f(${acc}, ${curr})`
stream$.reduce(f);
```

| Array | Result** |
| --- | --- |
| [] | --\ |
| [1] | --`1`\ |
| [1, 2] | -- `f(1, 2)`\ |
| [1,2,3] |  -- `f(f(1, 2), 3)`\ |

