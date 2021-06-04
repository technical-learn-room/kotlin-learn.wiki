## 개요  
코틀린에서는 `var`로 선언된 `property(프로퍼티)`에 대해 `setter`를 막는 `private set` 기능을 제공하지 않습니다.  
스프링 + 코틀린 환경에서 개발하다보면 `var`로 선언된 프로퍼티의 `setter`를 막아야 하는 경우가 존재합니다.  
하지만 왜 코틀린에서는 프로퍼티의 `private set` 기능을 제공하지 않을까요?  

## 왜 var로 선언된 프로퍼티에 대해 private set 기능이 필요한가요?  
이에 대한 예제는 `JPA`를 사용하기 위한 `Entity`를 구성하는데 있어서 발생합니다.  
처음 코틀린으로 엔티티를 작성하면 보통 다음과 같이 작성하게 됩니다.  
```kotlin
@Entity
@Table(name = "person")
class Person(

    @Column(name = "name")
    val name: String,

    @Column(name = "age")
    val age: Int,
) {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id")
    var id: Long = 0
}
```
근데 이렇게 엔티티로 생성한 `Person` 객체의 상태를 변경하려면 어떻게 해야 할까요?  
`name`과 `age` 프로퍼티는 `val`로 선언했으니 `setter` 없이 `getter`만 존재하게 됩니다.  
그래서 `Person` 객체의 상태를 변경할 수가 없습니다.  
그렇다고 `var`로 선언하자니 아무 의미 없는 `setter`가 생겨 `JPA`의 규칙에 어긋납니다.  
