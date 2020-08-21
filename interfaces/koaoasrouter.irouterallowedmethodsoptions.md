[koa-oas-router](../README.md) › [KoaOasRouter](../classes/koaoasrouter.md) › [IRouterAllowedMethodsOptions](koaoasrouter.irouterallowedmethodsoptions.md)

# Interface: IRouterAllowedMethodsOptions

## Hierarchy

* **IRouterAllowedMethodsOptions**

## Index

### Properties

* [methodNotAllowed](koaoasrouter.irouterallowedmethodsoptions.md#optional-methodnotallowed)
* [notImplemented](koaoasrouter.irouterallowedmethodsoptions.md#optional-notimplemented)
* [throw](koaoasrouter.irouterallowedmethodsoptions.md#optional-throw)

## Properties

### `Optional` methodNotAllowed

• **methodNotAllowed**? : *undefined | function*

Defined in node_modules/@types/koa-router/index.d.ts:89

throw the returned value in place of the default MethodNotAllowed error

___

### `Optional` notImplemented

• **notImplemented**? : *undefined | function*

Defined in node_modules/@types/koa-router/index.d.ts:85

throw the returned value in place of the default NotImplemented error

___

### `Optional` throw

• **throw**? : *undefined | false | true*

Defined in node_modules/@types/koa-router/index.d.ts:81

throw error instead of setting status and header
