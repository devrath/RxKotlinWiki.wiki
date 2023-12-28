<img width="640" alt="S PublishSubject" src="https://github.com/devrath/RxKotlinWiki/assets/1456191/520722ef-38e9-4522-9ad0-72c10476646f" class="center">

## `Description`
* It starts with an empty value
* The subject starts emitting the new emissions
* Say `FirstSubscriber` that subscribes to it gets the emissions 
* Now a `SecondSubscriber` that subscribes to the `subject` will get only the new emissions fro the time it got subscribed to and older emissions are not received by `SecondSubscriber`.