[koa-oas-router](../README.md) › [KoaOasRouter](koaoasrouter.md)

# Class: KoaOasRouter ‹**StateT, CustomT, StateT, CustomT**›

A child class of the koa-router. It extends the koa-router by some features that can be used with oas.

**`export`** 

## Type parameters

▪ **StateT**

▪ **CustomT**

▪ **StateT**

▪ **CustomT**

## Hierarchy

* Router

  ↳ **KoaOasRouter**

## Index

### Classes

* [Layer](koaoasrouter.layer.md)
* [ParamName](koaoasrouter.paramname.md)

### Interfaces

* [ILayerOptions](../interfaces/koaoasrouter.ilayeroptions.md)
* [IParamMiddleware](../interfaces/koaoasrouter.iparammiddleware.md)
* [IRouterAllowedMethodsOptions](../interfaces/koaoasrouter.irouterallowedmethodsoptions.md)
* [IRouterContext](../interfaces/koaoasrouter.iroutercontext.md)
* [IRouterOptions](../interfaces/koaoasrouter.irouteroptions.md)
* [IRouterParamContext](../interfaces/koaoasrouter.irouterparamcontext.md)
* [IRoutesMatch](../interfaces/koaoasrouter.iroutesmatch.md)
* [IUrlOptionsQuery](../interfaces/koaoasrouter.iurloptionsquery.md)

### Type aliases

* [IMiddleware](koaoasrouter.md#static-imiddleware)
* [RouterContext](koaoasrouter.md#static-routercontext)

### Constructors

* [constructor](koaoasrouter.md#constructor)

### Properties

* [params](koaoasrouter.md#params)
* [stack](koaoasrouter.md#stack)

### Methods

* [addRoutesFromSpecification](koaoasrouter.md#addroutesfromspecification)
* [all](koaoasrouter.md#all)
* [allowedMethods](koaoasrouter.md#allowedmethods)
* [del](koaoasrouter.md#del)
* [delete](koaoasrouter.md#delete)
* [get](koaoasrouter.md#get)
* [head](koaoasrouter.md#head)
* [link](koaoasrouter.md#link)
* [match](koaoasrouter.md#match)
* [middleware](koaoasrouter.md#middleware)
* [options](koaoasrouter.md#options)
* [param](koaoasrouter.md#param)
* [patch](koaoasrouter.md#patch)
* [post](koaoasrouter.md#post)
* [prefix](koaoasrouter.md#prefix)
* [put](koaoasrouter.md#put)
* [redirect](koaoasrouter.md#redirect)
* [register](koaoasrouter.md#register)
* [route](koaoasrouter.md#route)
* [routes](koaoasrouter.md#routes)
* [unlink](koaoasrouter.md#unlink)
* [url](koaoasrouter.md#url)
* [use](koaoasrouter.md#use)
* [url](koaoasrouter.md#static-url)

## Type aliases

### `Static` IMiddleware

Ƭ **IMiddleware**: *Koa.Middleware‹StateT, CustomT & [IRouterParamContext](../interfaces/koaoasrouter.irouterparamcontext.md)‹StateT, CustomT››*

Defined in node_modules/@types/koa-router/index.d.ts:70

___

### `Static` RouterContext

Ƭ **RouterContext**: *Koa.ParameterizedContext‹StateT, CustomT & [IRouterParamContext](../interfaces/koaoasrouter.irouterparamcontext.md)‹StateT, CustomT››*

Defined in node_modules/@types/koa-router/index.d.ts:63

## Constructors

###  constructor

\+ **new KoaOasRouter**(`opt?`: [IRouterOptions](../interfaces/koaoasrouter.irouteroptions.md)): *[KoaOasRouter](koaoasrouter.md)*

*Overrides void*

*Defined in [src/index.ts:22](https://github.com/matzehecht/koa-oas-router/blob/32d5b0a/src/index.ts#L22)*

Creates an instance of KoaOasRouter.

**`memberof`** KoaOasRouter

**Parameters:**

Name | Type |
------ | ------ |
`opt?` | [IRouterOptions](../interfaces/koaoasrouter.irouteroptions.md) |

**Returns:** *[KoaOasRouter](koaoasrouter.md)*

## Properties

###  params

• **params**: *Object*

*Inherited from [KoaOasRouter](koaoasrouter.md).[params](koaoasrouter.md#params)*

Defined in node_modules/@types/koa-router/index.d.ts:167

___

###  stack

• **stack**: *Array‹[Layer](koaoasrouter.layer.md)›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[stack](koaoasrouter.md#stack)*

Defined in node_modules/@types/koa-router/index.d.ts:168

## Methods

###  addRoutesFromSpecification

▸ **addRoutesFromSpecification**(`specification`: [Specification](../interfaces/specification.md), `opts?`: [AddFromSpecificationOpts](../interfaces/addfromspecificationopts.md)): *Promise‹any›*

*Defined in [src/index.ts:45](https://github.com/matzehecht/koa-oas-router/blob/32d5b0a/src/index.ts#L45)*

Adds the routes from a specification to the router. As implementation it uses the controllers from the opts.controllerBasePath (default = '../controller').
The name of the controller file is the first tag of a operation in pascal case.
The name of the function in the controller file is the operationId.
The specification will be validated by oas-validator. You can opt this out with opts.validateSpecification.
If a implementation is not found this function will add a stub for that. You can opt this out with opts.provideStubs.

**`async`** 

**`memberof`** KoaOasRouter

**Parameters:**

Name | Type |
------ | ------ |
`specification` | [Specification](../interfaces/specification.md) |
`opts?` | [AddFromSpecificationOpts](../interfaces/addfromspecificationopts.md) |

**Returns:** *Promise‹any›*

___

###  all

▸ **all**(`name`: string, `path`: string | RegExp, ...`middleware`: Array‹Router.IMiddleware‹StateT, CustomT››): *Router‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[all](koaoasrouter.md#all)*

Defined in node_modules/@types/koa-router/index.d.ts:431

Register route with all methods.

**Parameters:**

Name | Type |
------ | ------ |
`name` | string |
`path` | string &#124; RegExp |
`...middleware` | Array‹Router.IMiddleware‹StateT, CustomT›› |

**Returns:** *Router‹StateT, CustomT›*

▸ **all**(`path`: string | RegExp | (string | RegExp‹›)[], ...`middleware`: Array‹Router.IMiddleware‹StateT, CustomT››): *Router‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[all](koaoasrouter.md#all)*

Defined in node_modules/@types/koa-router/index.d.ts:436

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; RegExp &#124; (string &#124; RegExp‹›)[] |
`...middleware` | Array‹Router.IMiddleware‹StateT, CustomT›› |

**Returns:** *Router‹StateT, CustomT›*

▸ **all**‹**T**, **U**›(`name`: string, `path`: string | RegExp, `middleware`: Koa.Middleware‹T, U›, `routeHandler`: Router.IMiddleware‹StateT & T, CustomT & U›): *Router‹StateT & T, CustomT & U›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[all](koaoasrouter.md#all)*

Defined in node_modules/@types/koa-router/index.d.ts:440

**Type parameters:**

▪ **T**

▪ **U**

**Parameters:**

Name | Type |
------ | ------ |
`name` | string |
`path` | string &#124; RegExp |
`middleware` | Koa.Middleware‹T, U› |
`routeHandler` | Router.IMiddleware‹StateT & T, CustomT & U› |

**Returns:** *Router‹StateT & T, CustomT & U›*

▸ **all**‹**T**, **U**›(`path`: string | RegExp | (string | RegExp‹›)[], `middleware`: Koa.Middleware‹T, U›, `routeHandler`: Router.IMiddleware‹StateT & T, CustomT & U›): *Router‹StateT & T, CustomT & U›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[all](koaoasrouter.md#all)*

Defined in node_modules/@types/koa-router/index.d.ts:446

**Type parameters:**

▪ **T**

▪ **U**

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; RegExp &#124; (string &#124; RegExp‹›)[] |
`middleware` | Koa.Middleware‹T, U› |
`routeHandler` | Router.IMiddleware‹StateT & T, CustomT & U› |

**Returns:** *Router‹StateT & T, CustomT & U›*

___

###  allowedMethods

▸ **allowedMethods**(`options?`: Router.IRouterAllowedMethodsOptions): *Router.IMiddleware‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[allowedMethods](koaoasrouter.md#allowedmethods)*

Defined in node_modules/@types/koa-router/index.d.ts:472

Returns separate middleware for responding to `OPTIONS` requests with
an `Allow` header containing the allowed methods, as well as responding
with `405 Method Not Allowed` and `501 Not Implemented` as appropriate.

**Parameters:**

Name | Type |
------ | ------ |
`options?` | Router.IRouterAllowedMethodsOptions |

**Returns:** *Router.IMiddleware‹StateT, CustomT›*

___

###  del

▸ **del**(`name`: string, `path`: string | RegExp, ...`middleware`: Array‹Router.IMiddleware‹StateT, CustomT››): *Router‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[del](koaoasrouter.md#del)*

Defined in node_modules/@types/koa-router/index.d.ts:335

Alias for `router.delete()` because delete is a reserved word

**Parameters:**

Name | Type |
------ | ------ |
`name` | string |
`path` | string &#124; RegExp |
`...middleware` | Array‹Router.IMiddleware‹StateT, CustomT›› |

**Returns:** *Router‹StateT, CustomT›*

▸ **del**(`path`: string | RegExp | (string | RegExp‹›)[], ...`middleware`: Array‹Router.IMiddleware‹StateT, CustomT››): *Router‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[del](koaoasrouter.md#del)*

Defined in node_modules/@types/koa-router/index.d.ts:340

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; RegExp &#124; (string &#124; RegExp‹›)[] |
`...middleware` | Array‹Router.IMiddleware‹StateT, CustomT›› |

**Returns:** *Router‹StateT, CustomT›*

▸ **del**‹**T**, **U**›(`name`: string, `path`: string | RegExp, `middleware`: Koa.Middleware‹T, U›, `routeHandler`: Router.IMiddleware‹StateT & T, CustomT & U›): *Router‹StateT & T, CustomT & U›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[del](koaoasrouter.md#del)*

Defined in node_modules/@types/koa-router/index.d.ts:344

**Type parameters:**

▪ **T**

▪ **U**

**Parameters:**

Name | Type |
------ | ------ |
`name` | string |
`path` | string &#124; RegExp |
`middleware` | Koa.Middleware‹T, U› |
`routeHandler` | Router.IMiddleware‹StateT & T, CustomT & U› |

**Returns:** *Router‹StateT & T, CustomT & U›*

▸ **del**‹**T**, **U**›(`path`: string | RegExp | (string | RegExp‹›)[], `middleware`: Koa.Middleware‹T, U›, `routeHandler`: Router.IMiddleware‹StateT & T, CustomT & U›): *Router‹StateT & T, CustomT & U›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[del](koaoasrouter.md#del)*

Defined in node_modules/@types/koa-router/index.d.ts:350

**Type parameters:**

▪ **T**

▪ **U**

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; RegExp &#124; (string &#124; RegExp‹›)[] |
`middleware` | Koa.Middleware‹T, U› |
`routeHandler` | Router.IMiddleware‹StateT & T, CustomT & U› |

**Returns:** *Router‹StateT & T, CustomT & U›*

___

###  delete

▸ **delete**(`name`: string, `path`: string | RegExp, ...`middleware`: Array‹Router.IMiddleware‹StateT, CustomT››): *Router‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[delete](koaoasrouter.md#delete)*

Defined in node_modules/@types/koa-router/index.d.ts:311

HTTP delete method

**Parameters:**

Name | Type |
------ | ------ |
`name` | string |
`path` | string &#124; RegExp |
`...middleware` | Array‹Router.IMiddleware‹StateT, CustomT›› |

**Returns:** *Router‹StateT, CustomT›*

▸ **delete**(`path`: string | RegExp | (string | RegExp‹›)[], ...`middleware`: Array‹Router.IMiddleware‹StateT, CustomT››): *Router‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[delete](koaoasrouter.md#delete)*

Defined in node_modules/@types/koa-router/index.d.ts:316

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; RegExp &#124; (string &#124; RegExp‹›)[] |
`...middleware` | Array‹Router.IMiddleware‹StateT, CustomT›› |

**Returns:** *Router‹StateT, CustomT›*

▸ **delete**‹**T**, **U**›(`name`: string, `path`: string | RegExp, `middleware`: Koa.Middleware‹T, U›, `routeHandler`: Router.IMiddleware‹StateT & T, CustomT & U›): *Router‹StateT & T, CustomT & U›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[delete](koaoasrouter.md#delete)*

Defined in node_modules/@types/koa-router/index.d.ts:320

**Type parameters:**

▪ **T**

▪ **U**

**Parameters:**

Name | Type |
------ | ------ |
`name` | string |
`path` | string &#124; RegExp |
`middleware` | Koa.Middleware‹T, U› |
`routeHandler` | Router.IMiddleware‹StateT & T, CustomT & U› |

**Returns:** *Router‹StateT & T, CustomT & U›*

▸ **delete**‹**T**, **U**›(`path`: string | RegExp | (string | RegExp‹›)[], `middleware`: Koa.Middleware‹T, U›, `routeHandler`: Router.IMiddleware‹StateT & T, CustomT & U›): *Router‹StateT & T, CustomT & U›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[delete](koaoasrouter.md#delete)*

Defined in node_modules/@types/koa-router/index.d.ts:326

**Type parameters:**

▪ **T**

▪ **U**

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; RegExp &#124; (string &#124; RegExp‹›)[] |
`middleware` | Koa.Middleware‹T, U› |
`routeHandler` | Router.IMiddleware‹StateT & T, CustomT & U› |

**Returns:** *Router‹StateT & T, CustomT & U›*

___

###  get

▸ **get**(`name`: string, `path`: string | RegExp, ...`middleware`: Array‹Router.IMiddleware‹StateT, CustomT››): *Router‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[get](koaoasrouter.md#get)*

Defined in node_modules/@types/koa-router/index.d.ts:191

HTTP get method

**Parameters:**

Name | Type |
------ | ------ |
`name` | string |
`path` | string &#124; RegExp |
`...middleware` | Array‹Router.IMiddleware‹StateT, CustomT›› |

**Returns:** *Router‹StateT, CustomT›*

▸ **get**(`path`: string | RegExp | (string | RegExp‹›)[], ...`middleware`: Array‹Router.IMiddleware‹StateT, CustomT››): *Router‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[get](koaoasrouter.md#get)*

Defined in node_modules/@types/koa-router/index.d.ts:196

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; RegExp &#124; (string &#124; RegExp‹›)[] |
`...middleware` | Array‹Router.IMiddleware‹StateT, CustomT›› |

**Returns:** *Router‹StateT, CustomT›*

▸ **get**‹**T**, **U**›(`name`: string, `path`: string | RegExp, `middleware`: Koa.Middleware‹T, U›, `routeHandler`: Router.IMiddleware‹StateT & T, CustomT & U›): *Router‹StateT & T, CustomT & U›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[get](koaoasrouter.md#get)*

Defined in node_modules/@types/koa-router/index.d.ts:200

**Type parameters:**

▪ **T**

▪ **U**

**Parameters:**

Name | Type |
------ | ------ |
`name` | string |
`path` | string &#124; RegExp |
`middleware` | Koa.Middleware‹T, U› |
`routeHandler` | Router.IMiddleware‹StateT & T, CustomT & U› |

**Returns:** *Router‹StateT & T, CustomT & U›*

▸ **get**‹**T**, **U**›(`path`: string | RegExp | (string | RegExp‹›)[], `middleware`: Koa.Middleware‹T, U›, `routeHandler`: Router.IMiddleware‹StateT & T, CustomT & U›): *Router‹StateT & T, CustomT & U›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[get](koaoasrouter.md#get)*

Defined in node_modules/@types/koa-router/index.d.ts:206

**Type parameters:**

▪ **T**

▪ **U**

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; RegExp &#124; (string &#124; RegExp‹›)[] |
`middleware` | Koa.Middleware‹T, U› |
`routeHandler` | Router.IMiddleware‹StateT & T, CustomT & U› |

**Returns:** *Router‹StateT & T, CustomT & U›*

___

###  head

▸ **head**(`name`: string, `path`: string | RegExp, ...`middleware`: Array‹Router.IMiddleware‹StateT, CustomT››): *Router‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[head](koaoasrouter.md#head)*

Defined in node_modules/@types/koa-router/index.d.ts:359

HTTP head method

**Parameters:**

Name | Type |
------ | ------ |
`name` | string |
`path` | string &#124; RegExp |
`...middleware` | Array‹Router.IMiddleware‹StateT, CustomT›› |

**Returns:** *Router‹StateT, CustomT›*

▸ **head**(`path`: string | RegExp | (string | RegExp‹›)[], ...`middleware`: Array‹Router.IMiddleware‹StateT, CustomT››): *Router‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[head](koaoasrouter.md#head)*

Defined in node_modules/@types/koa-router/index.d.ts:364

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; RegExp &#124; (string &#124; RegExp‹›)[] |
`...middleware` | Array‹Router.IMiddleware‹StateT, CustomT›› |

**Returns:** *Router‹StateT, CustomT›*

▸ **head**‹**T**, **U**›(`name`: string, `path`: string | RegExp, `middleware`: Koa.Middleware‹T, U›, `routeHandler`: Router.IMiddleware‹StateT & T, CustomT & U›): *Router‹StateT & T, CustomT & U›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[head](koaoasrouter.md#head)*

Defined in node_modules/@types/koa-router/index.d.ts:368

**Type parameters:**

▪ **T**

▪ **U**

**Parameters:**

Name | Type |
------ | ------ |
`name` | string |
`path` | string &#124; RegExp |
`middleware` | Koa.Middleware‹T, U› |
`routeHandler` | Router.IMiddleware‹StateT & T, CustomT & U› |

**Returns:** *Router‹StateT & T, CustomT & U›*

▸ **head**‹**T**, **U**›(`path`: string | RegExp | (string | RegExp‹›)[], `middleware`: Koa.Middleware‹T, U›, `routeHandler`: Router.IMiddleware‹StateT & T, CustomT & U›): *Router‹StateT & T, CustomT & U›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[head](koaoasrouter.md#head)*

Defined in node_modules/@types/koa-router/index.d.ts:374

**Type parameters:**

▪ **T**

▪ **U**

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; RegExp &#124; (string &#124; RegExp‹›)[] |
`middleware` | Koa.Middleware‹T, U› |
`routeHandler` | Router.IMiddleware‹StateT & T, CustomT & U› |

**Returns:** *Router‹StateT & T, CustomT & U›*

___

###  link

▸ **link**(`name`: string, `path`: string | RegExp, ...`middleware`: Array‹Router.IMiddleware‹StateT, CustomT››): *Router‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[link](koaoasrouter.md#link)*

Defined in node_modules/@types/koa-router/index.d.ts:263

HTTP link method

**Parameters:**

Name | Type |
------ | ------ |
`name` | string |
`path` | string &#124; RegExp |
`...middleware` | Array‹Router.IMiddleware‹StateT, CustomT›› |

**Returns:** *Router‹StateT, CustomT›*

▸ **link**(`path`: string | RegExp | (string | RegExp‹›)[], ...`middleware`: Array‹Router.IMiddleware‹StateT, CustomT››): *Router‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[link](koaoasrouter.md#link)*

Defined in node_modules/@types/koa-router/index.d.ts:268

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; RegExp &#124; (string &#124; RegExp‹›)[] |
`...middleware` | Array‹Router.IMiddleware‹StateT, CustomT›› |

**Returns:** *Router‹StateT, CustomT›*

▸ **link**‹**T**, **U**›(`name`: string, `path`: string | RegExp, `middleware`: Koa.Middleware‹T, U›, `routeHandler`: Router.IMiddleware‹StateT & T, CustomT & U›): *Router‹StateT & T, CustomT & U›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[link](koaoasrouter.md#link)*

Defined in node_modules/@types/koa-router/index.d.ts:272

**Type parameters:**

▪ **T**

▪ **U**

**Parameters:**

Name | Type |
------ | ------ |
`name` | string |
`path` | string &#124; RegExp |
`middleware` | Koa.Middleware‹T, U› |
`routeHandler` | Router.IMiddleware‹StateT & T, CustomT & U› |

**Returns:** *Router‹StateT & T, CustomT & U›*

▸ **link**‹**T**, **U**›(`path`: string | RegExp | (string | RegExp‹›)[], `middleware`: Koa.Middleware‹T, U›, `routeHandler`: Router.IMiddleware‹StateT & T, CustomT & U›): *Router‹StateT & T, CustomT & U›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[link](koaoasrouter.md#link)*

Defined in node_modules/@types/koa-router/index.d.ts:278

**Type parameters:**

▪ **T**

▪ **U**

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; RegExp &#124; (string &#124; RegExp‹›)[] |
`middleware` | Koa.Middleware‹T, U› |
`routeHandler` | Router.IMiddleware‹StateT & T, CustomT & U› |

**Returns:** *Router‹StateT & T, CustomT & U›*

___

###  match

▸ **match**(`path`: string, `method`: string): *[IRoutesMatch](../interfaces/koaoasrouter.iroutesmatch.md)*

*Inherited from [KoaOasRouter](koaoasrouter.md).[match](koaoasrouter.md#match)*

Defined in node_modules/@types/koa-router/index.d.ts:524

Match given `path` and return corresponding routes.

**Parameters:**

Name | Type |
------ | ------ |
`path` | string |
`method` | string |

**Returns:** *[IRoutesMatch](../interfaces/koaoasrouter.iroutesmatch.md)*

___

###  middleware

▸ **middleware**(): *Router.IMiddleware‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[middleware](koaoasrouter.md#middleware)*

Defined in node_modules/@types/koa-router/index.d.ts:465

Returns router middleware which dispatches a route matching the request.

**Returns:** *Router.IMiddleware‹StateT, CustomT›*

___

###  options

▸ **options**(`name`: string, `path`: string | RegExp, ...`middleware`: Array‹Router.IMiddleware‹StateT, CustomT››): *Router‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[options](koaoasrouter.md#options)*

Defined in node_modules/@types/koa-router/index.d.ts:383

HTTP options method

**Parameters:**

Name | Type |
------ | ------ |
`name` | string |
`path` | string &#124; RegExp |
`...middleware` | Array‹Router.IMiddleware‹StateT, CustomT›› |

**Returns:** *Router‹StateT, CustomT›*

▸ **options**(`path`: string | RegExp | (string | RegExp‹›)[], ...`middleware`: Array‹Router.IMiddleware‹StateT, CustomT››): *Router‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[options](koaoasrouter.md#options)*

Defined in node_modules/@types/koa-router/index.d.ts:388

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; RegExp &#124; (string &#124; RegExp‹›)[] |
`...middleware` | Array‹Router.IMiddleware‹StateT, CustomT›› |

**Returns:** *Router‹StateT, CustomT›*

▸ **options**‹**T**, **U**›(`name`: string, `path`: string | RegExp, `middleware`: Koa.Middleware‹T, U›, `routeHandler`: Router.IMiddleware‹StateT & T, CustomT & U›): *Router‹StateT & T, CustomT & U›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[options](koaoasrouter.md#options)*

Defined in node_modules/@types/koa-router/index.d.ts:392

**Type parameters:**

▪ **T**

▪ **U**

**Parameters:**

Name | Type |
------ | ------ |
`name` | string |
`path` | string &#124; RegExp |
`middleware` | Koa.Middleware‹T, U› |
`routeHandler` | Router.IMiddleware‹StateT & T, CustomT & U› |

**Returns:** *Router‹StateT & T, CustomT & U›*

▸ **options**‹**T**, **U**›(`path`: string | RegExp | (string | RegExp‹›)[], `middleware`: Koa.Middleware‹T, U›, `routeHandler`: Router.IMiddleware‹StateT & T, CustomT & U›): *Router‹StateT & T, CustomT & U›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[options](koaoasrouter.md#options)*

Defined in node_modules/@types/koa-router/index.d.ts:398

**Type parameters:**

▪ **T**

▪ **U**

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; RegExp &#124; (string &#124; RegExp‹›)[] |
`middleware` | Koa.Middleware‹T, U› |
`routeHandler` | Router.IMiddleware‹StateT & T, CustomT & U› |

**Returns:** *Router‹StateT & T, CustomT & U›*

___

###  param

▸ **param**(`param`: string, `middleware`: [IParamMiddleware](../interfaces/koaoasrouter.iparammiddleware.md)‹StateT, CustomT›): *Router‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[param](koaoasrouter.md#param)*

Defined in node_modules/@types/koa-router/index.d.ts:529

Run middleware for named route parameters. Useful for auto-loading or validation.

**Parameters:**

Name | Type |
------ | ------ |
`param` | string |
`middleware` | [IParamMiddleware](../interfaces/koaoasrouter.iparammiddleware.md)‹StateT, CustomT› |

**Returns:** *Router‹StateT, CustomT›*

___

###  patch

▸ **patch**(`name`: string, `path`: string | RegExp, ...`middleware`: Array‹Router.IMiddleware‹StateT, CustomT››): *Router‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[patch](koaoasrouter.md#patch)*

Defined in node_modules/@types/koa-router/index.d.ts:407

HTTP patch method

**Parameters:**

Name | Type |
------ | ------ |
`name` | string |
`path` | string &#124; RegExp |
`...middleware` | Array‹Router.IMiddleware‹StateT, CustomT›› |

**Returns:** *Router‹StateT, CustomT›*

▸ **patch**(`path`: string | RegExp | (string | RegExp‹›)[], ...`middleware`: Array‹Router.IMiddleware‹StateT, CustomT››): *Router‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[patch](koaoasrouter.md#patch)*

Defined in node_modules/@types/koa-router/index.d.ts:412

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; RegExp &#124; (string &#124; RegExp‹›)[] |
`...middleware` | Array‹Router.IMiddleware‹StateT, CustomT›› |

**Returns:** *Router‹StateT, CustomT›*

▸ **patch**‹**T**, **U**›(`name`: string, `path`: string | RegExp, `middleware`: Koa.Middleware‹T, U›, `routeHandler`: Router.IMiddleware‹StateT & T, CustomT & U›): *Router‹StateT & T, CustomT & U›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[patch](koaoasrouter.md#patch)*

Defined in node_modules/@types/koa-router/index.d.ts:416

**Type parameters:**

▪ **T**

▪ **U**

**Parameters:**

Name | Type |
------ | ------ |
`name` | string |
`path` | string &#124; RegExp |
`middleware` | Koa.Middleware‹T, U› |
`routeHandler` | Router.IMiddleware‹StateT & T, CustomT & U› |

**Returns:** *Router‹StateT & T, CustomT & U›*

▸ **patch**‹**T**, **U**›(`path`: string | RegExp | (string | RegExp‹›)[], `middleware`: Koa.Middleware‹T, U›, `routeHandler`: Router.IMiddleware‹StateT & T, CustomT & U›): *Router‹StateT & T, CustomT & U›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[patch](koaoasrouter.md#patch)*

Defined in node_modules/@types/koa-router/index.d.ts:422

**Type parameters:**

▪ **T**

▪ **U**

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; RegExp &#124; (string &#124; RegExp‹›)[] |
`middleware` | Koa.Middleware‹T, U› |
`routeHandler` | Router.IMiddleware‹StateT & T, CustomT & U› |

**Returns:** *Router‹StateT & T, CustomT & U›*

___

###  post

▸ **post**(`name`: string, `path`: string | RegExp, ...`middleware`: Array‹Router.IMiddleware‹StateT, CustomT››): *Router‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[post](koaoasrouter.md#post)*

Defined in node_modules/@types/koa-router/index.d.ts:215

HTTP post method

**Parameters:**

Name | Type |
------ | ------ |
`name` | string |
`path` | string &#124; RegExp |
`...middleware` | Array‹Router.IMiddleware‹StateT, CustomT›› |

**Returns:** *Router‹StateT, CustomT›*

▸ **post**(`path`: string | RegExp | (string | RegExp‹›)[], ...`middleware`: Array‹Router.IMiddleware‹StateT, CustomT››): *Router‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[post](koaoasrouter.md#post)*

Defined in node_modules/@types/koa-router/index.d.ts:220

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; RegExp &#124; (string &#124; RegExp‹›)[] |
`...middleware` | Array‹Router.IMiddleware‹StateT, CustomT›› |

**Returns:** *Router‹StateT, CustomT›*

▸ **post**‹**T**, **U**›(`name`: string, `path`: string | RegExp, `middleware`: Koa.Middleware‹T, U›, `routeHandler`: Router.IMiddleware‹StateT & T, CustomT & U›): *Router‹StateT & T, CustomT & U›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[post](koaoasrouter.md#post)*

Defined in node_modules/@types/koa-router/index.d.ts:224

**Type parameters:**

▪ **T**

▪ **U**

**Parameters:**

Name | Type |
------ | ------ |
`name` | string |
`path` | string &#124; RegExp |
`middleware` | Koa.Middleware‹T, U› |
`routeHandler` | Router.IMiddleware‹StateT & T, CustomT & U› |

**Returns:** *Router‹StateT & T, CustomT & U›*

▸ **post**‹**T**, **U**›(`path`: string | RegExp | (string | RegExp‹›)[], `middleware`: Koa.Middleware‹T, U›, `routeHandler`: Router.IMiddleware‹StateT & T, CustomT & U›): *Router‹StateT & T, CustomT & U›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[post](koaoasrouter.md#post)*

Defined in node_modules/@types/koa-router/index.d.ts:230

**Type parameters:**

▪ **T**

▪ **U**

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; RegExp &#124; (string &#124; RegExp‹›)[] |
`middleware` | Koa.Middleware‹T, U› |
`routeHandler` | Router.IMiddleware‹StateT & T, CustomT & U› |

**Returns:** *Router‹StateT & T, CustomT & U›*

___

###  prefix

▸ **prefix**(`prefix`: string): *Router‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[prefix](koaoasrouter.md#prefix)*

Defined in node_modules/@types/koa-router/index.d.ts:455

Set the path prefix for a Router instance that was already initialized.

**Parameters:**

Name | Type |
------ | ------ |
`prefix` | string |

**Returns:** *Router‹StateT, CustomT›*

___

###  put

▸ **put**(`name`: string, `path`: string | RegExp, ...`middleware`: Array‹Router.IMiddleware‹StateT, CustomT››): *Router‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[put](koaoasrouter.md#put)*

Defined in node_modules/@types/koa-router/index.d.ts:239

HTTP put method

**Parameters:**

Name | Type |
------ | ------ |
`name` | string |
`path` | string &#124; RegExp |
`...middleware` | Array‹Router.IMiddleware‹StateT, CustomT›› |

**Returns:** *Router‹StateT, CustomT›*

▸ **put**(`path`: string | RegExp | (string | RegExp‹›)[], ...`middleware`: Array‹Router.IMiddleware‹StateT, CustomT››): *Router‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[put](koaoasrouter.md#put)*

Defined in node_modules/@types/koa-router/index.d.ts:244

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; RegExp &#124; (string &#124; RegExp‹›)[] |
`...middleware` | Array‹Router.IMiddleware‹StateT, CustomT›› |

**Returns:** *Router‹StateT, CustomT›*

▸ **put**‹**T**, **U**›(`name`: string, `path`: string | RegExp, `middleware`: Koa.Middleware‹T, U›, `routeHandler`: Router.IMiddleware‹StateT & T, CustomT & U›): *Router‹StateT & T, CustomT & U›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[put](koaoasrouter.md#put)*

Defined in node_modules/@types/koa-router/index.d.ts:248

**Type parameters:**

▪ **T**

▪ **U**

**Parameters:**

Name | Type |
------ | ------ |
`name` | string |
`path` | string &#124; RegExp |
`middleware` | Koa.Middleware‹T, U› |
`routeHandler` | Router.IMiddleware‹StateT & T, CustomT & U› |

**Returns:** *Router‹StateT & T, CustomT & U›*

▸ **put**‹**T**, **U**›(`path`: string | RegExp | (string | RegExp‹›)[], `middleware`: Koa.Middleware‹T, U›, `routeHandler`: Router.IMiddleware‹StateT & T, CustomT & U›): *Router‹StateT & T, CustomT & U›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[put](koaoasrouter.md#put)*

Defined in node_modules/@types/koa-router/index.d.ts:254

**Type parameters:**

▪ **T**

▪ **U**

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; RegExp &#124; (string &#124; RegExp‹›)[] |
`middleware` | Koa.Middleware‹T, U› |
`routeHandler` | Router.IMiddleware‹StateT & T, CustomT & U› |

**Returns:** *Router‹StateT & T, CustomT & U›*

___

###  redirect

▸ **redirect**(`source`: string, `destination`: string, `code?`: undefined | number): *Router‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[redirect](koaoasrouter.md#redirect)*

Defined in node_modules/@types/koa-router/index.d.ts:481

Redirect `source` to `destination` URL with optional 30x status `code`.

Both `source` and `destination` can be route names.

**Parameters:**

Name | Type |
------ | ------ |
`source` | string |
`destination` | string |
`code?` | undefined &#124; number |

**Returns:** *Router‹StateT, CustomT›*

___

###  register

▸ **register**(`path`: string | RegExp, `methods`: string[], `middleware`: Router.IMiddleware‹StateT, CustomT› | Array‹Router.IMiddleware‹StateT, CustomT››, `opts?`: Router.ILayerOptions): *[Layer](koaoasrouter.layer.md)*

*Inherited from [KoaOasRouter](koaoasrouter.md).[register](koaoasrouter.md#register)*

Defined in node_modules/@types/koa-router/index.d.ts:486

Create and register a route.

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; RegExp |
`methods` | string[] |
`middleware` | Router.IMiddleware‹StateT, CustomT› &#124; Array‹Router.IMiddleware‹StateT, CustomT›› |
`opts?` | Router.ILayerOptions |

**Returns:** *[Layer](koaoasrouter.layer.md)*

___

###  route

▸ **route**(`name`: string): *[Layer](koaoasrouter.layer.md)*

*Inherited from [KoaOasRouter](koaoasrouter.md).[route](koaoasrouter.md#route)*

Defined in node_modules/@types/koa-router/index.d.ts:496

Lookup route with given `name`.

**Parameters:**

Name | Type |
------ | ------ |
`name` | string |

**Returns:** *[Layer](koaoasrouter.layer.md)*

▸ **route**(`name`: string): *boolean*

*Inherited from [KoaOasRouter](koaoasrouter.md).[route](koaoasrouter.md#route)*

Defined in node_modules/@types/koa-router/index.d.ts:497

**Parameters:**

Name | Type |
------ | ------ |
`name` | string |

**Returns:** *boolean*

___

###  routes

▸ **routes**(): *Router.IMiddleware‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[routes](koaoasrouter.md#routes)*

Defined in node_modules/@types/koa-router/index.d.ts:460

Returns router middleware which dispatches a route matching the request.

**Returns:** *Router.IMiddleware‹StateT, CustomT›*

___

###  unlink

▸ **unlink**(`name`: string, `path`: string | RegExp, ...`middleware`: Array‹Router.IMiddleware‹StateT, CustomT››): *Router‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[unlink](koaoasrouter.md#unlink)*

Defined in node_modules/@types/koa-router/index.d.ts:287

HTTP unlink method

**Parameters:**

Name | Type |
------ | ------ |
`name` | string |
`path` | string &#124; RegExp |
`...middleware` | Array‹Router.IMiddleware‹StateT, CustomT›› |

**Returns:** *Router‹StateT, CustomT›*

▸ **unlink**(`path`: string | RegExp | (string | RegExp‹›)[], ...`middleware`: Array‹Router.IMiddleware‹StateT, CustomT››): *Router‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[unlink](koaoasrouter.md#unlink)*

Defined in node_modules/@types/koa-router/index.d.ts:292

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; RegExp &#124; (string &#124; RegExp‹›)[] |
`...middleware` | Array‹Router.IMiddleware‹StateT, CustomT›› |

**Returns:** *Router‹StateT, CustomT›*

▸ **unlink**‹**T**, **U**›(`name`: string, `path`: string | RegExp, `middleware`: Koa.Middleware‹T, U›, `routeHandler`: Router.IMiddleware‹StateT & T, CustomT & U›): *Router‹StateT & T, CustomT & U›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[unlink](koaoasrouter.md#unlink)*

Defined in node_modules/@types/koa-router/index.d.ts:296

**Type parameters:**

▪ **T**

▪ **U**

**Parameters:**

Name | Type |
------ | ------ |
`name` | string |
`path` | string &#124; RegExp |
`middleware` | Koa.Middleware‹T, U› |
`routeHandler` | Router.IMiddleware‹StateT & T, CustomT & U› |

**Returns:** *Router‹StateT & T, CustomT & U›*

▸ **unlink**‹**T**, **U**›(`path`: string | RegExp | (string | RegExp‹›)[], `middleware`: Koa.Middleware‹T, U›, `routeHandler`: Router.IMiddleware‹StateT & T, CustomT & U›): *Router‹StateT & T, CustomT & U›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[unlink](koaoasrouter.md#unlink)*

Defined in node_modules/@types/koa-router/index.d.ts:302

**Type parameters:**

▪ **T**

▪ **U**

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; RegExp &#124; (string &#124; RegExp‹›)[] |
`middleware` | Koa.Middleware‹T, U› |
`routeHandler` | Router.IMiddleware‹StateT & T, CustomT & U› |

**Returns:** *Router‹StateT & T, CustomT & U›*

___

###  url

▸ **url**(`name`: string, `params`: any, `options?`: Router.IUrlOptionsQuery): *string*

*Inherited from [KoaOasRouter](koaoasrouter.md).[url](koaoasrouter.md#url)*

Defined in node_modules/@types/koa-router/index.d.ts:518

Generate URL for route. Takes either map of named `params` or series of
arguments (for regular expression routes)

router = new Router();
router.get('user', "/users/:id", ...

router.url('user', { id: 3 });
// => "/users/3"

Query can be generated from third argument:

router.url('user', { id: 3 }, { query: { limit: 1 } });
// => "/users/3?limit=1"

router.url('user', { id: 3 }, { query: "limit=1" });
// => "/users/3?limit=1"

**Parameters:**

Name | Type |
------ | ------ |
`name` | string |
`params` | any |
`options?` | Router.IUrlOptionsQuery |

**Returns:** *string*

▸ **url**(`name`: string, `params`: any, `options?`: Router.IUrlOptionsQuery): *Error*

*Inherited from [KoaOasRouter](koaoasrouter.md).[url](koaoasrouter.md#url)*

Defined in node_modules/@types/koa-router/index.d.ts:519

**Parameters:**

Name | Type |
------ | ------ |
`name` | string |
`params` | any |
`options?` | Router.IUrlOptionsQuery |

**Returns:** *Error*

___

###  use

▸ **use**(...`middleware`: Array‹Router.IMiddleware‹StateT, CustomT››): *Router‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[use](koaoasrouter.md#use)*

Defined in node_modules/@types/koa-router/index.d.ts:182

Use given middleware.

Middleware run in the order they are defined by `.use()`. They are invoked
sequentially, requests start at the first middleware and work their way
"down" the middleware stack.

**Parameters:**

Name | Type |
------ | ------ |
`...middleware` | Array‹Router.IMiddleware‹StateT, CustomT›› |

**Returns:** *Router‹StateT, CustomT›*

▸ **use**(`path`: string | string[] | RegExp, ...`middleware`: Array‹Router.IMiddleware‹StateT, CustomT››): *Router‹StateT, CustomT›*

*Inherited from [KoaOasRouter](koaoasrouter.md).[use](koaoasrouter.md#use)*

Defined in node_modules/@types/koa-router/index.d.ts:183

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; string[] &#124; RegExp |
`...middleware` | Array‹Router.IMiddleware‹StateT, CustomT›› |

**Returns:** *Router‹StateT, CustomT›*

___

### `Static` url

▸ **url**(`path`: string | RegExp, `params`: Object): *string*

*Inherited from [KoaOasRouter](koaoasrouter.md).[url](koaoasrouter.md#url)*

Defined in node_modules/@types/koa-router/index.d.ts:534

Generate URL from url pattern and given `params`.

**Parameters:**

Name | Type |
------ | ------ |
`path` | string &#124; RegExp |
`params` | Object |

**Returns:** *string*
