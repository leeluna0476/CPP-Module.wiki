# C casts
C 언어는 대부분의 타입 간 강제 변환을 허용한다.<br>
정수 / 부동소수점 자료형, 정수 / 포인터 자료형, 포인터 / 포인터 자료형, 구조체와 같이 유저가 직접 설계한 자료형 간의 강제 타입 변환이 가능하다.
```c
int main()
{
    int     a = 40;
    int*    p = &a;
    char*   s = (char*)p;

    int*    p2 = (int*)a;
    // ...
}
```

`int*   p2 = (int*)a`와 같이 정수값을 그대로 주소값으로 포인터에 저장하게 되면, 그 주소를 읽어들였을 때 무슨 일이 벌어질지 보장할 수 없다. C언어는 유연하지만 개발자에게 많은 책임을 지운다.

C++에서는 이를 보완하기 위해 용도에 따라 타입 변환의 종류를 구분하며, 용도에 맞지 않는 변환은 엄격하게 제한한다.

# C++ casts
> 예제 출처: [soen.kr](https://www.soen.kr)

C++에서 사용하는 타입 변환 방법에는 4가지가 있다.
- static cast
- dynamic cast
- reinterpret cast
- const_cast

## static cast
static cast는 논리적으로 변환 가능한 타입만 변환을 허용한다.

정수 자료형과 부동소수점 자료형끼리는 변환이 가능하다.

포인터 자료형끼리는 클래스 상속 관계가 아니라면 변환이 불가능하다.
```cpp
#include <Turboc.h>

class Parent { };
class Child : public Parent { };

void main()
{
     Parent P,*pP;
     Child C,*pC;
     int i=1;

     pP = static_cast<Parent *>(&C);  // 가능
     pC = static_cast<Child *>(&P);   // 가능하지만 위험
     pP = static_cast<Parent *>(&i);  // 에러
     pC = static_cast<Child *>(&i);   // 에러
}
```
`pP`와 같이 자식 클래스의 타입을 부모 클래스의 타입으로 변환하는 것을 상속의 위쪽 계층으로 올라간다는 뜻으로 **업 캐스팅**이라고 부른다. 이 경우 `pP`로 가리킬 수 있는 모든 멤버는 `C`에도 포함되어 있기 때문에 문제가 없다.

`pC`와 같이 부모 클래스의 자료형을 자식 클래스의 타입으로 변환하는 것을 상속의 아래쪽 계층으로 내려간다는 뜻으로 **다운 캐스팅**이라고 부른다. 이 경우 부모 클래스에 포함되지 않은 멤버가 자식 클래스에 존재할 수 있으므로 `pC`로 부모에게 없는 멤버를 참조할 경우 무슨 일이 벌어질지 보장할 수 없다. static cast는 클래스끼리 단순히 상속 관계에 있기만 하다면 변환을 허용하기 때문에 이러한 부분에 주의해야 한다.

static cast는 문법적으로 문제가 없는 타입을 판별하여 캐스팅을 하므로 컴파일 타임에 이루어진다.

## dynamic cast
dynamic cast는 포인터 또는 레퍼런스의 타입을 변환한다. 포인터는 포인터끼리, 레퍼런스는 레퍼런스끼리 변환해야 한다.

위에서 제시된 다운 캐스팅의 문제점으로 인해, dynamic cast는 다운 캐스팅을 조건적으로 허용한다.
```cpp
#include <Turboc.h>

class Parent
{
public:
     virtual void PrintMe() { printf("I am Parent\n"); }
};

class Child : public Parent
{
private:
     int num;

public:
     Child(int anum=1234) : num(anum) { }
     virtual void PrintMe() { printf("I am Child\n"); }
     void PrintNum() { printf("Hello Child=%d\n",num); }
};

void main()
{
     Parent P,*pP,*pP2;
     Child C,*pC,*pC2;

     pP = &P;
     pC = &C;

     pP2 = dynamic_cast<Parent *>(pC);    // 업 캐스팅-항상 안전하다.
     pC2 = dynamic_cast<Child *>(pP2);    // 다운 캐스팅-경우에 따라 다르다.
     printf("pC2 = %p\n",pC2);
     pC2 = dynamic_cast<Child *>(pP);     // 캐스팅 불가능
     printf("pC2 = %p\n",pC2);
}
```

업 캐스팅은 이 캐스팅 방법이 있으나 마나 가능하다.

다운 캐스팅은 **포인터의 정적 타입과 캐스팅되는 객체의 실제 타입이 일치하는 경우**에만 가능하다.
그렇지 않은 경우에는 캐스팅을 거부하고 `NULL` 포인터를 반환한다. 레퍼런스를 캐스팅할 경우 `badcast` 에러를 던지기 때문에 반드시 `try`문 안에서 캐스팅을 하고 `catch`문으로 에러를 확인해야 한다.

### RTTI (Run Time Type Information)
dynamic cast는 static cast와 다르게 런타임에 이루어진다.

가상함수를 포함하고 있는 클래스가 있을 때, 컴파일러는 클래스 단위로 vtable(virtual function table)을 작성하고, 각 클래스에 `vptr`라는 멤버 변수와 이를 초기화하는 코드를 작성한다. vtable의 실제 주소는 런타임 시 할당되기 때문에 컴파일러는 vtable에 상대 주소를 지정한다. 운영체제의 로더는 실행 파일을 메모리에 로드할 때 이 상대 주소를 절대 주소로 변환한다.

객체의 타입에 대한 정보 또한 이 vtable에 저장되는데, **객체는 런타임에 생성되고 `vptr` 또한 런타임에 초기화되기 때문에 객체의 타입 검사 또한 런타임에서 이루어진다.** 이러한 실시간 타입 정보 확인을 RTTI라고 부른다.

dynamic cast는 다운 캐스팅이 일어날 때 객체의 `vptr`를 참조하여 vtable에 기록된 타입 정보를 확인한다. 이 타입이 포인터의 정적 타입과 맞지 않는 경우 에러를 일으키는 것이다.
