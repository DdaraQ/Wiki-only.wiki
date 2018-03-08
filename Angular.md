![](https://angular.io/generated/images/guide/architecture/overview2.png)

# Modules

### Module식 구조

Angular app은 모듈식이며 angular는 NgModules라는 자체 모듈 시스템을 사용

 - 모든 Angular 어플리케이션은 AppModule이라고 이름 붙여진 root인 모듈이 한개 이상 존재
 - 작은 application의 경우 root module이 유일한 module 일 수 있음
 - 대부분의 application
    - fearure module 존재
    - app domain과 관련된 workflow 집합
 - 하나의 angular 모듈은 Root / Functional에구분 없이 @NgModule decorator를 사용
 - 데코레이터는 Javascript 클래스를 수정하는 함수
 - angular는 메타데이터를 붙이는 많은 decorator가 존재

NgModule은 모듈을 기술하는 속성을 갖는 단일 메타 데이터 객체 decorator 함수

중요 속성 
 - declarations
    - 모듈중 뷰 클래스가 속한곳 
    - Angular는 세개의 view class를 가지고 있다 ( components, directives, pipes )

 - exports
    - 다른 모듈의 component 템플릿에서 보여지고 사용된다.

 - imports
    - export된 클래스가 필요할때 imports에서 선언되어야 사용 가능 

 - providers
    - 모듈을 전역이며 application의 모든 부분에서 엑세스 가능하게 한다.

 - bootstrap
    - root 컴포넌트라고 불리는 메인 어플리케이션 view
    - 다른 모든 application view를 주관
    - 오직 root 모듈만 이 bootstrap 속성을 셋팅가능

### root module 예제

app/app.module.ts

```typescript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';

@NgModule({
  imports :      [ BrowserModule ],
  providers :    [ Logger ],
  declarations : [ AppComponent ],
  exports :      [ AppComponent ],
  bootstrap :    [AppComponent ]
})
export class AppModule()
```

AppComponent의 export는 단지 export를 어떻게 하는지 보여준다.
 - 사실 필요없다 왜냐하면 root 모듈은 다른 컴포넌트에 export 될 필요가 없기 때문

자동화된 root 모듈로 application이 구동되는데 개발하는 동안에는 구동하기쉽게 main.ts 파일이 다음과 같이 처리됨

```typescript
import { enableProdMode } from '@angular/core';
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';

import { AppModule } from './app/app.module';
import { environment } from './environments/environment';

if (environment.production) {
  enableProdMode();
}

platformBrowserDynamic().bootstrapModule(AppModule);
```

### Angular Module vs JS Module

 - @NgModule로 decoration 되어 있다는게 angular 모듈의 기본 특징
 - Javascript의 자체적인 모듈 시스템과 NgModule은 관련 없음
 - 모든 파일에 있는 자바스크립트는 하나의 module과 그 모듈에 속한 파일에 정의된 객체
 - JS module은 다른 모듈의 public 객체에 접근하기 위해 import 사용

```typescript
import { NgModule }     from '@angular/core';
import { AppComponent } from './app.component';
```

```typescript
export class AppModule { }
```

# Angular Library

 - angular 는 자바 스크립트 모듈 모음으로 제공
 - Library module로 생각 가능
 - 각 library 이름은 @angular 접두사로 시작
 - npm 패키지 관리자를 사용하여 이들을 설치하고, import문으로 가져옴

### import 예제

#### Angular의 component 데코레이터를 @angular/core 라이브러리에서 가져옴

```typescript
import { Component } from '@angular/core';
```

#### JavaScript import 문을 사용하여 Angular 라이브러리에서 NgModule을 가져옴


```typescript
import { BrowserModule } from '@angular/platform-browser';
```

위의 간단한 root 모듈 예제에서, application 모듈은 그안에 있는 자료( BrowserModule )가 필요
따라서 @NgModule metadata 에 다음과 같이 imports 해야함

```typescript
imports:      [ BrowserModule ],
```

이러한 방법으로 angular와 Javascript 모듈 시스템을 함께 사용
두 시스템이 "import"과 "export"라는 공통된 어휘를 공유하기 때문에 두 시스템을 혼동하기 쉽다. 

# Components

다음의 보기는 다음과 같은 구성 요소에 의해 제어된다
 
- 네비게이션 링크와 함께 있는 app root
 - hero 목록
 - hero 에디터

### src / app / hero-list.component.ts 예제

이 HeroListComponent는 heros 프로퍼티를 가지고 hero array를 리턴
또한 HeroListComponent는 사용자가 리스트에서 뭔가 골랐을때 selectHero() 메소드를 통해 selectedHero property를 셋팅

```typescript
export class HeroListComponent implements OnInit {
  heroes: Hero[];
  selectedHero: Hero;

  constructor(private service: HeroService) { }

  ngOnInit() {
    this.heroes = this.service.getHeroes();
  }

  selectHero(hero: Hero) { this.selectedHero = hero; }
}
```
 - angular는 컴포넌트의 생성, 갱신, 파괴를 사용자의 이동에 따라 진행
 - ngOnInit() : 앱은 선택적으로 라이프사이클의 각 순간에 관여 가능 (life cycle hook)


# Templates

 - companian template으로 구성 요소 뷰를 정의
 - angular에서 구성 요소를 알려주는 HTML 양식
 - 템플릿은 몇가지 차이점을 제외하고 일반 HTML과 동일

### Hero list component

```HTML
<h2>Hero List</h2>

<p><i>Pick a hero from the list</i></p>
<ul>
  <li *ngFor="let hero of heroes" (click)="selectHero(hero)">
    {{hero.name}}
  </li>
</ul>

<app-hero-detail *ngIf="selectedHero" [hero]="selectedHero"></app-hero-detail>
```
 - <h2> and와 같은 일반적인 HTML 요소를 사용
 - angular에서의 템플릿 문법 : .*ngFor {{hero.name}} (click) [hero] <app-hero-detail>

 - 마지막 줄에서 <app-hero-detail> 태그는 새 구성 요소를 나타내는 사용자 정의 요소 (heroDetailComponent)
 
HeroDetailComponent 는 HeroListComponent와는 다르다. HeroDetailComponent는 특정 영웅에 대한 사실, 사용자가 목록에서 선택한 영웅을 제공. HeroDetailComponent 는 HeroListComponent의 Child

# MetaData

 - angular에서 클래스를 처리하는 방법
 - HeroComponent는 단지 클래스일뿐 angular와의 접점이 없다. 따라서 메타 데이터 첨부 필요

```typescript
@Component({
  selector:    'app-hero-list',
  templateUrl: './hero-list.component.html',
  providers:  [ HeroService ]
})
export class HeroListComponent implements OnInit {
/* . . . */
}
```

 - @Component : 클래스를 컴포넌트 클래스로 식별
 - decorator는 angular로 만들고, property 및 view를 제공하는데 필요 정보 제공

### @component의 유용한 구성 옵션

 - selector 
    - 부모 HTML에 이 구성요소의 인스턴스를 만들고 삽입 
    - ex) CSS
 - templateUrl
    - 이구성 요소의 HTML 템플릿 모듈 기준 주소
 - Providers
    - 구성 요소에 필요한 서비스 Injection 배열
    - angular 생성자에 a가 필요하다는 방법

# DataBinding

Framework가 없으면 데이터의 각 값을 HTML컨트롤로 푸쉬하고 사용자 활동을 update로 변환할 책임이 존재.
 
 - angular는 DataBinding 제공
 - template html에 마크업을 추가하여 angular에서 양방향 바인딩 하는 방법


### src / app / hero-list.component.html (바인딩)

```html
<li>{{hero.name}}</li>
<app-hero-detail [hero]="selectedHero"></app-hero-detail>
<li (click)="selectHero(hero)"></li>
```

 - {{hero.name}} : 구성 요소의 표시, hero.name 내의 속성값, <li>의 소자
 - [hero] : 바인딩 속성 값 ( selectedHero )
 - (click) : 바인딩 이벤트 호출 구성 요소의 selectHero (사용자가 영웅의 이름 클릭)

### NgModel 지시문을 사용하여 단일 표기법으로 특성 및 이벤트 바인딩을 표기하는 방법

```html
<input [(ngModel)]="hero.name">
```
 - 양방향 바인딩에서는 속성 바인딩과 마찬가지로 데이터 속성 값이 구성요소의 입력 상자로 이동
 - 사용자의 변경 사항은 등록 정보를 최신 값으로 재설정
![](https://angular.io/generated/images/guide/architecture/component-databinding.png)

# Directive

 - 앵귤러의 템플릿은 동적.
 - angular 가 렌더링할때 Directive가 주는 지시에 따라 DOM을 변경

```typescript
<li *ngFor="let hero of heroes"></li>
<app-hero-detail *ngIf="selectedHero"></app-hero-detail>
```

 - *ngFor : Angular가 목록 <li>에 heros에 대하여 hero 반복
 - *ngIf : Hero Detail 을 선택한 경우에만 보여줌

 - Attribute directive는 기존 요소의 모양과 동작을 변경시켜줌
 - 템플릿에서 HTML attribute 처럼 보이게 됨
 - 사용자 정의 지시문을 작성 가능

# Services

 - 서비스는 시스템의 function, feature, value 를 포괄하는 광범위한 범주
 - 모든것은 서비스가 될 수 있으며, 좁고 잘 정의되어야함
 - 앵귤러는 서비스에 대한 특별한 정의가 없음
 - 서비스 기반 클래스도 없고 서비스를 등록할 곳 도 없음
 - 그러나 서비스는 앵귤러의 기반임
    - components에서 가장 많이 끌어다 사용

서비스의 예
 - 로깅 서비스
 - 데이터 서비스
 - 메시지 버스
 - 세금 계산기

### 로깅 서비스 예제

src/app/logger.service.ts (class)

```typescript
export class Logger {
  log(msg: any)   { console.log(msg); }
  error(msg: any) { console.error(msg); }
  warn(msg: any)  { console.warn(msg); }
}
```

### Hero 서비스 예제

```typescript
export class HeroService {
  private heroes: Hero[] = [];

  constructor(
    private backend: BackendService,
    private logger: Logger) { }

  getHeroes() {
    this.backend.getAll(Hero).then( (heroes: Hero[]) => {
      this.logger.log(`Fetched ${heroes.length} heroes.`);
      this.heroes.push(...heroes); // fill cache
    });
    return this.heroes;
  }
}
```

component 는 서버에서 데이터를 가져오거나, 사용자 입력을 가져오거나 서버 데이터를 받지 않음. 이러한 작업들은 서비스에 일임함

component의 역할은 view와 app logic의 연결일뿐이다. 따라서 좋은 component는 데이터 바인딩을 위한 속성과 메서드만 제공하고 전부 서비스에 위임한다. 

물론 Angular가 이러한 작업을 강제하진 않는다. 하지만 app logic을 service로 요소화하고 DI를 통해 해당 서비스를 구성 요소에서 쉽게 사용할 수 있도록함으로써 이러한 원칙을 따르도록 도와준다.

# Dependency injection

 - 의존성 주입 은 클래스의 새로운 인스턴스에 필요한 완전한 종속성을 제공하는 방법
 - 종속성은 서비스
 - Angular는 새로운 구성 요소에 필요한 서비스를 제공하기 위해 종속성 주입을 사용

Angular는 생성자 매개 변수의 유형을 살펴봄으로써 구성 요소에 필요한 서비스를 알 수 있음
예를 들어, HeroListComponent요구 사항 의 생성자에 HeroService가 있다면

```typescript
constructor(private service: HeroService) { }
```

1. Angular가 component를 만들면 먼저 component에 필요한 service를 injector에 요청
2. injector는 이전에 생성 한 service instance의 컨테이너를 유지 관리
3. injector는 service를 앵귤러로 반환하기 전에 컨테이너에 추가
4. 요청 된 모든 service가 확인되고 반환되면 Angular는 이러한 service를 사용하여 component의 생성자를 인수로 호출

### HeroService 주입 과정
![](https://angular.io/generated/images/guide/architecture/injector-injects.png)

인젝터에 HeroService가 없을 경우 만드는 방법

방법 1. root 모듈에 등록

src/app/app.module.ts (module providers)

```typesciprt
providers: [
  BackendService,
  HeroService,
  Logger
],
```

방법 2. @Component metadata의 provider property에 등록 (component level)

```typescript
@Component({
  selector:    'app-hero-list',
  templateUrl: './hero-list.component.html',
  providers:  [ HeroService ]
})
```

 - component수준에 등록한다는 것은 해당 component의 새로운 인스턴스가 나올 때마다 새로운 service 인스턴스를 얻음을 의미


### Angular의 DI 에서 잊으면 안될것

 - Dependency Injection은 Angular 프레임 워크에 연결되어 어디서나 사용됨
 - 인젝터는 주요 메커니즘
    - 인젝터는 생성 한 서비스 인스턴스 의 컨테이너 를 유지 관리
    - 인젝터는 공급자 로부터 새로운 서비스 인스턴스를 생성 가능
 - provider는 service를 만들기위한 레시피
