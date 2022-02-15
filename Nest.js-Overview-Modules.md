# Modules

모듈은 `@Module` 데코레이터가 달린 클래스입니다. 모듈 데코레이터는 모듈의 메타데이터를 nest에 제공하여 nest가 앱 스트럭처를 관리할 수 있게 합니다.
![모듈](https://docs.nestjs.com/assets/Modules_1.png)

하나의 앱은 최소 1개의 모듈이 필요하고 이것을 root module이라 합니다. 루트 모듈은 nest드가 애플리케이션 그래프-프로바이더와 모듈의 관계와 의존성을 처리하는 nest의 내부 데이터 스트럭처-를 빌드하는데 필요한 starting point(entry point)입니다. 아주 작은 앱은 이론적으로 루트 모듈만 가질 수도 있습니다만 일반적인 경우는 아닙니다. 개발시 컴포넌트의 관리를 효과적으로 하려면 이 모듈로서 관리하는 것을 강력히 권장합니다. 따라서 대부분의 애플리케이션에서 최종 아키텍처는 여러개의 모듈을 사용하게 되며 각 모듈은 밀접하게 관련된 기능의 집합을 캡슐화하고 있습니다.

`@Mdoule` 데코레이터는 모듈을 설명하는 프로퍼티를 가진 단일 객체를 받습니다.

- `providers` : 모듈 내에서 사용되거나 공유될 인스턴스화 될 프로바이더들
- `controllers` : 인스턴스화될 컨트롤러들
- `imports` : 이 모듈 내에서 쓰일 프로바이더를 export하고 있는 모듈.(A모듈에서 즉 B모듈의 C 프로바이더를 가져다 쓰려면 B모듈에서 export안에 프로바이더를 명시하고, A모듈에선 imports로 B모듈을 가져오면됩니다)
- `exports` : 프로바이더의 subset(부분집합)입니다. 이 모듈이 다른 모듈에서 임포트 될 때 다른 모듈에서 접근하고자 하는 이 모듈 안의 프로바이들을 여기에도 명시하면 됩니다.

모듈은 default로 프로바이더를 캡슐화합니다. 그래서 해당 모듈이나 다른 모듈로부터 프로바이더를 다이렉트로 임포트해서 쓸 수가 없습니다.
때문에 module을 제공할 때 public으로 제공하고 싶은 프로바이더는 exports에 명시해야합니다.

## Feature modules

docs 예제의 CatsController CatsService는 같은 애플리케이션 도메인에 속합니다. 관련도가 높기 때문에 하나의 feature 모듈로 옮기는 것이 타당합니다. 하나의 feature 모듈은 특정 피쳐에 관련있는 코드를 관리하고 명확한 경계를 설정합니다. (그러니까 앱 모듈에 속하기보다 sub module에 속하게 하는 방법의 차이입니다)

이것은 우리로 하여금 SOLID 원칙을 따라 앱의 복잡도를 관리하기 편하게 해줍니다. 앱과 팀의 사이즈가 커질수록 더 관리하기 용이합니다.

예시

```ts
import { Module } from '@nestjs/common'
import { CatsController } from './cats.controller'
import { CatsService } from './cats.service'

@Module({
  controllers: [CatsController],
  providers: [CatsService],
})
export class CatsModule {}
```

Cats의 컨트롤러와 서비스를 Cats feature module로 관리합니다.

이제 cats와 관련된것은 모두 CatsModule에 속합니다. 이것을 root레벨인 AppModule에 가져옵니다.

```ts
import { Module } from '@nestjs/common'
import { CatsModule } from './cats/cats.module'

@Module({
  imports: [CatsModule],
})
export class AppModule {}
```

## Shared modules

nest에서는 모듈은 singleton 이 기본이기 때문에 어떤 프로바이더든 정확히 딱 하나의 인스턴스를 모듈간 공유할 수 있습니다.

![images](https://docs.nestjs.com/assets/Shared_Module_1.png)

모든 모듈은 자동적으로 공유 모듈이됩니다. 한번 생성하면 어느 모듈에서나 쓸 수 있습니다. 이렇게 하기 위해선 해당 모듈의 exports에 공유하고 싶은 프로바이더를 공유해야합니다.

```ts
import { Module } from '@nestjs/common'
import { CatsController } from './cats.controller'
import { CatsService } from './cats.service'

@Module({
  controllers: [CatsController],
  providers: [CatsService],
  exports: [CatsService],
})
export class CatsModule {}
```

이제 CatsModule을 임포트하는 어느 모듈에서나 CatsService를 쓸 수 있습니다.
그리고 CatsService를 쓰는 모든 모듈들은 정확히 같은 instance를 공유하게됩니다.

## Module re-exporting

모듈을 다른 모듈로 감싸 다시 내보낼 수도 있습니다.
아래와 같이하면 CoreModule을 가져다 쓰는 모든 모듈은 CommonModule도 쓸 수 있게 됩니다.

```ts
@Module({
  imports: [CommonModule],
  exports: [CommonModule],
})
export class CoreModule {}
```

## Dependency injection

하나의 모듈 클래스는 프로바이더들을 바로 주입해서 사용할 수 있습니다.(without `@Inject`)

```ts
import { Module } from '@nestjs/common'
import { CatsController } from './cats.controller'
import { CatsService } from './cats.service'

@Module({
  controllers: [CatsController],
  providers: [CatsService],
})
export class CatsModule {
  constructor(private catsService: CatsService) {}
}
```

하지만 모듈 클래스가 서로 inject 할수는 없습니다. [순한 의존성](https://docs.nestjs.com/fundamentals/circular-dependency) 문제 때문에요.

## Global modules

만약에 같은 모듈 세트들을 어디서나 불러다 쓰고 있다면 좀 귀찮을 거에요. Nest와 달리 Angular의 프로바이더는 글로벌 scope에 등록됩니다. 한번 정의되면 어디서나 쓸 수 있게되죠. 하지만 Nest에서는 프로바이더들을 모듈 내 스콮으로 캡슐화 합니다. 우리는 캡슐화된 모듈을 임포트하지 않고서는 모듈의 프로바이더들을 쓸 수 없습니다.

만약 프로바이더 세트를 모든 곳에서 지원하고 싶다면, 모듈에 `@Global` 데코레이터를 달아주면 됩니다.

```ts
import { Module, Global } from '@nestjs/common'
import { CatsController } from './cats.controller'
import { CatsService } from './cats.service'

@Global()
@Module({
  controllers: [CatsController],
  providers: [CatsService],
  exports: [CatsService],
})
export class CatsModule {}
```

`@Global()` 데코레이터는 모듈을 글로벌 스콮으로 만듭니다. 글로벌 모듈은 딱 한번만 등록되어야 하며 보통 루트 또는 코어 모듈로부터 등록될 것입니다. 위의 예시에서는 CatsService가 이제 어디서나 접근 가능하고, CatsModule을 모듈의 import 어레이에 가져오지 않아도 쓸 수 있습니다.

그러나 모든 것을 글로벌로 만드느 것은 좋은 디자인이 아닙니다. 글로벌 모듈은 필요한 보일러플레이트의 양을 줄이기 위해 씁시다. import 어레이를 통해 의존성을 가져오고 컨슈머가 쓰는 것이 더 권장되는 방식입니다.

## Dynamic modules

Nest의 모듈 시스템은 아주 강력한 기능인 dynamic modules 을 가지고 있습니다.
이 기능은 우리가 프로바이더 설정과 등록을 동적으로 할 수 있게 해줍니다.
다이나믹 모듈에 관한 자세한 설명은 [여기](https://docs.nestjs.com/fundamentals/dynamic-modules)를 참고 하고 여기서는 간단하게 집고 넘어가겠습니다.

아래의 예시는 `DatabaseModule`을 dynamic module로 설정한 것입니다.

```ts
import { Module, DynamicModule } from '@nestjs/common'
import { createDatabaseProviders } from './database.providers'
import { Connection } from './connection.provider'

@Module({
  providers: [Connection],
})
export class DatabaseModule {
  static forRoot(entities = [], options?): DynamicModule {
    const providers = createDatabaseProviders(options, entities)
    return {
      module: DatabaseModule,
      providers: providers,
      exports: providers,
    }
  }
}
```

> forRoot 메소드는 dynamic 모듈을 동기/비동기 리턴할 수 있습니다.

위의 모듈은 `Connection` 을 기본 프로바이더로 가지고 있고 추가로 `forRoot()` 메소드를 통해 받은 entties와 options 오브젝트에 따라 프로바이더를 제공합니다.

`@Module` 데코레이터에 정의된 기본 모듈 메타데이터를 확장하여 다이나믹하게 모듈의 프로퍼티들을 전달하고 있다는 것을 주목합시다. 이것이 정적으로 선언된 `Connection` 프로바이더와 다이나믹하게 생성된 프로바이더를 함께 export 할 수 있는 방식입니다.

다이나믹 모듈을 글로벌 스콥에 등록하고 싶다면 리턴시에 `global` 프로퍼티를 `true`로 설정합니다.

```ts
return {
  global: true,
  module: DatabaseModule,
  providers: providers,
  exports: providers,
}
```

이렇게 생성된 `DatabaseModule`은 아래의 방법으로 임포트되어 사용할 수 있습니다.

```ts
import { Module } from '@nestjs/common'
import { DatabaseModule } from './database/database.module'
import { User } from './users/entities/user.entity'

@Module({
  imports: [DatabaseModule.forRoot([User])],
})
export class AppModule {}
```

만약 re-export 방식으로 바꾼다면 `forRoot()` 메소드는 exports 어레이에서 제거할 수 있습니다.

```ts
import { Module } from '@nestjs/common'
import { DatabaseModule } from './database/database.module'
import { User } from './users/entities/user.entity'

@Module({
  imports: [DatabaseModule.forRoot([User])],
  exports: [DatabaseModule],
})
export class AppModule {}
```

[다이나믹 모듈 챕터](https://docs.nestjs.com/fundamentals/dynamic-modules)는 더 자세히 이 주제를 다루고 [동작하는 예시](https://github.com/nestjs/nest/tree/master/sample/25-dynamic-modules)도 가지고 있습니다.
