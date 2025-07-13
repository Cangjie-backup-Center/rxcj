==这是一个反应式编程的简单实现==

```cj
let observable = Observable<Int64>
.iterable([1,2,3])
.subscribe(FuncObserver<Int64>().onNext{v => println(v)})
.withCurrent()
.defer()
```