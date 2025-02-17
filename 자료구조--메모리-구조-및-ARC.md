## 요구사항
1. 큐(Queue) 구현하기:
- 정수를 저장하는 Queue 구조체를 구현하세요.
- enqueue()로 데이터를 삽입하고, dequeue()로 데이터를 제거합니다.
- 큐의 현재 상태를 출력하는 메서드를 추가하세요.

2. 스택(Stack) 구현하기:
- 문자열을 저장하는 Stack 구조체를 구현하세요.
- push()로 데이터를 삽입하고, pop()으로 데이터를 제거합니다.
- 스택의 최상단 값을 반환하는 메서드를 추가하세요.

1. 순환 참조 문제 구현:
- 두 클래스를 생성하세요:
- Person 클래스: 이름을 저장하는 속성(name)과 애완동물(pet) 속성을 가짐.
- Pet 클래스: 주인(owner) 속성을 가짐.
- 서로를 참조하는 인스턴스를 생성하고 순환 참조 문제를 확인하세요.

2. 순환 참조 해결:
- weak 키워드를 사용해 순환 참조 문제를 해결하세요.
- 해결 후, 두 인스턴스가 정상적으로 메모리에서 해제되는지 확인하세요.

## 수행결과
> 코드

```swift

//큐 구현
struct Queue<T>{
    private var elements: [T] = []
    mutating func enqueue(_ element: T) {
        elements.append(element)
    }
    mutating func dequeue() -> T? {
        return elements.isEmpty ? nil : elements.removeFirst()
    }
    func current()->[T]{
        elements
    }
}
//스택 구현
struct Stack<T> {
    private var elements: [T] = []
    
    mutating func push(_ element: T) {
        elements.append(element)
    }
    mutating func pop() -> T? {
        return elements.popLast()
    }
    func current()->T?{
        elements.first
    }
}
//순환 참조 문제
class Person {
    var name: String
    var pet: Pet?

    init(name: String) {
        self.name = name
    }
}

class Pet {
    var owner: Person?
}

let person = Person(name: "Alice")
let pet = Pet()

person.pet = pet
pet.owner = person // 순환 참조 발생

//순환 참조 해결
class Pet {
    weak var owner: Person?
}

```

> 자료조사 및 블로그

[[자료구조] #스택(Stack)](https://quarang.tistory.com/26)
