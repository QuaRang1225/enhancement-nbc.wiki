

## 요구사항

1. 간단한 Publisher와 Subscriber 만들기:
- 배열 `[10, 20, 30, 40, 50]`을 Publisher로 생성하고, 각 값을 2배로 변환한 후 출력하세요.

2. Just Publisher 사용:
- 단일 값 100을 제공하는 `Just`를 사용하여 값을 변환(`+50`)하고 출력하세요.


1. URLSession과 Combine 사용:
- Combine을 사용해 네트워크 요청을 수행하고 결과를 출력하세요.
- API: https://jsonplaceholder.typicode.com/todos/1
- 요청 결과의 title 값을 출력하세요.

2. Timer Publisher 사용:
- 1초마다 현재 시간을 출력하는 Combine 타이머를 생성하세요.
- 5초 후에는 구독을 취소하세요.

## 수행결과

> 코드
```swift
import Combine
import Foundation

//Combine 구현
let numbers = [10, 20, 30, 40, 50].publisher
numbers
    .map { $0 * 2 }
    .sink { print($0) }

//Just 구현
let justPublisher = Just(100)
justPublisher
    .map { $0 + 50 }
    .sink { print($0) }

//비동기 데이터 처리
let url = URL(string: "https://jsonplaceholder.typicode.com/todos/1")!
var cancellable: AnyCancellable?

cancellable = URLSession.shared.dataTaskPublisher(for: url)
    .map { $0.data }
    .decode(type: Todo.self, decoder: JSONDecoder())
    .sink {
        print("completion: \($0)")
    } receiveValue: {
        print("title: \($0.title)")
    }

struct Todo: Codable {
    let title: String
}

//Timer 구현
let timer = Timer.publish(every: 1.0, on: .main, in: .common).autoconnect()
var cancellable: AnyCancellable?

cancellable = timer
    .sink { print($0) }

DispatchQueue.main.asyncAfter(deadline: .now() + 5) {
    cancellable?.cancel()
}
```

> 자료

[[[iOS] - URLSession VS Alamofire](https://quarang.tistory.com/58)](https://quarang.tistory.com/58)