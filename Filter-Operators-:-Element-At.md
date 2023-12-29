<div align="center">

<img width="629" alt="Screenshot 2023-12-29 at 10 18 09 AM" src="https://github.com/devrath/RxKotlinWiki/assets/1456191/8d099e8b-1e5a-4f8e-b3a9-7074620c63c5">

</div>

## `What is the ElementAt operator ?`
* This operator helps you to receive only the `onNext` emission of an element at a particular position. 
* It ignores all the other `onNext` elements.
* It also allows `onError` and `onComplete` emissions.

## `Code`
```kotlin
    // Create the observable
    private val elementAtObservable = PublishSubject.create<String>()

    // Create the observer
    private fun subscribeElementAt(){
        elementAtObservable.elementAt(1).subscribeBy(
            onSuccess = { println("Element printed:-> $it") },
            onError = { println("Error Triggered") },
            onComplete = { println("Complete Triggered") }
        )
    }

    fun elementAtDemo() {
        // Subscribe the observer to the observable
        subscribeElementAt()
        // Publish some elements
        elementAtObservable.onNext(episodeI)
        elementAtObservable.onNext(episodeII)
        elementAtObservable.onNext(episodeIII)
        // Indicate completion of stream
        elementAtObservable.onComplete()
    }
```

## `Output`
```kotlin
// When trigger for the first time
Element printed:-> Attack of the Clones
// When triggered again only the complete event is triggered
Complete Triggered
```