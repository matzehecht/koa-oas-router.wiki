[koa-oas-router](../README.md) › [KoaOasRouter](../classes/koaoasrouter.md) › [IRouterParamContext](koaoasrouter.irouterparamcontext.md)

# Interface: IRouterParamContext ‹**StateT, CustomT**›

## Type parameters

▪ **StateT**

▪ **CustomT**

## Hierarchy

* **IRouterParamContext**

## Index

### Properties

* [_matchedRoute](koaoasrouter.irouterparamcontext.md#_matchedroute)
* [_matchedRouteName](koaoasrouter.irouterparamcontext.md#_matchedroutename)
* [params](koaoasrouter.irouterparamcontext.md#params)
* [router](koaoasrouter.irouterparamcontext.md#router)

## Properties

###  _matchedRoute

• **_matchedRoute**: *string | RegExp | undefined*

Defined in node_modules/@types/koa-router/index.d.ts:59

Matched route

___

###  _matchedRouteName

• **_matchedRouteName**: *string | undefined*

Defined in node_modules/@types/koa-router/index.d.ts:60

___

###  params

• **params**: *any*

Defined in node_modules/@types/koa-router/index.d.ts:51

url params

___

###  router

• **router**: *Router‹StateT, CustomT›*

Defined in node_modules/@types/koa-router/index.d.ts:55

the router instance
