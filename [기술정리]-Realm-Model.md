
## Model
- 간단하게 Object 서브클래스 또는 존재하는 Realm model class로 Realm 데이터 모델 객체 선언 가능
- Realm모델 객체는 Swift객체와 기능이 유사(`like`)하다
- 주요 제한사항은 **생성한 Thread안에서만 사용 가능**
- 관계(Relationships) 및 중첩 데이터 구조는 타입속성이나 List의 타입으로 포함되어 정의 가능
- List instance를 사용하여  Primitive value로 구성된 Collection 모델링 가능

``` swift
import RealmSwift

// Dog model
class Dog: Object {
    dynamic var name = ""
    dynamic var owner: Person? // Properties can be optional
}

// Person model
class Person: Object {
    dynamic var name = ""
    dynamic var birthdate = Date(timeIntervalSince1970: 1)
    let dogs = List<Dog>()
}
``` 

- 실행 시, 코드에 작성된 모든 Model을 분석하므로 코드 상 사용하지 않는 모델도 유효(valid)해야 한다.
- Swift에서 Realm 사용 시, `Swift.reflect(_:)`은 작성한 모델의 정보를 결정하는데 사용되며, `init()` 호출 성공을 필요로 한다.
  이것이 의미하는 것은 `non-optional 속성은 기본값을 가져야 함`을 뜻한다

## Supported property types
- 지원하는 속성 타입 (`Bool`, `Int8`, `Int16`, `Int32`, `Int64`, `Double`, `Float`, `String`, `Date`, `Data`)
- ⚠️ **주의** : `CGFloat`은 플랫폼에 독립적이지 않기 때문에 사용하지 말 것 ⚠️
- `String`, `Date`, `Data` Optional 지정 가능하다.
- Object 속성은 반드시 Optional이여야 한다. (`Object properties must be optional`)
- 숫자를 Optional로 지정하고 싶으면 [RealmOptional](https://realm.io/docs/swift/latest/api/Classes/RealmOptional.html)을 사용


## Required properties

- String, Date, Data속성은 표준 Swift 문법을 사용하여 선언가능 (`optional or required (non-optional`))
- 숫자를 Optional 지정은 `RealmOptional` 사용 (`as assigning to them directly will not work as desire`d, 직접 할당 x)
- RealmOptional으로 선언된 값은 `value`property를 통해 read/write 가능.

``` swift
class Person: Object {
    // Optional string property, defaulting to nil
    @objc dynamic var name: String? = nil

    // Optional int property, defaulting to nil
    // RealmOptional properties should always be declared with `let`,
    // as assigning to them directly will not work as desired
    let age = RealmOptional<Int>()
}

let realm = try! Realm()
try! realm.write() {
    var person = realm.create(Person.self, value: ["Jane", 27])
    // Reading from or modifying a `RealmOptional` is done via the `value` property
    person.age.value = 28
}
```

## Primary keys

- Model의 Primary key 설정은 `Object.primaryKey()`을 override.
- Primary key 선언을 통해 효율적으로 `검색`, `업데이트`가 가능하여, 각 값마다 `고유성` 적용 가능.
- **Primary key가 존재하는 객체가 Realm에 추가되면, Primary key 변경 불가.**

``` swift
class Person: Object {
    @objc dynamic var id = 0
    @objc dynamic var name = ""

    override static func primaryKey() -> String? {
        return "id"
    }
}
```

## Indexing properties
- `String`, `Integer`, `Boolean`, `Date`에 대해 지원
- 속성을 인덱싱하려면, Object.indexedProperties()
- 기본키와 동일하게, 인덱스를 재정의하면 write가 약간 느려지나(slightly slower), 비교연산자를 사용하는 쿼리에서는 더 빠름
- 인덱스 저장을 위해 Realm 파일을 약간 크게 만든다.
- 특정 상황(specific situations)에서 `읽기 성능을 최적화 할 때만 사용하는 것`이 가장 좋다.

``` swift
class Book: Object {
    @objc dynamic var price = 0
    @objc dynamic var title = ""

    override static func indexedProperties() -> [String] {
        return ["title"]
    }
}
```

## Ignoring properties
- 모델 field 중 저장하고 싶지 않은 영역이 있으면, `Object.ignoredProperties()`를 재정의. (일반적인 동작에 대해 영향 X)
- ivars에 의해 뒷받침되고, setter, getter를 자유롭게 무시할 수 있다(?). (they’ll be backed by ivars, and you can freely override their setters and getters)
- 무시된 속성은 Realm의 특정 기능을 지원하지 않는다. (쿼리 사용 불가 및 nofication을 트리거 하지 않음)
- `KVO를 통해 observing은 가능`

``` swift
class Person: Object {
    @objc dynamic var tmpID = 0
    var name: String { // read-only properties are automatically ignored
        return "\(firstName) \(lastName)"
    }
    @objc dynamic var firstName = ""
    @objc dynamic var lastName = ""

    override static func ignoredProperties() -> [String] {
        return ["tmpID"]
    }
}
```

## Property attributes

## Property cheatsheet
- [Model Property 선언 시, 참조표](https://realm.io/docs/swift/latest/#property-cheatsheet)


