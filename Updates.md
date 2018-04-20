### 1.0.8-beta 
> 2017-04-20
* [**BREAKING CHANGE**] : **Serialize** and **Deserialize** methods are removed from "bonbons", you can access same methods with  **TypedSerializer.ToObject**  and  **TypedSerializer.FromObject** .
* [**BREAKING CHANGE**] : **@Serialization** and **@Deserialization** are rename to **@Serialize** and **@Deserialize**.
* now **BaseController.toJSON** and **new JsonResult()** allow static-typed parsing into deepth , but the default config is close. You can open it in two methods, [read it](https://github.com/ws-node/Bonbons/wiki/Static-typed-serialization) to learn more.

### 1.0.7-beta 
> 2017-04-19
* now params, queryParams and form-object and be inject into method parameters list and access easily.
* add [cerialize] package to use typed-static serialization for form-object and JsonResult

### 1.0.5-beta 
> 2017-04-18
* introduce 5 decorators for form control(@FromBody/@FromForm/@FormData/@RawBody/@TextBody)
* Server is deprecated, please use alias "Bonbons" to replace it : "Bonbons.Create()......."

### 1.0.4-beta 
> 2017-04-18
* fix typings error
* rebuild controller context

### 1.0.3-beta 
> 2017-04-16
* build context for constroller and wrap request/response
* middlewares supported (@Middleware)

### 1.0.2-beta 
> 2017-04-16
* basic features for Injectable (scoped/singleton)
* basic features for IoC (Constructor injection)
* interface-service dependency split is supported (implements with abstract class)

### 1.0.1-beta 
> 2017-04-08
* basic features for Controller
* basic decorators(@Route/@Method/@Controller)

### 1.0.0-beta 
> 2017-04-07
* create PROJECT Bonbons