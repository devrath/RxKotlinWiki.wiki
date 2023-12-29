<div align="center">

<img width="626" alt="Screenshot 2023-12-29 at 1 25 27 PM" src="https://github.com/devrath/RxKotlinWiki/assets/1456191/01ec7c7b-2fd6-4b1d-8c4b-ec06f3e77f5f">

</div>

## `What is the Map operator ?`
* As you can see in the code below using the map operator, We can convert from one to another form
* In our example, We have converted from string to integer

## `Code`
```kotlin
    private val mapSubject = PublishSubject.create<String>()

    private fun subscribeMapOperation(){
        mapSubject.map {
            Integer.valueOf(it)
        }.subscribeBy(
            onNext = {
                if (it is Int) {
                    println("Element printed:-> $it")
                }
            },
            onError = { println("Error Triggered") },
            onComplete = { println("Complete Triggered") }
        ).addTo(subscription)
    }

    fun demoMap() {
        // Subscribe
        subscribeMapOperation()
        // Emit elements
        mapSubject.onNext("1")
        mapSubject.onNext("2")
        mapSubject.onNext("3")
        mapSubject.onComplete()
    }
```

## `Output`
```kotlin
Element printed:-> 1
Element printed:-> 2
Element printed:-> 3
Complete Triggered
```