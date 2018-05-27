## Swift

- Type aliases  <br>

Makes code more self-documenting and understandable  

Given a struct `Forecast` with date and temperature it's a bit unclear what type is temperature. It could be Celsius, Fahrenheit.. Renaming to `temperatureInFarenheit` is a common solution, however a cleaner one would be using type aliases. Obviously using it for all properties is unnecessary, but for measurable types it's really helpful.

``` Swift
struct Forecast {
    typealias Celsius = Float

    let date: Date
    let temperature: Celsius
}
```