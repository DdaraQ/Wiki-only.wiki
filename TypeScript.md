# 왜 써야 하는가

## 기능의 추가
- 인터페이스
- 추상 클래스
- Algebaraic Data Type

## 혁신의 자유로움
- 확장

## TypeScript의 장점

### 익숙함
타입 체크, 인터페이스, 클래스 기반의 디자인 패턴은 이미 익숙함
전통적인 OOP가 디자인 및 개발, 논의에 편리

### 커뮤니티

### 툴체인
1. Visual Studio
2. Sublime text
3. Atom
4. Eclipse
5. Emacs
6. WebStorm
7. Vim

### 자바스크립트 표준과 상호 호환
 - Javascript로 작성하여도 동작하는데 이상 없다 -> 필요한 기능만 사용
 - 기능을 많이 혹은 적게 사용하는것은 사용자에게 달려있다.

## 필요성 인식
Javascript가 규모 어플리케이션에 적합하지 않음

## 목표
1. 클래스 모듈 정적타입 지원
2. open standard 및 크로스 플랫폼 지원

# 설치
```shell
npm install -g typescript
```

# typescript 파일 생성
```shell
vi example.ts
```

# 컴파일
```shell
tsc example.ts
```


# 공부를 위한 paly ground

https://www.typescriptlang.org/play/

# 자료형

## boolean

true / false 값을 가짐

```typescript
let 변수명: boolean = true; // 불리언
```

## number

부동 소수점 값, 16진수 및 10진수 외 binary, 8진수 지원

```typescript
let 변수명: number = 0; // 숫자
let 변수명: number = 0.1; // 소수점
let 변수명: number = 0x0000; // 헥사
let 변수명: number = 0b0000; // 바이너리
let 변수명: number = 0o000; // 옥탈
```

## strng

문자열 ( ' ', " " 지원), ${expr} 을 이용하여 표현식 포함

```typescript
let 변수명: string = 'string'; // "" 사용 가능

// ${expr 설명}
let name:string = 'taeng';
let hiTaeng:string = 'Hi ${name}';
console.log(hiTaeng);
// result : Hi taeng
```

## Array

JS 에서의 배열, 두가지 생성 방법이 존재한다.

```typescript
//첫번째 방법
let 배열명: number[] = [1,2,3]; // 숫자 배열
// 두번째 방법
let 배열명: Array<number> = [1,2,3]; // 숫자 배열
```

## Tuple

인덱스를 통해 접근 가능하며, 변수 선언에 포함되지 않는 요소에 대한 접근은 union 타입으로 사용

```typescript
let tp: [string,number]; // 선언
tp = ['hi',0]; // 초기화
console.log(x[0]); // 인덱스를 통한 접근
```

## Enum

 Dataset에 친숙한 이름 부여 하기 위해 사용된다. 기본적으로 0부터 번호 매기기 시작하며 값을 수동으로 설정 가능

```typescript
enum People {taeng, hong kang} // 이넘 선언
let Person p = People.taeng; // p = 0

enum People {taeng = 3, hong = 2, kang = 1} // 값을 수동으로 지정한 이넘 선언
let Person p = People.taeng; // p = 3
```

## Any

 타입이 지정되지 않는 타입이다. 주로 다른 모듈에서 값을 가져오는데 뭐가 들어올지 모를때 사용하며 컴파일시 타입 검사를 스킵한다

```typescript
let something:any = 1;
something = '1';
something = true;
```

## void

빈 값을 의미한다. undefined 와 null을 포괄하는 자료형이며 리턴값에 주로 사용된다. undefined와 null 만 할당 가능하다.

```typescript
// 함수 예제
function someFunc(): void{
 // function codes
}
// 변수 예제
let u: void = undefined;
let n: void = null;
```

## null 과 undefined

둘다 비어있는 값을 의미하지만 의미가 약간 다르다. null의 경우 지정된 변수가 비어있음을 의미하고, undefined의 경우 변수가 아무것도 가르키지 않는것을 의미한다.

--strictNullChecks 플래그를 사용하면 void에서는 null과 undefined 를 모두 사용가능하고, null은 null만 undefined는 undefined만 사용 가능하다

string or null or undefined 변수를 사용하고싶으면 union 변수를 사용하여야 한다 
  (```let a : string | void ```)


```typescript
// --strictNullChecks 플래그 사용시
// void는 둘다 사용 가능
let v: void = undefined;
let v: void = null;
// 각각 자신의 자료형밖에 받지 못함
let u: undefined = undefined;
let n: null = null;
```

## Type assertion

특정 변수의 타입에 관하여 컴파일러보다 작성자가 더 많은 정보를 알고있다고 판단할때 사용한다.
타입을 강제로 형변환 시켜주는 방법으로써 두가지 방법을 지원한다
 
 - angle bracket
 - as

```typescript
//angel bracket
let val: any = 'string';
let valLen: number = (<string>val).length;

// as
let val: any = 'string';
let valLen: number = (val as string).length;
```
특이사항으로는 jsx(typescript + xml, reactjs 에서 사용)와 함께 사용할때에는 as만 허용된다

# 변수 선언

## var
JS에서 지원되는 기본적인 자료 선언이다.

### 문제점

기존의 JS에서는 여러가지 문제점이 있는데 그중에 중첩 함수에서의 엑세스, scope 규칙, 변수 캡쳐 단점등을 설명하겟다.

#### 중첩 함수에서 엑세스 가능

```typescript
function f (){
    var i = 10;
    return function g(){
        var j = i + 1;
        return j;
    }
}
var g = f();
g();
```
function f() 는 function g()를 리턴하는데, 여기에서 g() 함수는 var i 에 대하여 권한이 없어야 하나 아무런 이상없이 11이 리턴된다. 

#### scope 규칙

```typescript
function f (val : boolean){
    if (val) var a = 10;
    return a;
}
f(true)  // return 10
f(false)  // return undefined
```
var a 는 val이 true일때 if문 블록 안에서 생성되지만 if문 밖에서 접근이 됨을 볼 수 있다.
일반적인 경우, return 문에서 a에 접근을 하지 못해야 맞다.

#### variable capturing quirks

```typescript
for(var i = 0; i < 10; i++ )
    setTimeout(function(){ console.log(i) },100*i);

/**
return
10
10
...
10
**/
```
일반적인 경우 i의 값은 0부터 9까지 출력 될 것으로 예상하지만, 실제 코드를 돌려보면 10이 10번 출력된다. 그 이유는 var로 선언한 변수가 setTimeout에 걸려있는 동안 for loop가 실행되고, 그사이 증가한 10만 10번 찍히는 것이다.


## let
var와 동일한 방식으로 작성한다. 위에 위치한 var와는 다른 특성을 가진다.

### Block-scoping
가장 가까운 블록 외부 / for loop 외부에서 사용 불가

### 재선언과 Shadow

같은 블록에서 재선언 불가하다 따라서 다른 블록에서 선언되어야 한다.

###  variable capturing quirks

```typescript
for(let i = 0; i < 10; i++ )
    setTimeout(function(){ console.log(i) });

/***
return
0
1
2
...
9
***/
```
예상대로 출력되는 모습을 볼 수 있다.

## const
상수의 선언. 따라서 자체의 값을 변경할수 없다. 하지만 내부의 값은 변경 가능하며, const 변수들이 참조하는 값이 불변일것이라 생각하면 안된다. let과 동일한 범위의 Block-scope를 가진다.

만약 내부의 값을 변경 불가능하게 만들고 싶으면 interface를 readonly로 짜주면 된다. 

```typescript
const car = {
    handle: 'daewoo',
    engine : 'samsung'
}
// 불가능
car = {
    // something
}
// 가능
car.handle = 'hyundai';
car.engine = 'toyota';
```

### let vs const

최소 권한의 법칙을 수용하려면 모든 선언은 const를 사용해야하지만, const를 사용하려면 변수에 재할당이 필요한지 등을 고려해야 한다. const를 사용하면 데이터 흐름에 대해 추론 할 때 코드를 더욱 예측가능하게 만들 수 있다.

## Destructuring

데이터의 비 구조화

### Array

배열의 비 구조화와 할당에는 두가지 방법이 존재한다. 첫째로, 변수에 배열을 대입하여 할당하는 방법이 있고,
둘째로 각각의 변수에 배열의 인덱스를 활용하여 할당하는 방법이 있다.

```typescript
// 방법 1
let input = [1,2];
let [first , second] = input;
console.log(first); // return 1
console.log(second); // return 2

// 방법 2
let input = [1,2];
let [first , second];

first = input[0];
second = input[1];

console.log(first); // return 1
console.log(second); // return 2

//함수에 적용
function f([first, second]:[number,number]){
    console.log(first);
    console.log(second);
}
f([1,2]); // return 1 \n 2

// ... 구문을 활용한 나머지 항목
let [first, ...rest] = [1,2,3,4];
console.log(first); // return 1
console.log(rest); // return [2,3,4]

//기타
let [, second, , fourth] = [1,2,3,4];
console.log(second); // return 2
console.log(fourth); // return 4
```

### Object destructuring

객체의 비 구조화 역시 가능하다

```typescript
let obj = {
    a : 'string',
    b : 1,
    c : 'string2'
};
let {a, b} = o;
// o.a, o.b 에서 새로운 변수 a, b 생성 / c skip 가능
```

### property 재명명

property에 다른 이름을 지정할 수 있다.

```typescript
let o = {
    a: "foo",
    b: 12,
    c: "bar"
}
let { a , b }: { a: string, b: number } = o;
// 위에거에 형지정
let {a : name1, b: name2}:{a:string, b:number} = o;
```

이를 javascript로 컴파일하면 다음과 같이 된다.

```JavaScript
var o = {
    a: "foo",
    b: 12,
    c: "bar"
};
var a = o.a, b = o.b;
var name1 = o.a, name2 = o.b;
```

구문이 햇갈리기 쉬운데 a: name1 을 "a as name1" 로 읽을 수 있다. 방향은 왼쪽에서 오른쪽이다.

### Default value 
기본값을 사용하여 속성이 정의되지 않은 경우 기본값을 지정 할 수 있다.

```typescript
function f(obj : {a? : string, b?: number}){
    let { a = 'example', b = 10 } = obj;
}
```

### function 선언
 
 함수에 기본값 선언

```typescript
type c = { a: string, b?: number }
function f({a,b} : c) : void {
    console.log(typeof (a));
}

// 더 일반적인 방법
function f({ a, b } = { a: '', b: 0 }): void{
    // function code
}
```

## Spread
 Destructuring과는 반대로 배열을 펼치거나 다른객체로 전이시킬 수 있다.

### 배열

```typescript
let first = [1,2];
let second = [3,4];
let result = [0, first..., second...,5];
```
결과 : [1,2,3,4,5]
first와 second는 spread에 의해 값이 변하지 않는다

### 객체

```typescript
let obj = {name : 'taeng', age : 30};
let obj2 = {...obj, job : 'coder'}; // {name : 'taeng', age : 30, job : 'coder'}
```
obj2에 obj1과 같은 이름의 개체가 있을 경우 obj2의 값으로 덮어씌워진다.

# interface

type script의 핵심 원리중 하나는 type checking이 값의 형태에 초점을 맞춘다는것.(duck-typing | structural subtyping )
인터페이스는 이러한 타입의 이름을 지정하는 역할을 하며 외부의 코드와 여러분의 코드의 약속을 정의하는 방법으로써 존재한다.

## 기본

```typescript
interface I {
    val : string;
}
function printI(obj : I){
    console.log(obj.val);
}

let obj2 = {val : 'taeng', age : 30}

printI(obj2); // return taeng
```

## 선택적 프로퍼티
 인터페이스의 모든 property가 필수일 필요는 없다
그러니 원하는거만 쓰자...

```typescript
interface Person {
    name?: string;
    age?: number;
}

function createPerson(person : Person):{name : string; age :number}{
    let result = { name: 'strong man', age: 30};
    if (person.name) result.name = person.name;
    if (person.age) result.age = person.age;
    return result;
}

let somePerson = createPerson({ name: 'taeng' });
```

## readonly

몇몇 프로퍼티는 객체를 만들때만 수정 할 수 있어야 한다. 이때를 위해 읽기전용 property가 존재한다.

```typescript
interface Point {
    readonly x: number;
    readonly y: number;
}
let p1: Point = { x: 10, y: 11};
// p1.x = value; 로 변경 불가
```

### readonly vs const

readonly 와 const중에 어떤걸 사용할지 결정해야 할 때 변수 또는 프로퍼티 중 어떤 형태를 사용하느냐에 따라 결정한다. 
변수는 const를 사용하고 프로퍼티는 readonly를 사용하면 된다.

## interface의 함수타입

인터페이스는 JS 객체가 취할수있는 다양한 형태로 존재할 수 있기에 함수 타입을 정의할 수 있다.

```typescript
interface I {
    (something:string, someNumber: number): boolean;
}

let mySearch: I;
mySearch = function(source: string, subNumber: number) {
    let result = source.search(subNumber.toString());
    return result > -1;
}

console.log(mySearch('12314',3));
```



## Indexable 타입
 
 val[10] 처럼 인덱스 할수 있는 타입을 정의 할 수 있다. 인덱싱 가능 유형에는 인덱싱할 때 대응되는 리턴 타입과 함ㄲ게 객체에 대해 인덱싱하는데 사용 가능한 타입을 설명하는 인덱스 시그니쳐가 존재한다.

```typescript
interface someArray {
    [index : number]: string;
}

let myArr: someArray;
myArr = ['taeng', 'hong', 'kangHwan'];

let str: string = myArr[0]; // str == 'taeng'

alert(str);
```

## class 타입

### interface의 구현

 interface 를 class로 구현하도록 한다

```typescript
interface SomeInterface {
    str : string;
}
class Some implements SomeInterface {
    str : string;
    print(str: string){ }
}
```

## Class의 Static과 Interface의 차이점
Construct signature를 사용하여 인터페이스를 만들고 이 인터페이스를 Implements하는 클래스를 만들려고 하면 오류가 발생 한다.
클래스가 인터페이스를 Implements할 때 클래스의 Instance 적인 면만 검사하게 된다.

```typesciprt
interface ClockConstructor {
    new (hour: number, minute: number);
}

class Clock implements ClockConstructor {
    currentTime: Date;
    constructor(hour: number, minute: number) { }
}
```
위 코드 예제를 보면 생성자는 Static 측면에 존재하므로 이 확인에 포함되지 않아 에러가난다.

```typescript
interface ClockConstructor {
    new (hour: number, minute: number): ClockInterface;
}
interface ClockInterface {
    tick();
}
function createClock(ctor: ClockConstructor, hour: number, minute: number): ClockInterface {
    return new ctor(hour, minute);
}
class DigitalClock implements ClockInterface {
    constructor(h: number, m: number) { }
    tick() {
        console.log("beep beep");
    }
}
class AnalogClock implements ClockInterface {
    constructor(h: number, m: number) { }
    tick() {
        console.log("tick tock");
    }
}
let digital = createClock(DigitalClock, 12, 17);
let analog = createClock(AnalogClock, 7, 32);
```
 createClock의 첫번째 파라미터는 ClockClonstructor 이며 createClock(AnalogClock, 7, 32)에 AnalogClock이 올바른 Construct signature를 가지고 있는지를 검사한다.

## interface 확장

클래스와 마찬가지로 확장 가능하다. 인터페이스를 재사용 가능한 구성 요소로 분리하는 방법을 보다 유연하게 사용하게 한다.

```typescript
interface Shape {
    color: string;
}
interface Square extends Shape {
    sideLength: number;
}
let square = <Square>{};
square.color = "blue";
square.sideLength = 10;
```

또한 인터페이스는 여러 인터페이스를 확장하고 모든 인터페이스를 조합하여 만들 수 있다.

```typescript
interface Shape {
    color: string;
}
interface PenStroke {
    penWidth: number;
}
interface Square extends Shape, PenStroke {
    sideLength: number;
}
let square = <Square>{};
square.color = "blue";
square.sideLength = 10;
square.penWidth = 5.0;
```

## 결합 타입
 
 인터페이스는 JS에서 제공하는 많은 타입을 나타낼 수 있다. 또한 일부 타입의 조합으로 작동하는 객체역시도 발생할 수 있다.

```typescript
interface Counter {
    (start: number): string;
    interval: number;
    reset(): void;
}

function getCounter(): Counter {
    let counter = <Counter>function (start: number) { };
    counter.interval = 123;
    counter.reset = function () { };
    return counter;
}

let c = getCounter();
c(10);
c.reset();
c.interval = 5.0;
```
추가 프로퍼티을 사용하여 함수와 객체의 역할을 모두 수행하는 객체의 예

# 클래스

 typescript는 객체 지향 클래스 기반 접근 방식을 지원한다.TypeScript 개발자는 클래스의 기능을 모든 주요 브라우저와 플랫폼에서 작동하는 JavaScript로 컴파일할 수 있다.

```typescript
class Greeter {
    /* public / private / protected */ greeting: string;
    constructor(message: string) {
        this.greeting = message;
    }
    greet() {
        return "Hello, " + this.greeting;
    }
}
console.log (new Greeter("world").greet());
```

## 상속
 - 상속을 통한 클래스 확장

```typescript
class Animal {
    name: string;
    constructor(theName: string) { this.name = theName; }
    move(distanceInMeters: number = 0) {
        console.log(`${this.name} moved ${distanceInMeters}m.`);
    }
}
class Snake extends Animal {
    constructor(name: string) { super(name); }
    move(distanceInMeters = 5) {
        console.log("Slithering...");
        super.move(distanceInMeters);
    }
}
class Horse extends Animal {
    constructor(name: string) { super(name); }
    move(distanceInMeters = 45) {
        console.log("Galloping...");
        super.move(distanceInMeters);
    }
}
let sam = new Snake("Sammy the Python");
let tom: Animal = new Horse("Tommy the Palomino");
sam.move();
tom.move(34);
```
## 캡슐화

### public
 - 기본
 - 자유롭게 접근
 - 명시적으로 표기 가능

### private
 - 외부에서 엑세스 불가
 - 두 가지 타입을 비교할 때, 그들이 어디서 왔는지에 관계없이, 모든 구성원의 타입이 호환 가능하다면 타입 자체가 호환 가능
    - private및 protected 멤버가 있는 타입을 비교할 때 이러한 타입을 다르게 처리

### protected
 -  private과 매우 유사하게 동작
 - protected로 선언 된 멤버는 파생 클래스의 인스턴스에서 액세스

### Getter/Setter(Accessor)

접근 제어

```typescript
let passcode = "secret passcode";
class Employee {
    private _fullName: string;
    get fullName(): string {
        return this._fullName;
    }
    set fullName(newName: string) {
        if (passcode && passcode == "secret passcode") {
            this._fullName = newName;
        }
        else {
            console.log("Error: Unauthorized update of employee!");
        }
    }
}
let employee = new Employee();
employee.fullName = "Bob Smith";
if (employee.fullName) {
    console.log(employee.fullName);
}
```
 - 주의 사항
    - Getter/Setter는 ECMAScript 5 이상을 사용하도록 컴파일러를 설정
    - get과 set이 없는 프로퍼티는 자동으로 읽기 전용으로 추정

## static property

인스턴스가 아닌 클래스 자체에서 볼 수 있는 클래스의 정적 멤버 생성 가능.

```typescript
class Grid {
    static origin = {x: 0, y: 0};
    calculateDistanceFromOrigin(point: {x: number; y: number;}) {
        let xDist = (point.x - Grid.origin.x);
        let yDist = (point.y - Grid.origin.y);
        return Math.sqrt(xDist * xDist + yDist * yDist) / this.scale;
    }
    constructor (public scale: number) { }
}
let grid1 = new Grid(1.0);  // 1x scale
let grid2 = new Grid(5.0);  // 5x scale
console.log(grid1.calculateDistanceFromOrigin({x: 10, y: 10}));
console.log(grid2.calculateDistanceFromOrigin({x: 10, y: 10}));
```


## 추상 클래스(Abstract Class)

다른 클래스를 파생시킬 수 있는 기본 클래스로써 인터페이스와 달리 추상 클래스는 멤버에 대한 Implementation 세부 정보를 포함 할 수 있음
 
```typescript
abstract class Animal {
    abstract makeSound(): void;
    move(): void {
        console.log("roaming the earth...");
    }
}
```

## 고급 기술

### 생성자 함수

생성자 함수를 사용하여 class의 static property 변경

```typescript
class Greeter {
    static standardGreeting = "Hello, there";
    greeting: string;
    greet() {
        if (this.greeting) {
            return "Hello, " + this.greeting;
        }
        else {
            return Greeter.standardGreeting;
        }
    }
}
let greeter1: Greeter = new Greeter();
console.log(greeter1.greet());

let greeterMaker: typeof Greeter = Greeter;
greeterMaker.standardGreeting = "Hey there!";

let greeter2: Greeter = new greeterMaker();
console.log(greeter2.greet());
```

### 클래스를 인터페이스로 활용

클래스 선언은 클래스의 인스턴스를 나타내는 타입과 생성자 함수 두 가지를 작성한다. 또한 클래스는 타입을 생성하기 때문에 인터페이스를 사용할 수있는 동일한 장소에서 이 타입을 사용한다.

```typescript
class Point {
    x: number;
    y: number;
}
interface Point3d extends Point {
    z: number;
}
let point3d: Point3d = {x: 1, y: 2, z: 3};
```

# 함수

JS와 마찬가지로 두가지 분류가 존재.
 - 명명 함수
 - 익명 함수

```typescript
// 명명 함수
function add(x, y) {
    return x + y;
}
// 익명 함수
let myAdd = function(x, y) { return x+y; };
```

또한 함수 본문 외부의 변수를 참조 가능하다.

```typescript
let z = 100;
function addToZ(x, y) {
    return x + y + z;
}
```

## 함수의 타입

각 파라미터에 타입을 추가하고, 리턴 타입을 추가하여 함수에 타입을 추가할 수 있다.

```typescript
let myAdd: (baseValue:number, increment:number) => number =
    function(x: number, y: number): number { return x + y; };
```
파라미터 타입이 있으면 함수 타입에 파라미터를 지정하는 이름에 상관 없이 함수의 유효한 타입으로 간주된다. 파라미터와 리턴 타입 사이의 굵은 화살표 (=>) 를 사용하여 리턴 타입을 명확하게 한다.함수가 값을 반환하지 않는다면 void를 사용한다.

## 타입 추정
 한쪽에 타입이 있고 다른 쪽에 타입이 없는 경우 있는쪽의 탑으로 추론한다. 이를 컨텍스트 타입 지정 이라 한다.

```typescript
// myAdd has the full function type
let myAdd = function(x: number, y: number): number { return  x + y; };

// The parameters 'x' and 'y' have the type number
let myAdd: (baseValue:number, increment:number) => number =
    function(x, y) { return x + y; };
```

## Optional 과 Default 파라미터

TypeScript에서는 모든 파라미터가 함수에 필요하다고 가정한다. 따라서 컴파일러는 함수가 호출 될 때 사용자가 각 파라미터에 값을 입력했는지 확인한다. 

```typescript
function buildName(firstName: string, lastName: string) {
    return firstName + " " + lastName;
}
let result1 = buildName("Bob");                  // error, 파라미터 수가 너무 적습니다.
let result2 = buildName("Bob", "Adams", "Sr.");  // error, 파라미터 수가 너무 많습니다.
let result3 = buildName("Bob", "Adams");         // 맞습니다.
```

### optional

'?'를 붙임으로 지정하는데 모든 파라메터가 꼭 사용될 필욘 사실 없으니까 사용한다

```typescript
function buildName(firstName: string, lastName?: string) {
    if (lastName)
        return firstName + " " + lastName;
    else
        return firstName;
}
let result1 = buildName("Bob");                  // 올바르게 실행 됩니다.
let result2 = buildName("Bob", "Adams", "Sr.");  // error, 파라미터 수가 너무 많습니다.
let result3 = buildName("Bob", "Adams");         // 맞습니다.
```


### default

변수 받는곳에서 변수의 기본값을 지정 할 수 있다.

```typescript
function buildName(firstName: string, lastName = "Smith") {
    return firstName + " " + lastName;
}
let result1 = buildName("Bob");                  // works correctly now, returns "Bob Smith"
let result2 = buildName("Bob", undefined);       // still works, also returns "Bob Smith"
let result3 = buildName("Bob", "Adams", "Sr.");  // error, too many parameters
let result4 = buildName("Bob", "Adams");         // ah, just right
```

## Rest 파라미터

한번에 여러개 파라미터를 받을때 사용한다.

```typescript
function buildName(firstName: string, ...restOfName: string[]) {
    return firstName + " " + restOfName.join(" ");
}
let employeeName = buildName("Joseph", "Samuel", "Lucas", "MacKinzie");
```

## this
 - 함수가 호출 될 때 설정된(캡쳐된) 변수

### this와 화살표 함수(Arrow function)

this 변수는 함수를 반환하거나 함수를 인수로 전달할 때 혼란을 일으킬 수 있다.

```typescript
let deck = {
    suits: ["hearts", "spades", "clubs", "diamonds"],
    cards: Array(52),
    createCardPicker: function() {
        return function() {
            let pickedCard = Math.floor(Math.random() * 52);
            let pickedSuit = Math.floor(pickedCard / 13);
            return {suit: this.suits[pickedSuit], card: pickedCard % 13};
        }
    }
}
let cardPicker = deck.createCardPicker();
let pickedCard = cardPicker();
alert("card: " + pickedCard.card + " of " + pickedCard.suit);
```
 - createCardPicker에서 this의 가르치는 부분이 명확하지 않아서 문제가 생긴다. Arrow 함수를 쓰면 해결이 가능하다
    - Arrow 함수는 this를 제공하지 않음
    - Arrow 함수 외부의 this를 의미

```typescript
let deck = {
    suits: ["hearts", "spades", "clubs", "diamonds"],
    cards: Array(52),
    createCardPicker: function() {
        // NOTE: the line below is now an arrow function, allowing us to capture 'this' right here
        return () => {
            let pickedCard = Math.floor(Math.random() * 52);
            let pickedSuit = Math.floor(pickedCard / 13);
            return {suit: this.suits[pickedSuit], card: pickedCard % 13};
        }
    }
}
let cardPicker = deck.createCardPicker();
let pickedCard = cardPicker();
alert("card: " + pickedCard.card + " of " + pickedCard.suit);
```

### this 파라미터

this에 파라미터를 붙이는 방법

```typescript
interface Card {
    suit: string;
    card: number;
}
interface Deck {
    suits: string[];
    cards: number[];
    createCardPicker(this: Deck): () => Card;
}
let deck: Deck = {
    suits: ["hearts", "spades", "clubs", "diamonds"],
    cards: Array(52),
    // NOTE: The function now explicitly specifies that its callee must be of type Deck
    createCardPicker: function(this: Deck) {
        return () => {
            let pickedCard = Math.floor(Math.random() * 52);
            let pickedSuit = Math.floor(pickedCard / 13);
            return {suit: this.suits[pickedSuit], card: pickedCard % 13};
        }
    }
}
let cardPicker = deck.createCardPicker();
let pickedCard = cardPicker();
alert("card: " + pickedCard.card + " of " + pickedCard.suit);
```

### 콜백에서의 this 파라미터

callback 내부에서의 this 지시자는 어디를 가르치는지 명확하지 않다. 이것도 arrow 함수로 해결하자

### Overloads
 
단일 JavaScript 함수가 전달 된 파라미터의 모양을 기반으로 여러 타입의 객체를 반환한다.

```typescript
let suits = ["hearts", "spades", "clubs", "diamonds"];
function pickCard(x: {suit: string; card: number; }[]): number;
function pickCard(x: number): {suit: string; card: number; };
function pickCard(x): any {
    // Check to see if we're working with an object/array
    // if so, they gave us the deck and we'll pick the card
    if (typeof x == "object") {
        let pickedCard = Math.floor(Math.random() * x.length);
        return pickedCard;
    }
    // Otherwise just let them pick the card
    else if (typeof x == "number") {
        let pickedSuit = Math.floor(x / 13);
        return { suit: suits[pickedSuit], card: x % 13 };
    }
}
let myDeck = [{ suit: "diamonds", card: 2 }, { suit: "spades", card: 10 }, { suit: "hearts", card: 4 }];
let pickedCard1 = myDeck[pickCard(myDeck)];
alert("card: " + pickedCard1.card + " of " + pickedCard1.suit);
let pickedCard2 = pickCard(15);
alert("card: " + pickedCard2.card + " of " + pickedCard2.suit);
```

# Generics

하나가 아닌 다양한 타입에서 작동 할 수있는 구성 요소로써 대형 소프트웨어 시스템 구축에 높은 유연성을 부여

## Generic interface

1. 기본형

```typescript
function identity(arg: number): number {
    return arg;
}
```

2. any를 사용하여 모든 타입을 수용하게 한다.

```typescript
function identity(arg: any): any {
    return arg;
}
```
-> 파라미터 캡쳐가 불가능

3. 타입 변수를 사용하여 표기

```typescript
function identity<T>(arg: T): T {
    return arg;
}
```

4. 타입 변수는 사용자가 제공한 타입을 캡쳐하여 나중에 해당 정보를 사용하게 해준다. 또한 리턴 타입으로 T를 사용한다.

```typescript
function identity<T>(arg: T): T {
    return arg;
}
let myIdentity: <T>(arg: T) => T = identity;

let output1 = identity<string>("myString1");  // 리턴 타입은 'string'입니다.
let output2 = identity(10);  // 리턴 타입은 'string'입니다.
console.log(output1);
console.log(output2);
```


### generic type

1. generic 파라미터에 이름붙이기

```typescript
function identity<T>(arg: T): T {
    return arg;
}
let myIdentity: <U>(arg: U) => U = identity;
```

2. Generic 타입을 객체 리터럴 형식의 Call signature로 사용하기

```typescript
function identity<T>(arg: T): T {
    return arg;
}
let myIdentity: {<T>(arg: T): T} = identity;
```

4. 인터페이스 생성 (앞의 예제에서 객체 리터럴을 가져 와서 인터페이스로 옮김)

```typescript
interface GenericIdentityFn {
    <T>(arg: T): T;
}
function identity<T>(arg: T): T {
    return arg;
}
let myIdentity: GenericIdentityFn = identity;
```

### generic class

generic interface와 모양이 비슷하게 생겼다. 이름 다음 <>로 묶인 generic 파라미터 목록을 갖는다.

```typescript
class GenericNumber<T> {
    zeroValue: T;
    add: (x: T, y: T) => T;
}
let myGenericNumber = new GenericNumber<number>();
myGenericNumber.zeroValue = 0;
myGenericNumber.add = function(x, y) { return x + y; };
```
GenericNumber 클래스를 그대로 사용 하지만, number 타입만 사용하도록 하는 제한이 없다. string 또는 더 복잡한 객체를 사용 가능하다.

```typescript
let stringNumeric = new GenericNumber<string>();
stringNumeric.zeroValue = "";
stringNumeric.add = function(x, y) { return x + y; };
alert(stringNumeric.add(stringNumeric.zeroValue, "test"));
```
인터페이스와 마찬가지로 type 파라미터를 클래스 자체에 두면 모든 프로퍼티가 동일한 타입으로 작동하는지 확인 할 수 있다.

# enum

이름이 부여된 상수 집합 정의

```typescript
enum Direction {
    Up = 1,
    Down,
    Left,
    Right
}
```
초기화 값이 없으면 0부터 시작

## Ambient enums

이미 존재하는 enum 타입의 형태를 기술한다.

```typescript
declare enum Enum {
    A = 1,
    B,
    C = 2
}
```
일반적인 enum에서 초기화 코드가 없는 멤버는 상수 멤버로 간주된다. 상수 Ambient enum이 아닌경우, 초기화 코드를 가지지 않은 멤버는 계산 된 것으로 간주된다.

# 타입 유추

타입을 컴파일러가 예상하는 일련의 행동

## 일반적인 타입

대입값을 통하여 추측한다.

## 컨텍스트 타입

위치에 의해 추측한다.

```typescript
window.onmousedown = function(mouseEvent) {
    console.log(mouseEvent.buton);  //<- Error
};

window.onmousedown = function(mouseEvent: any) {
    console.log(mouseEvent.buton);  //<- 이제 에러가 발생하지 않습니다.
};
```

# Type Compatibility

```typescript
interface Named {
    name: string;
}
class Person {
    name: string;
}
let p: Named;
// OK, because of structural typing
p = new Person();
```

y가 적어도 x와 같은 멤버를 가지고 있다면 x는 y와 호환

```typescript
let x = (a: number) => 0;
let y = (b: number, s: string) => 0;
y = x; // OK
x = y; // Error
```
 - y는 x를 포함

# 고급 타입

## Intersection Types

여러 타입을 하나로 결합하여 필요한 기능을 갖춘 단일 타입을 생성한다.
예를들어  Person & Serializable & Loggable은 Person과 Serializable이며 Loggable이다. 즉, 이 타입의 객체는 세 가지 타입의 모든 멤버를 갖게된다.

```typescript
function extend<T, U>(first: T, second: U): T & U {
    let result = <T & U>{};
    for (let id in first) {
        (<any>result)[id] = (<any>first)[id];
    }
    for (let id in second) {
        if (!result.hasOwnProperty(id)) {
            (<any>result)[id] = (<any>second)[id];
        }
    }
    return result;
}
class Person {
    constructor(public name: string) { }
}
interface Loggable {
    log(): void;
}
class ConsoleLogger implements Loggable {
    log() {
        // ...
    }
}
var jim = extend(new Person("Jim"), new ConsoleLogger());
var n = jim.name;
jim.log();
```

## Union Types

여러 타입중에 하나일 수 있는 값을 나타낸다.

```typescript
interface Bird {
    fly();
    layEggs();
}
interface Fish {
    swim();
    layEggs();
}
function getSmallPet(): Fish | Bird {
    // ...
}
let pet = getSmallPet();
pet.layEggs(); // okay
pet.swim();    // errors
```
공통으로 접근 가능한 부분만 접근 가능함을 볼 수 있다.

### 타입 가드와 차별 타입 (Type Guards and Differentiating Types)

```typescript
let pet = getSmallPet();
// 이러한 각 프로퍼티의 액세스는 오류를 발생시킵니다.
if (pet.swim) {
    pet.swim();
}
else if (pet.fly) {
    pet.fly();
}
```
모든구성요소에 포함된 멤버만 엑세스 할 수 있으므로 에러난다.
이때, 타입 어선셜을 사용한다

```typescript
let pet = getSmallPet();
if ((<Fish>pet).swim) {
    (<Fish>pet).swim();
}
else {
    (<Bird>pet).fly();
}
```

#### 사용자 정의 타입 가드(User-Defined Type Guard)

```typescript
function isFish(pet: Fish | Bird): pet is Fish {
    return (<Fish>pet).swim !== undefined;
}

// 'swim'과 'fly'에 대한 호출은 이제 모두 괜찮습니다.
if (isFish(pet)) {
    pet.swim();
}
else {
    pet.fly();
}
```

#### typeof를 사용한 타입 가드

```typescript
function padLeft(value: string, padding: string | number) {
    if (typeof padding === "number") {
        return Array(padding + 1).join(" ") + value;
    }
    if (typeof padding === "string") {
        return padding + value;
    }
    throw new Error(`Expected string or number, got '${padding}'.`);
}
```

#### 타입 가드의 instanceof

```typescript
interface Padder {
    getPaddingString(): string
}
class SpaceRepeatingPadder implements Padder {
    constructor(private numSpaces: number) { }
    getPaddingString() {
        return Array(this.numSpaces + 1).join(" ");
    }
}
class StringPadder implements Padder {
    constructor(private value: string) { }
    getPaddingString() {
        return this.value;
    }
}
function getRandomPadder() {
    return Math.random() < 0.5 ?
        new SpaceRepeatingPadder(4) :
        new StringPadder("  ");
}
// 'SpaceRepeatingPadder | StringPadder' 타입입니다.
let padder: Padder = getRandomPadder();
if (padder instanceof SpaceRepeatingPadder) {
    padder; // 타입이 'SpaceRepeatingPadder'로 좁혀졌습니다.
}
if (padder instanceof StringPadder) {
    padder; // 타입이 'StringPadder'로 좁혀졌습니다.
}
```
instanceof의 오른쪽은 생성자 함수여야하며, TypeScript는 다음으로 순서로 범위를 좁힌다.
1. 타입이 any가 아닌 경우 함수의 prototype 프로퍼티 타입
2. 그 타입의 생성자 Signatures 의해 리턴되는 타입의 Union 타입

### union을 이용한 Nullable 변수 만들기

```typescript
let sn: string | null = "bar";
```

## Type Aliases

 타입의 새이름을 작성한다. 타입 Alias는 때때로 인터페이스와 비슷하지만, Primitive, Union, Tuple, 그리고 여러분이 직접 작성한 타입에 이름을 붙일 수 있다.

```typescript
type Name = string;
type NameResolver = () => string;
type NameOrResolver = Name | NameResolver;
function getName(n: NameOrResolver): Name {
    if (typeof n === "string") {
        return n;
    }
    else {
        return n();
    }
}
```

## 문자열 리터럴 타입

문자열에 있어야하는 정확한 값을 지정하는데 사용한다.

```typescript
type Easing = "ease-in" | "ease-out" | "ease-in-out";
class UIElement {
    animate(dx: number, dy: number, easing: Easing) {
        if (easing === "ease-in") {
            // ...
        }
        else if (easing === "ease-out") {
        }
        else if (easing === "ease-in-out") {
        }
        else {
            // error! null 또는 undefined를 넘겨서는 안됩니다.
        }
    }
}
let button = new UIElement();
button.animate(0, 0, "ease-in");
button.animate(0, 0, "uneasy"); // error: "uneasy"는 여기에 사용할 수 없습니다.
```

## index 타입

컴파일러에서 동적 프로퍼티 이름을 사용하는 코드를 확인하도록 한다.

```typescript
function pluck(o, names) {
    return names.map(n => o[n]);
}


function pluck<T, K extends keyof T>(o: T, names: K[]): T[K][] {
  return names.map(n => o[n]);
}
interface Person {
    name: string;
    age: number;
}
let person: Person = {
    name: 'Jarid',
    age: 35
};
let strings: string[] = pluck(person, ['name']); // ok, string[]
```

# Symbol
 
 - 고유함
 - 변경 불가
 - 객체 프로퍼티의 키로 사용가능


```typescript
// 생성
let sym1 = Symbol();
let sym2 = Symbol("key"); // string "key"는 optional입니다.

// 고유함
let sym2 = Symbol("key");
let sym3 = Symbol("key");
sym2 === sym3; // false, symbols are unique

// 객체의 키로 사용
let sym = Symbol();
let obj = {
    [sym]: "value"
};
 
console.log(obj[sym]); // "value"

```
# for..in과 for..of

```typescript
let list = [4, 5, 6];
for (let i in list) {
   console.log(i); // "0", "1", "2",
}
for (let i of list) {
   console.log(i); // "4", "5", "6"
}
```

```typescript
et pets = new Set(["Cat", "Dog", "Hamster"]);
pets["species"] = "mammals";
for (let pet in pets) {
   console.log(pet); // "species"
}
for (let pet of pets) {
    console.log(pet); // "Cat", "Dog", "Hamster"
}
```
