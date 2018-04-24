### 1.0.13-beta 
> 2018-04-24
* [**BREAKING CHANGE**] : Rename pipe "transform" name to "process".
* Pipe middleware is upgraded with many methods.
* Pipe factory is now introduced.
```TYPESCRIPT
export class TokenCheck extends MiddlewarePipe {

    constructor(private token: string) { super(); }

    process(): void | Promise<void> {
        const tk: string = this.context.request.headers.get("jwt-token");
        if (!tk || tk !== (this.token || "default_token")) {
            // this.throws("401 unauthorize");
            this.redirect(301, "/api/error401");
        }
    }

}

export const Authorize: IPipeFactory = createPipeBundle(TokenCheck);

// then use this factory
    @Method("GET")
    @Route("error401")
    public page401(): string {
        return "401 unauthorize.";
    }

    @Method("POST")
    @Route("post/:id/details/:name", ["query", "find"])
    @Pipes([Authorize("useful_token")])
    public POSTIndex(......
```
* Resolve the problems of pipe context in request line.

### 1.0.12-beta 
> 2018-04-23
* Pipe support - ES6 class-style middlewares.
* @Pipes decorators is introduced for method and controller.
* Async pipe support.
* Add locals container to context(and response).
* Add errors container to context.

### 1.0.10-beta 
> 2018-04-22
* Response headers is availiable now.
* Static-typed resolver now is configurable by implementing the interface "IStaticTypedResolver" and useOption when app starts.
* X-Powered-By now is configurable.
* Improve intellisence for TypeScript when useOptions.
* **StringResult** - string encoding is supported.

### 1.0.9-beta 
> 2018-04-21
* All form support decorators now can be add to route method.
* now ES7 async/await syntax is introduced to route method and it works well.
* Request headers is accessable now.

### 1.0.8-beta 
> 2018-04-20
* [**BREAKING CHANGE**] : **Serialize** and **Deserialize** methods are removed from "bonbons", you can access same methods with  **TypedSerializer.ToObject**  and  **TypedSerializer.FromObject** .
* [**BREAKING CHANGE**] : **@Serialization** and **@Deserialization** are rename to **@Serialize** and **@Deserialize**.
* now **BaseController.toJSON** and **new JsonResult()** allow static-typed parsing into deepth , but the default config is close. You can open it in two methods, [read it](https://github.com/ws-node/Bonbons/wiki/Static-typed-serialization) to learn more.
--------------------
##### How to open : 
* globally : 
```TYPESCRIPT
Bonbons.Create()
    .useOptions(JSON_RESULT_OPTIONS, { indentation: true, staticType: true })
```
* in method : 
```TYPESCRIPT
    @Method("POST")
    @Route("post/:id/details/:name", ["query", "find"])
    @Middleware([], false)
    public POSTIndex(
        id: number,
        name: string,
        query: string,
        find: string,
        @FromBody() params: PostModel): JsonResult {

        console.log("this is a post method");
        console.log(`${id} - ${name} - ${query} - ${find}`);
        console.log(`${typeof id} - ${typeof name} - ${typeof query} - ${typeof find}`);
        console.log(params);
        console.log(Object.getPrototypeOf(params).constructor.name);
        return this.toJSON({
            theParams: params,
            theName: name,
            theQuery: query,
            theId: id,
            theFind: find
        }, { resolver: JsonResultResolvers.decamalize });
    }
```
------------------------

### 1.0.7-beta 
> 2018-04-19
* now params, queryParams and form-object and be inject into method parameters list and access easily.
* add [cerialize] package to use typed-static serialization for form-object and JsonResult

### 1.0.5-beta 
> 2018-04-18
* introduce 5 decorators for form control(@FromBody/@FromForm/@FormData/@RawBody/@TextBody)
* Server is deprecated, please use alias "Bonbons" to replace it : "Bonbons.Create()......."

### 1.0.4-beta 
> 2017-04-18
* fix typings error
* rebuild controller context

### 1.0.3-beta 
> 2018-04-16
* build context for constroller and wrap request/response
* middlewares supported (@Middleware)

### 1.0.2-beta 
> 2018-04-16
* basic features for Injectable (scoped/singleton)
* basic features for IoC (Constructor injection)
* interface-service dependency split is supported (implements with abstract class)

### 1.0.1-beta 
> 2018-04-08
* basic features for Controller
* basic decorators(@Route/@Method/@Controller)

### 1.0.0-beta 
> 2018-04-07
* create PROJECT Bonbons