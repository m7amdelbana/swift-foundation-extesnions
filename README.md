# Swift Foundation Extensions

Small extensions for Foundation types that I reuse across iOS projects.

![Swift](https://img.shields.io/badge/Swift-5-F05138) ![iOS](https://img.shields.io/badge/iOS-13.1%2B-000000)

## What is inside

| Type | Helpers |
| --- | --- |
| `String` | `initials`, `firstWord`, `wordCount`, `capitalizedFirstCharacter`, `truncate(to:addEllipsis:)`, `withPrefix(_:)`, `toDouble` |
| `Date` | `timeAgo`, `isLeapYear`, `quarter`, components such as `year` and `month`, and differences such as `days(from:)` |
| `Array` | `unique`, `removeDuplicates()`, `element(at:)` |
| `Double` | `rounded(places:)` |
| `Data` | `utf8String` |
| `Bundle` | `decode(_:from:)` for JSON files in the app bundle |
| `Console` | Logging in debug builds only |

## Usage

```swift
"mohamed elbana".initials
"A long sentence".truncate(to: 6, addEllipsis: true)

[1, 2, 2, 3].removeDuplicates()     // [1, 2, 3]
["a", "b"].element(at: 5)           // nil instead of a crash

3.14159.rounded(places: 2)          // 3.14
Date().days(from: startDate)

let cities = Bundle.main.decode([City].self, from: "cities.json")
```

## Getting started

Copy the files you need from `Swift Foundation Extensions/Extensions`, or open the sample project:

```bash
git clone https://github.com/m7amdelbana/swift-foundation-extesnions.git
cd swift-foundation-extesnions
open "Swift Foundation Extensions.xcodeproj"
```

> Written in 2019 as a learning sample. Some APIs and dependencies have newer versions today.

## Author

**Mohamed Elbana** · [GitHub](https://github.com/m7amdelbana) · [LinkedIn](https://www.linkedin.com/in/mohamed-elbana-a5a214ab)

Questions and suggestions are welcome: please open an issue.
