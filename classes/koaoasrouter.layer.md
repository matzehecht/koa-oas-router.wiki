[koa-oas-router](../README.md) › [KoaOasRouter](koaoasrouter.md) › [Layer](koaoasrouter.layer.md)

# Class: Layer

## Hierarchy

* **Layer**

## Index

### Constructors

* [constructor](koaoasrouter.layer.md#constructor)

### Properties

* [methods](koaoasrouter.layer.md#methods)
* [name](koaoasrouter.layer.md#name)
* [opts](koaoasrouter.layer.md#opts)
* [paramNames](koaoasrouter.layer.md#paramnames)
* [path](koaoasrouter.layer.md#path)
* [regexp](koaoasrouter.layer.md#regexp)
* [stack](koaoasrouter.layer.md#stack)

### Methods

* [captures](koaoasrouter.layer.md#captures)
* [match](koaoasrouter.layer.md#match)
* [param](koaoasrouter.layer.md#param)
* [params](koaoasrouter.layer.md#params)
* [setPrefix](koaoasrouter.layer.md#setprefix)
* [url](koaoasrouter.layer.md#url)

## Constructors

###  constructor

\+ **new Layer**(`path`: string | RegExp, `methods`: string[], `middleware`: Router.IMiddleware, `opts?`: [ILayerOptions](../interfaces/koaoasrouter.ilayeroptions.md)): *[Layer](koaoasrouter.layer.md)*

Defined in node_modules/@types/koa-router/index.d.ts:129

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; RegExp |
`methods` | string[] |
`middleware` | Router.IMiddleware |
`opts?` | [ILayerOptions](../interfaces/koaoasrouter.ilayeroptions.md) |

**Returns:** *[Layer](koaoasrouter.layer.md)*

\+ **new Layer**(`path`: string | RegExp, `methods`: string[], `middleware`: Array‹Router.IMiddleware›, `opts?`: [ILayerOptions](../interfaces/koaoasrouter.ilayeroptions.md)): *[Layer](koaoasrouter.layer.md)*

Defined in node_modules/@types/koa-router/index.d.ts:131

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; RegExp |
`methods` | string[] |
`middleware` | Array‹Router.IMiddleware› |
`opts?` | [ILayerOptions](../interfaces/koaoasrouter.ilayeroptions.md) |

**Returns:** *[Layer](koaoasrouter.layer.md)*

## Properties

###  methods

• **methods**: *string[]*

Defined in node_modules/@types/koa-router/index.d.ts:125

___

###  name

• **name**: *string*

Defined in node_modules/@types/koa-router/index.d.ts:124

___

###  opts

• **opts**: *[ILayerOptions](../interfaces/koaoasrouter.ilayeroptions.md)*

Defined in node_modules/@types/koa-router/index.d.ts:123

___

###  paramNames

• **paramNames**: *[ParamName](koaoasrouter.paramname.md)[]*

Defined in node_modules/@types/koa-router/index.d.ts:126

___

###  path

• **path**: *string*

Defined in node_modules/@types/koa-router/index.d.ts:129

___

###  regexp

• **regexp**: *RegExp*

Defined in node_modules/@types/koa-router/index.d.ts:128

___

###  stack

• **stack**: *Router.IMiddleware[]*

Defined in node_modules/@types/koa-router/index.d.ts:127

## Methods

###  captures

▸ **captures**(`path`: string): *string[]*

Defined in node_modules/@types/koa-router/index.d.ts:147

Returns array of regexp url path captures.

**Parameters:**

Name | Type |
------ | ------ |
`path` | string |

**Returns:** *string[]*

___

###  match

▸ **match**(`path`: string): *boolean*

Defined in node_modules/@types/koa-router/index.d.ts:137

Returns whether request `path` matches route.

**Parameters:**

Name | Type |
------ | ------ |
`path` | string |

**Returns:** *boolean*

___

###  param

▸ **param**(`param`: string, `fn`: Router.IMiddleware): *[Layer](koaoasrouter.layer.md)*

Defined in node_modules/@types/koa-router/index.d.ts:157

Run validations on route named parameters.

**Parameters:**

Name | Type |
------ | ------ |
`param` | string |
`fn` | Router.IMiddleware |

**Returns:** *[Layer](koaoasrouter.layer.md)*

___

###  params

▸ **params**(`path`: string | RegExp, `captures`: string[], `existingParams?`: Object): *Object*

Defined in node_modules/@types/koa-router/index.d.ts:142

Returns map of URL parameters for given `path` and `paramNames`.

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; RegExp |
`captures` | string[] |
`existingParams?` | Object |

**Returns:** *Object*

___

###  setPrefix

▸ **setPrefix**(`prefix`: string): *[Layer](koaoasrouter.layer.md)*

Defined in node_modules/@types/koa-router/index.d.ts:162

Prefix route path.

**Parameters:**

Name | Type |
------ | ------ |
`prefix` | string |

**Returns:** *[Layer](koaoasrouter.layer.md)*

___

###  url

▸ **url**(`params`: Object): *string*

Defined in node_modules/@types/koa-router/index.d.ts:152

Generate URL for route using given `params`.

**Parameters:**

Name | Type |
------ | ------ |
`params` | Object |

**Returns:** *string*
