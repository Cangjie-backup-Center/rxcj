==这是一个反应式编程的简单实现==

```cj
let observable = Observable<Int64>
.iterable([1,2,3])
.subscribe(FuncObserver<Int64>().setNextFunc{v => println(v)})
.withCurrent()
.defer()

observable.dispose()// 每次获取下次数据前都会检查内部变量disposed_，disposed是false的立即结束。dispose()修改disposed_为true。
//disposed_类型是AtomicBool
```