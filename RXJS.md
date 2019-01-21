```javascript
/**
 * Rxjs Examples and uses
 */
import * as Rx from 'rxjs';
import { map } from 'rxjs/operators'
var observable = new Rx.Observable.create(observer => {
  observer.next(1);
  observer.next(2);
});

observable.pipe(map(x=> x*2)).subscribe(response => {
  console.log(response);
});


var subject = new Rx.Subject();

subject.subscribe(response => {
  console.log(response);
})
subject.next(1);
subject.next(2);
subject.next(8);

/**
 * A BehaviorSubject holds one value. When it is subscribed it emits the value immediately. A Subject doesn't hold a value.
 */

var behaveSubject = new Rx.BehaviorSubject(5);

// behaveSubject.next(1);
// behaveSubject.next(2);

behaveSubject.subscribe(response => {
  console.log(response);
});

behaveSubject.next(9);

var list = Rx.of('Himanshu', 'Kumar', 'Kesarvani');
list.subscribe(response => {
  console.log(response);
});
```

[https://stackblitz.com/edit/js-examples-created](https://stackblitz.com/edit/js-examples-created)