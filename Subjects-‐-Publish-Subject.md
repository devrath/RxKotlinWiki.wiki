<img width="640" alt="S PublishSubject" src="https://github.com/devrath/RxKotlinWiki/assets/1456191/520722ef-38e9-4522-9ad0-72c10476646f" class="center">

## `Description`
* It starts with an empty value
* The subject starts emitting the new emissions
* Say `FirstSubscriber` that subscribes to it gets the emissions 
* Now a `SecondSubscriber` that subscribes to the `subject` will get only the new emissions fro the time it got subscribed to and older emissions are not received by `SecondSubscriber`.

## `Code`
```kotlin
class PublishSubjectDemoVm @Inject constructor(context: Application) : AndroidViewModel(context) {

    private val subject = PublishSubject.create<String>()
    private val disposable = CompositeDisposable()


    fun demo() {
        // Subscriber - 1
        subject.subscribeBy(
            onNext = { println("Subscriber-1:-> $it") },
            onError = { println("Subscriber-1:-> Error") },
            onComplete = { println("Subscriber-1:-> Complete") }
        ).addTo(disposable)

        subject.onNext(episodeI)

        // Subscriber - 2
        subject.subscribeBy(
            onNext = { println("Subscriber-2:-> $it") },
            onError = { println("Subscriber-2:-> Error") },
            onComplete = { println("Subscriber-2:-> Complete") }
        ).addTo(disposable)

        subject.onNext(episodeII)

        // Subscriber - 3
        subject.subscribeBy(
            onNext = { println("Subscriber-3:-> $it") },
            onError = { println("Subscriber-3:-> Error") },
            onComplete = { println("Subscriber-3:-> Complete") }
        ).addTo(disposable)

        // Indicate onComplete of the publish subject
        subject.onComplete()

        // Try to publish a new onNext event
        subject.onNext(episodeIII)
    }


    override fun onCleared() {
        super.onCleared()
        disposable.clear()
    }

}
```
## `Output`
```kotlin
Subscriber-1:-> The Phantom Menace
Subscriber-1:-> Attack of the Clones
Subscriber-2:-> Attack of the Clones
Subscriber-1:-> Complete
Subscriber-2:-> Complete
Subscriber-3:-> Complete
```

## `Observation`
Note once onComplete is added, Even if you try to emit a new event, All `onComplete` event of all the subscribers are triggered