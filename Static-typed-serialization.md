> **Static-Typed Serialization** is based on [cerialize](https://github.com/weichx/cerialize).

When we process a form, it is sometimes advantageous to have a static structure-defined form model because it statically describes the form's data structure, and the structure of the form usually doesn’t change easily.

**TypeScript makes this idea possible.**

#### HOW IT WORKS?

* First of all, we need to build a model. The model can be simple, or it can use a more complex data contract (implemented by using **[cerialize](https://github.com/weichx/cerialize)**) but it must be an ES6 class structure.
```TYPESCRIPT
// it's really simple
export class OriginModel {
    private name: string;
    private max: number;
}

// or create a more complex model to implement key's conversion
export class PostModel {

    // this is an alias of cerialize's decorators : [@serializeAs]
    @Serialize("received_name")
    @Deserialize("NAME_TEST")
    private _name: string;
    public get Name() { return this._name; }

    @Serialize(Number, "receivedMax")
    @Deserialize(Number, "MAX_TEST")
    private _max: number;
    public get MAX() { return this._max; }

}
```
* Then use the TypedSerializer provided by the framework to achieve data conversion, and fine-grained field control.
```TYPESCRIPT
const model:PostModel = TypedSerializer.FromJSON(
    `{"NAME_TEST":"aaa","MAX_TEST":123}`, PostModel);
console.log(model.Name); // "aaa"
console.log(model.MAX); // 123
console.log(TypedSerializer.ToJSON(model)) 
// {"received_name":"aaa", "receivedMax":123}
```
