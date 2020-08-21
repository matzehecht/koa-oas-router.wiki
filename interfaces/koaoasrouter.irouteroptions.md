[koa-oas-router](../README.md) › [KoaOasRouter](../classes/koaoasrouter.md) › [IRouterOptions](koaoasrouter.irouteroptions.md)

# Interface: IRouterOptions

## Hierarchy

* **IRouterOptions**

## Index

### Properties

* [methods](koaoasrouter.irouteroptions.md#optional-methods)
* [prefix](koaoasrouter.irouteroptions.md#optional-prefix)
* [routerPath](koaoasrouter.irouteroptions.md#optional-routerpath)
* [sensitive](koaoasrouter.irouteroptions.md#optional-sensitive)
* [strict](koaoasrouter.irouteroptions.md#optional-strict)

## Properties

### `Optional` methods

• **methods**? : *string[]*

Defined in node_modules/@types/koa-router/index.d.ts:32

Methods which should be supported by the router.

___

### `Optional` prefix

• **prefix**? : *undefined | string*

Defined in node_modules/@types/koa-router/index.d.ts:28

Prefix for all routes.

___

### `Optional` routerPath

• **routerPath**? : *undefined | string*

Defined in node_modules/@types/koa-router/index.d.ts:33

___

### `Optional` sensitive

• **sensitive**? : *undefined | false | true*

Defined in node_modules/@types/koa-router/index.d.ts:37

Whether or not routing should be case-sensitive.

___

### `Optional` strict

• **strict**? : *undefined | false | true*

Defined in node_modules/@types/koa-router/index.d.ts:44

Whether or not routes should matched strictly.

If strict matching is enabled, the trailing slash is taken into
account when matching routes.
