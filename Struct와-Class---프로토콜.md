## 요구사항
```
요구사항에 따라 해당 관련 내용을 조사 및 정리하고,진행 중 새로 배우거나 궁금한 점 정리
```

1. Struct 구현하기
- 이름과 나이를 저장하는 User Struct를 작성하고, 두 명의 독립적인 사용자 인스턴스를 생성해주세요.
- 두 인스턴스의 값을 변경한 후, 각 인스턴스가 서로 독립적임을 확인하세요.
2. Class 사용 예제:
- 이름과 나이를 저장하는 User Class를 작성하고, 두 개의 사용자 참조를 생성해주세요. 
- 한 참조의 값을 변경한 후, 두 참조가 동일한 값을 공유하는지 확인하세요.


3. Greetable 프로토콜:
- greet() 메서드를 포함한 Greetable 프로토콜을 정의합니다.
- Person Struct와 Robot Class에서 이 프로토콜을 채택하고 구현하세요.
- Person은 이름을 활용하여 인사를 출력, Robot은 고유 ID를 활용해 인사를 출력합니다.
4. 프로토콜 확장(Extension):
- Greetable 프로토콜에 기본 구현을 추가하여 greet() 메서드가 기본적으로 "Hello!"를 반환하도록 하세요.
- 기본 구현을 사용하지 않고 고유 인사를 반환하는 Alien Struct를 추가로 구현하세요.


## 수행 결과
> 코드
```swift
//1. Struct
struct User {
    var name: String
    var age: Int
}
//2. Class
class User {
    var name: String
    var age: Int
}
//3. Protocol
protocol Greetable {
    func greet() -> String
}
//4. Extension
extension Greetable {
    func greet() -> String {
        return "Hello!"
    }
}
```
> 조사 및 블로그 정리

[[SWIFT] 클래스/구조체 #5](https://quarang.tistory.com/21)

[[iOS] - protocol이란?](https://quarang.tistory.com/89)

[[iOS] - protocol을 사용하는 이유](https://quarang.tistory.com/90)

