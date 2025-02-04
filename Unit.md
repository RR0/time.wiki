# Time unit

Time units are referenced by calendar values.

```mermaid
classDiagram
    class TimeUnit {
        name: string
        min: number
        max: number
        duration: number
        validate(value)
    }
    class EDTFValidator {
        name: string
        validate(value)
    }
    TimeUnit --> TimeUnit: subUnit
    TimeUnit --> EDTFValidator: validator
```

A time unit is `Iterable`, which means you can get all its possible values:

```js
  // Will output 0 to 9999 
for (let year of level0YearUnit) {
  const isLeap = GregorianCalendar.isLeap(year)
  console.log(year, isLeap)
}
```

## Implementations

```mermaid
classDiagram
    class TimeUnit {
    }
    class YearUnit {
    }
    TimeUnit <|-- YearUnit
    class MonthUnit {
    }
    TimeUnit <|-- MonthUnit
    class DayUnit {
    }
    TimeUnit <|-- DayUnit
    class HourUnit {
    }
    TimeUnit <|-- HourUnit
    class MinuteUnit {
    }
    TimeUnit <|-- MinuteUnit
    class SecondUnit {
    }
    TimeUnit <|-- SecondUnit
```

### Year unit

```mermaid
classDiagram
    class YearUnit {
        isLeap()$: boolean
    }
```

### Month unit

```mermaid
classDiagram
    class MonthUnit {
        create(monthValue, yearValue): MonthUnit$
    }
```

### Validators

There is a validator implementation that checks that a value is inside an allowed range of values:

```mermaid
classDiagram
    class EDTFValidator {
    }
    class MinMaxValidator {
        min: number
        max: number
    }
    EDTFValidator <|-- MinMaxValidator
```

## Calendar

```mermaid
classDiagram
    class TimeUnit {
    }
    class YearUnit {
    }
    TimeUnit <|-- YearUnit
    class MonthUnit {
    }
    TimeUnit <|-- MonthUnit
    class DayUnit {
    }
    TimeUnit <|-- DayUnit
    class HourUnit {
    }
    TimeUnit <|-- HourUnit
    class MinuteUnit {
    }
    TimeUnit <|-- MinuteUnit
    class SecondUnit {
    }
    TimeUnit <|-- SecondUnit

    class TimeUnits {
    }
    TimeUnit --> TimeUnit: subUnit
    TimeUnits --> TimeUnit: millisecond
    TimeUnits --> TimeUnit: second
    TimeUnits --> TimeUnit: minute
    TimeUnits --> TimeUnit: hour
    TimeUnits --> TimeUnit: day
    TimeUnits --> TimeUnit: month
    TimeUnits --> TimeUnit: year
```
