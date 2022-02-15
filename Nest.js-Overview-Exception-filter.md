# Exception filters

Nest는 앱의 모든 unhandled exception을 처리하는 내장 exceptions layer가 있습니다. 앱의 코드에서 핸들링 되지 않으면 이 레이어에서 exception을 받아 적절한 user-friendly한 response를 응답하게 됩니다.

![image](https://docs.nestjs.com/assets/Filter_1.png)

기본적으로 이 작업은 HttpException과 그 하위 타입의 exception 을 핸들링하는 내장된 global exception filter에서 행해집니다(이하 exception 을 예외라 하겠습니다). 예외가 인식될수 없는 것이라면(`HttpException` 또는 이것을 상속하는 클래스가 아니라면) 내장 예외 필터는 다음과 같은 기본 JSON 응답을 하게 됩니다.

```json
{
  "statusCode": 500,
  "message": "Internal server error"
}
```

> global exception filter는 http-errors 라이브러리를 부분적으로 지원합니다. 기본적으로 모든 예외는 statusCode와 message 프로퍼티를 가지고 있고 예외에 적절히 맞게 응답될 것입니다.(인식할 수 없는 경우에만 `InternalServerErrorException`으로 위와 같이 응답됩니다)

## Throwing standard exception

Nest는 `@nestjs/common`패키지에서 노출하고 있는 내장 `HttpException` 클래스를 가지고 있습니다. 전형적인 HTTP REST/GraphQL API 베이스의 앱에서는 특정 에러 발생시 standard HTTP 응답객체를 응답하는 것이 좋습니다.

예를 들어 `CatsController` 에서는 `findAll()` 메소드를 만들었는데, 어떠한 이유로 예외를 계속 던진다고 가정합시다. 이를 시연하기 위해 다음과 같이 작성합니다.

```ts
class CatsController {
  @Get()
  async findAll() {
    throw new HttpException('Forbidden', HttpStatus.FORBIDDEN)
  }
}
```

> 여기서 HttpStatus 를 썼는데요. 이것은 `@nestjs/common` 패키지에서 import 할 수 있는 helper enum입니다.

클라이언트가 이 endpoint를 호출하면 응답은 다음과 같이 보입니다.

```json
{
  "statusCode": 403,
  "message": "Forbidden"
}
```

`HttpException` 생성자는 응답을 결정하는 두개의 인자를 받습니다.

```ts
new HttpException(response: string | Record<string, any>, status: number): HttpException
```

- (첫번째 인자)`response` 인자는 JSON response body를 정의합니다. `string`이거나 `object`일 수 있습니다.
- (두번째 인자)`status` 인자는 [HTTP status code](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)를 정의합니다.

기본적으로 JSON response body는 다음 두개의 프로퍼티를 갖습니다.

- `statusCode`:stauts 인자로 제공된 http 상태 코드입니다.
- `message`: `status` 에 기반한 짧은 설명입니다.

message 만을 재정의하고 싶으면 `response` 인자에 string을 전달합니다. 전체 JSON reponse body를 재정의하고 싶다면 `response` 인자에 object를 전달합니다. nest는 이것을 serialize하여 JSON reponse body로 리턴합니다.

두번째 인자 `status` 에는 유효한 HTTP status code를 넣어야 합니다. 가장 좋은 예시는 `@nestjs/common`에서 HttpStatus enum을 불러와 사용하는 것입니다.

다음은 전체 response body를 overriding한 예제 입니다.

```ts
class CatsController {
  @Get()
  async findAll() {
    throw new HttpException(
      {
        status: HttpStatus.FORBIDDEN,
        error: 'This is a custom message',
      },
      HttpStatus.FORBIDDEN,
    )
  }
}
```

응답은 아래와 같이 보일 것입니다.

```json
{
  "status": 403,
  "error": "This is a custom message"
}
```

> ! 두번째 인자의 status는 실제 response 코드로 들어가고 첫번째 body를 overriding한 것은 json 객체에만 적용됩니다. 설명을 위한 예로 json body 에는 404로 http 상태코드는 200으로 응답할 수도 있습니다.

## Custom exceptions

많은 경우에 커스텀 예외가 필요하지 않고 내장 http 예외를 사용할 수 있습니다. 그럼에도 정말 커스텀 예외가 필요할 땐 HttpException 클래스를 상속하여 자신만의 exceptions hierarchy 를 만드는 것이 좋습니다. 이 방법으로 nest는 우리의 예외를 인식할 수 있게 되며 자동으로 에러 응답을 처리할 수 있습니다. 다음처럼 커스텀 예외를 구현해봅시다.

```ts
export class ForbiddenException extends HttpException {
  constructor() {
    super('Forbidden', HttpStatus.FORBIDDEN)
  }
}
```

`ForbiddenException` 은 `HttpException`을 extends 하기에 내장 exception handler가 인식할 수 있으며 위에서 정의한 `findAll()` 메서드에서 쓸 수 있습니다.

```ts
class CatsController {
  @Get()
  async findAll() {
    throw new ForbiddenException()
  }
}
```

## Built-in HTTP exceptions

Nest는 HttpException을 상속한 표준 예외 집합을 제공합니다. `@nestjs/common` 에서 가져올 수 있습니다.

- `BadRequestException`
- `UnauthorizedException`
- `NotFoundException`
- `ForbiddenException`
- `NotAcceptableException`
- `RequestTimeoutException`
- `ConflictException`
- `GoneException`
- `HttpVersionNotSupportedException`
- `PayloadTooLargeException`
- `UnsupportedMediaTypeException`
- `UnprocessableEntityException`
- `InternalServerErrorException`
- `NotImplementedException`
- `ImATeapotException`
- `MethodNotAllowedException`
- `BadGatewayException`
- `ServiceUnavailableException`
- `GatewayTimeoutException`
- `PreconditionFailedException`

## Exception filters

내장 예외 필터가 많은 경우에 자동으로 예외를 핸들링해주지만, 개발자는 full controll 가능한 exception layer를 원할 수 있습니다. 예를 들어 로깅을 추가할 수도 있고 동적인 팩터에 기반한 다른 형태의 JSON schema 를 원할 수도 있습니다. **Exception filters**는 이 목적에 부합하게 설계되었습니다. 이를 통해 정확한 흐름 제어와 클라이언트로 응답되는 내용을 컨트롤 할 수 있습니다.

HttpException 인스턴스를 캐칭하는 책임을 가진 exception filter를 만들어보고 이것을 통해 커스텀 응답 로직을 구현해 봅시다. 이를 위해서 우리는 가려진 플랫폼의 `Request` `Response` 객체에 접근해야합니다. `Request` 객체를 이용해 original `url` 정보를 가져오고 로깅 정보에 포함시켜보겠습니다. `Response` 객체를 이용해 `response.json()`메서드를 사용, 전송되는 응답을 직접 제어 해봅니다.

```ts
import { ExceptionFilter, Catch, ArgumentsHost, HttpException } from '@nestjs/common'
import { Request, Response } from 'express'

@Catch(HttpException)
export class HttpExceptionFilter implements ExceptionFilter {
  catch(exception: HttpException, host: ArgumentsHost) {
    const ctx = host.switchToHttp()
    const response = ctx.getResponse<Response>()
    const request = ctx.getRequest<Request>()
    const status = exception.getStatus()

    response.status(status).json({
      statusCode: status,
      timestamp: new Date().toISOString(),
      path: request.url,
    })
  }
}
```

> 모든 exceiption filter는 ExceptionFilter<T> 인터페이스를 implement 해야합니다. `T`는 `catch(exception: T, host: ArgumentsHost)` 메소드에서 exception의 타입을 지시해줍니다.

`@Catch(HttpException)` 데코레이터는 exception filter에 필요한 메타 데이터를 바인드 해주어 Nest에게 HttpException 타입의 exception만 관심이 있으며 이 외는 관심을 두지 않는 다는 것을 알려줍니다. `@Catch` 데코레이터는 하나 혹은 `,`로 구분된 리스트를 받아 filter가 처리할 type을 한번에 지정합니다.

## Arguments host

`catch()` 메소드의 파라미터를 봅시다. `exception` 파라미터는 처리될 exception object입니다. `host` 는 `ArgumentsHost` 객체로 아주 강력한 유틸리티 객체입니다. [execution context chapter](https://docs.nestjs.com/fundamentals/execution-context)에서 보다 자세히 다룰 것입니다. 이 코드 샘플에서는 `ArgumentsHost`의 helper method를 사용하여 request handler로부터 request와 response 객체의 레퍼런스를 획득합니다.(이때 핸들러는 예외가 발생한 컨트롤러일 것입니다)

이러한 레벨의 추상화는 `ArguemntsHost`가 모든 컨텍스트에 있을 수 있기 때문입니다. (예를 들어 우리 예시에서는 HTTP 서버 컨텍스트 위에 있지만, Microservice 일수도 WebSocket 일수도 있습니다) execution context 챕터에서 어떻게 적절한 arguments를 가져올 것인지 `ArgumentsHost`의 파워풀한 helper 함수들과 함께 다뤄보겠습니다. 이것은 우리가 generic exceiption filter를 모든 컨텍스트에서 동작시킬 수 있게 해줍니다.

## Binding filters

이제 우리의 `HttpExceptionFilter`를 `CatsController`의 `create()` 메소드에 달아봅시다.

```ts
class CatsController {
  @Post()
  @UseFilters(new HttpExceptionFilter())
  async create(@Body() createCatDto: CreateCatDto) {
    throw new ForbiddenException()
  }
}
```

> `@UseFilters` 데코레이터는 `@nestjs/common` 패키지에서 불러올 수 있습니다.

여기서 `@UseFilters` 데코레이터를 사용했는데요. `@Catch()` 데코레이터와 비슷하게 이것은 하나의 filter instance나 콤마로 구분된 filter instance list를 받을 수 있습니다. 여기서 우리는 `HttpExceptionFilter` 인스턴스를 생성했습니다.

대안으로 클래스 자체를 전달해서 인스턴스화와 의존성 주입을 프레임웍에 맡길 수도 있습니다.

```ts
class CatsController {
  @Post()
  @UseFilters(HttpExceptionFilter)
  async create(@Body() createCatDto: CreateCatDto) {
    throw new ForbiddenException()
  }
}
```

> 가급적 직접 인스턴스화 보다는 class 자체로 전달해주세요. 메모리 사용량을 줄일 수 있습니다. nest가 모든 모듈에 거쳐 인스턴스를 재사용(singleton) 하기 때문입니다.

위의 예시에서는 `HttpExceptionFilter`가 `create()` 라우트 핸들러에만 적용되어있습니다. 이것은 method-scoped 이죠. 다른 레벨의 스코프도 지정할 수 있습니다.

- method-scoped
- controller-scoped
- global-scoped

예를들어 이 필터를 컨트롤러 스콮으로 적용하려면 다음과 같이 하면 됩니다.

```ts
@UseFilters(HttpExceptionFilter)
class CatsController {
  @Post()
  async create(@Body() createCatDto: CreateCatDto) {
    throw new ForbiddenException()
  }
}
```

이 구조는 컨트롤러의 모든 핸들러에 HttpExceptionFilter가 적용되게 해줍니다.

글로벌 스콮으로 적용하고 싶다면 다음 처럼 하면됩니다.

```ts
async function bootstrap() {
  const app = await NestFactory.create(AppModule)
  app.useGlobalFilters(new HttpExceptionFilter())
  await app.listen(3000)
}
bootstrap()
```

> `useGlobalFilters()` 메소드는 게이트웨이나 하이브리드 앱에 대한 필터를 셋업해주진 않습니다.

글로벌 스콮 필터는 앱의 모든 곳에서 사용됩니다. 모든 컨트롤러와 모든 라우트 핸들러에서요. 의존성 주입이라는 말에서 보면 글로벌 필터는 모듈 밖에 존재하며 모듈의 컨텍스트 밖에 있으므로 의존성 주입이 되지 않습니다. 이런 문제를 해결하기 위해서 글로벌 스콮의 필터를 다른 모듈로 구현해서 등록하면 됩니다.

```ts
import { Module } from '@nestjs/common'
import { APP_FILTER } from '@nestjs/core'

@Module({
  providers: [
    {
      provide: APP_FILTER,
      useClass: HttpExceptionFilter,
    },
  ],
})
export class AppModule {}
```

> 이렇게 의존성을 주입할 때 어느 모듈에서 사용되느냐에 상관없이 필터 자체는 글로벌입니다.

우리는 이로부터 필요한 만큼 필터를 만들어 쓸 수 있습니다. 그냥 providers 어레이에 추가하면됩니다.

## Catch everything

모든 unhandled esception을 잡으려면 `@Catch()` 데코레이터의 파라미터를 빈 상태로 두세요.

아래 예시에서는 플랫폼에 구애받지 않고 작동합니다. 이것이 response 전달을 위해 HTTP adapter를 사용하고 platform-specific object를 직접 사용하지 않기 때문입니다.

```ts
import { ExceptionFilter, Catch, ArgumentsHost, HttpException, HttpStatus } from '@nestjs/common'
import { HttpAdapterHost } from '@nestjs/core'

@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  constructor(private readonly httpAdapterHost: HttpAdapterHost) {}

  catch(exception: unknown, host: ArgumentsHost): void {
    // In certain situations `httpAdapter` might not be available in the
    // constructor method, thus we should resolve it here.
    const { httpAdapter } = this.httpAdapterHost

    const ctx = host.switchToHttp()

    const httpStatus = exception instanceof HttpException ? exception.getStatus() : HttpStatus.INTERNAL_SERVER_ERROR

    const responseBody = {
      statusCode: httpStatus,
      timestamp: new Date().toISOString(),
      path: httpAdapter.getRequestUrl(ctx.getRequest()),
    }

    httpAdapter.reply(ctx.getResponse(), responseBody, httpStatus)
  }
}
```

## Inheritance

일반적으로 우리는 우리 앱의 모든 요구사항을 충족하는 exception 필터를 커스텀으로 만들 것입니다. 하지만 단순히 글로벌 exception filter를 extend하여 특정 factor에 대한 behavior를 override할 수도 있습니다.

베이스 필터의 예외 처리를 위임 받으려면 `BaseExceptionFilter`를 extend 하고 상속된 `catch()` 메소드를 호출합니다.

```ts
import { Catch, ArgumentsHost } from '@nestjs/common'
import { BaseExceptionFilter } from '@nestjs/core'

@Catch()
export class AllExceptionsFilter extends BaseExceptionFilter {
  catch(exception: unknown, host: ArgumentsHost) {
    super.catch(exception, host)
  }
}
```

> BaseExceptionFilter를 상속하는 필터를 메소드, 컨트롤러 스콮의 필터로 사용할 경우엔 new로 인스턴스화 하면 안됩니다. 대신에 프레임웍이 자동으로 인스턴스화 하게 두세요.

위의 구현은 아주 단순한 접근 방식을 보여줬습니다. 여러분은 이를 확장하여 앱의 비즈니스 로직에 맞춤 설계된 exception filter를 만들 수 있습니다.

글로벌 필터들은 base filter를 확장할 수 있습니다. 이것은 두가지 방식으로 될 수 있는데요.

첫번째 방법은 `HttpServer` 레퍼런스를 커스텀 글로벌 필터의 인스턴스화 시점에 주입해주는 것입니다.

```ts
async function bootstrap() {
  const app = await NestFactory.create(AppModule)

  const { httpAdapter } = app.get(HttpAdapterHost)
  app.useGlobalFilters(new AllExceptionsFilter(httpAdapter))

  await app.listen(3000)
}
bootstrap()
```

두번째 방법은 위에서 보았던 `APP_FILTER` 토큰을 이용하는 것입니다.

```ts
import { Module } from '@nestjs/common'
import { APP_FILTER } from '@nestjs/core'

@Module({
  providers: [
    {
      provide: APP_FILTER,
      useClass: HttpExceptionFilter,
    },
  ],
})
export class AppModule {}
```