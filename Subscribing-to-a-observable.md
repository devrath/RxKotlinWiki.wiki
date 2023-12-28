## `Subscribing to an observable using Subscribe`
**`Code`**
```kotlin
        val observableMovieList = listOf( episodeI, episodeII, episodeIII ).toObservable()

        observableMovieList.subscribe{
            println("Result-> $it")
        }
```
**`output`**
```kotlin
Result-> The Phantom Menace
Result-> Attack of the Clones
Result-> Revenge of the Sith
```
## `Subscribing to an observable using SubscribeBy`
**`Code`**
```kotlin
        val observableMovieList = listOf( episodeI, episodeII, episodeIII ).toObservable()

        observableMovieList.subscribeBy(
            onNext = {
                println("Result-> $it")
                     },
            onError = {
                println("ErrorMessage-> ${it.localizedMessage}")
            },
            onComplete = {
                println("Emissions are complete")
            }
        )    
```
**`output`**
```kotlin
Result-> The Phantom Menace
Result-> Attack of the Clones
Result-> Revenge of the Sith
Emissions are complete
```