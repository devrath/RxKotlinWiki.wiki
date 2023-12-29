<div align="center">
<img width="630" alt="Screenshot 2023-12-29 at 9 43 29 AM" src="https://github.com/devrath/RxKotlinWiki/assets/1456191/9e440e03-53ec-4f57-8bc3-8282b367af07">
</div>

## `What is the Ignore Elements operator ?`
* Here basically all the emissions are ignored 
* It allows only `onError` and `onComplete` to its downstream.


## `Code`
```kotlin
    // Create the observable
    private val ignoreElementsPublishSubject = PublishSubject.create<String>()

    // Create the observable
    private fun subscribeIgnoreElementsPublishSubject(){
        ignoreElementsPublishSubject.ignoreElements().subscribeBy(
            onError = { println("Error Triggered") },
            onComplete = { println("Complete Triggered") }
        ).addTo(subscription)
    }

    // Demo
    fun ignoreElementsDemo() {
        // Attach the observer to observable publish subject
        subscribeIgnoreElementsPublishSubject()
        // Publish some elements
        ignoreElementsPublishSubject.onNext(episodeI)
        ignoreElementsPublishSubject.onNext(episodeII)
        // Indicate completion of stream
        ignoreElementsPublishSubject.onComplete()
    }
```
## `Output`
```kotlin
Complete Triggered
```