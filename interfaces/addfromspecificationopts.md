[koa-oas-router](../README.md) › [AddFromSpecificationOpts](addfromspecificationopts.md)

# Interface: AddFromSpecificationOpts

Options for adding the routes from a oas specification.

**`export`** 

**`interface`** AddFromSpecificationOpts

**`property`** {string} [controllerBasePath = '../controller'] The base path in which the controllers can be found.

**`property`** {boolean} [validateSpecification = true] Specifies if the oas-validator should be used.

**`property`** {boolean} [provideStubs = true] Specifies if stubs should be provided.

**`property`** {mapControllerBy} [mapControllerBy = 'TAG'] Specifies how to map the controller.

**`property`** {boolean} [fallbackControllerToIndex = true] Should the index module (index.ts or index.js) be used as fallback?

## Hierarchy

* **AddFromSpecificationOpts**

## Index

### Properties

* [controllerBasePath](addfromspecificationopts.md#optional-controllerbasepath)
* [fallbackControllerFunctionToPath](addfromspecificationopts.md#optional-fallbackcontrollerfunctiontopath)
* [fallbackControllerToIndex](addfromspecificationopts.md#optional-fallbackcontrollertoindex)
* [mapControllerBy](addfromspecificationopts.md#optional-mapcontrollerby)
* [provideStubs](addfromspecificationopts.md#optional-providestubs)
* [validateSpecification](addfromspecificationopts.md#optional-validatespecification)

## Properties

### `Optional` controllerBasePath

• **controllerBasePath**? : *undefined | string*

*Defined in [src/index.ts:253](https://github.com/matzehecht/koa-oas-router/blob/32d5b0a/src/index.ts#L253)*

The base path in which the controllers can be found.
It is relative to your project root.

**`default`** '../controller'

___

### `Optional` fallbackControllerFunctionToPath

• **fallbackControllerFunctionToPath**? : *undefined | false | true*

*Defined in [src/index.ts:288](https://github.com/matzehecht/koa-oas-router/blob/32d5b0a/src/index.ts#L288)*

Should the controller function name fallback to method + path (method in lower and path in PascalCase)?

**`default`** true

___

### `Optional` fallbackControllerToIndex

• **fallbackControllerToIndex**? : *undefined | false | true*

*Defined in [src/index.ts:281](https://github.com/matzehecht/koa-oas-router/blob/32d5b0a/src/index.ts#L281)*

Should the index module (index.ts or index.js) be used as fallback?

**`default`** true

___

### `Optional` mapControllerBy

• **mapControllerBy**? : *[mapControllerBy](addfromspecificationopts.md#optional-mapcontrollerby)*

*Defined in [src/index.ts:274](https://github.com/matzehecht/koa-oas-router/blob/32d5b0a/src/index.ts#L274)*

Specifies how to map the controller

**`default`** 'TAG'

___

### `Optional` provideStubs

• **provideStubs**? : *undefined | false | true*

*Defined in [src/index.ts:267](https://github.com/matzehecht/koa-oas-router/blob/32d5b0a/src/index.ts#L267)*

Specifies if stubs should be provided.

**`default`** true

___

### `Optional` validateSpecification

• **validateSpecification**? : *undefined | false | true*

*Defined in [src/index.ts:260](https://github.com/matzehecht/koa-oas-router/blob/32d5b0a/src/index.ts#L260)*

Specifies if the oas-validator should be used.

**`default`** true
