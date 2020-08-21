[koa-oas-router](../README.md) › [KoaOasRouter](../classes/koaoasrouter.md) › [IRouterContext](koaoasrouter.iroutercontext.md)

# Interface: IRouterContext ‹**StateT, CustomT**›

## Type parameters

▪ **StateT**

▪ **CustomT**

## Hierarchy

* **IRouterContext**

## Index

### Properties

* [URL](koaoasrouter.iroutercontext.md#url)
* [_matchedRoute](koaoasrouter.iroutercontext.md#_matchedroute)
* [_matchedRouteName](koaoasrouter.iroutercontext.md#_matchedroutename)
* [accept](koaoasrouter.iroutercontext.md#accept)
* [app](koaoasrouter.iroutercontext.md#app)
* [assert](koaoasrouter.iroutercontext.md#assert)
* [body](koaoasrouter.iroutercontext.md#body)
* [cookies](koaoasrouter.iroutercontext.md#cookies)
* [etag](koaoasrouter.iroutercontext.md#etag)
* [fresh](koaoasrouter.iroutercontext.md#fresh)
* [header](koaoasrouter.iroutercontext.md#header)
* [headerSent](koaoasrouter.iroutercontext.md#headersent)
* [headers](koaoasrouter.iroutercontext.md#headers)
* [host](koaoasrouter.iroutercontext.md#host)
* [hostname](koaoasrouter.iroutercontext.md#hostname)
* [href](koaoasrouter.iroutercontext.md#href)
* [idempotent](koaoasrouter.iroutercontext.md#idempotent)
* [ip](koaoasrouter.iroutercontext.md#ip)
* [ips](koaoasrouter.iroutercontext.md#ips)
* [lastModified](koaoasrouter.iroutercontext.md#lastmodified)
* [length](koaoasrouter.iroutercontext.md#length)
* [message](koaoasrouter.iroutercontext.md#message)
* [method](koaoasrouter.iroutercontext.md#method)
* [origin](koaoasrouter.iroutercontext.md#origin)
* [originalUrl](koaoasrouter.iroutercontext.md#originalurl)
* [params](koaoasrouter.iroutercontext.md#params)
* [path](koaoasrouter.iroutercontext.md#path)
* [protocol](koaoasrouter.iroutercontext.md#protocol)
* [query](koaoasrouter.iroutercontext.md#query)
* [querystring](koaoasrouter.iroutercontext.md#querystring)
* [req](koaoasrouter.iroutercontext.md#req)
* [request](koaoasrouter.iroutercontext.md#request)
* [res](koaoasrouter.iroutercontext.md#res)
* [respond](koaoasrouter.iroutercontext.md#optional-respond)
* [response](koaoasrouter.iroutercontext.md#response)
* [router](koaoasrouter.iroutercontext.md#router)
* [search](koaoasrouter.iroutercontext.md#search)
* [secure](koaoasrouter.iroutercontext.md#secure)
* [socket](koaoasrouter.iroutercontext.md#socket)
* [stale](koaoasrouter.iroutercontext.md#stale)
* [state](koaoasrouter.iroutercontext.md#state)
* [status](koaoasrouter.iroutercontext.md#status)
* [subdomains](koaoasrouter.iroutercontext.md#subdomains)
* [type](koaoasrouter.iroutercontext.md#type)
* [url](koaoasrouter.iroutercontext.md#url)
* [writable](koaoasrouter.iroutercontext.md#writable)

### Methods

* [accepts](koaoasrouter.iroutercontext.md#accepts)
* [acceptsCharsets](koaoasrouter.iroutercontext.md#acceptscharsets)
* [acceptsEncodings](koaoasrouter.iroutercontext.md#acceptsencodings)
* [acceptsLanguages](koaoasrouter.iroutercontext.md#acceptslanguages)
* [append](koaoasrouter.iroutercontext.md#append)
* [attachment](koaoasrouter.iroutercontext.md#attachment)
* [flushHeaders](koaoasrouter.iroutercontext.md#flushheaders)
* [get](koaoasrouter.iroutercontext.md#get)
* [inspect](koaoasrouter.iroutercontext.md#inspect)
* [is](koaoasrouter.iroutercontext.md#is)
* [onerror](koaoasrouter.iroutercontext.md#onerror)
* [redirect](koaoasrouter.iroutercontext.md#redirect)
* [remove](koaoasrouter.iroutercontext.md#remove)
* [set](koaoasrouter.iroutercontext.md#set)
* [throw](koaoasrouter.iroutercontext.md#throw)
* [toJSON](koaoasrouter.iroutercontext.md#tojson)
* [vary](koaoasrouter.iroutercontext.md#vary)

## Properties

###  URL

• **URL**: *URL*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[URL](koaoasrouter.iroutercontext.md#url)*

Defined in node_modules/@types/koa/index.d.ts:108

Get WHATWG parsed URL object.

___

###  _matchedRoute

• **_matchedRoute**: *string | RegExp | undefined*

*Inherited from [IRouterParamContext](koaoasrouter.irouterparamcontext.md).[_matchedRoute](koaoasrouter.irouterparamcontext.md#_matchedroute)*

Defined in node_modules/@types/koa-router/index.d.ts:59

Matched route

___

###  _matchedRouteName

• **_matchedRouteName**: *string | undefined*

*Inherited from [IRouterParamContext](koaoasrouter.irouterparamcontext.md).[_matchedRouteName](koaoasrouter.irouterparamcontext.md#_matchedroutename)*

Defined in node_modules/@types/koa-router/index.d.ts:60

___

###  accept

• **accept**: *Accepts*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[accept](koaoasrouter.iroutercontext.md#accept)*

Defined in node_modules/@types/koa/index.d.ts:730

___

###  app

• **app**: *Application*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[app](koaoasrouter.iroutercontext.md#app)*

Defined in node_modules/@types/koa/index.d.ts:723

___

###  assert

• **assert**: *typeof httpAssert*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[assert](koaoasrouter.iroutercontext.md#assert)*

Defined in node_modules/@types/koa/index.d.ts:677

Similar to .throw(), adds assertion.

   this.assert(this.user, 401, 'Please login!');

See: https://github.com/jshttp/http-assert

___

###  body

• **body**: *any*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[body](koaoasrouter.iroutercontext.md#body)*

Defined in node_modules/@types/koa/index.d.ts:316

Get/Set response body.

___

###  cookies

• **cookies**: *Cookies*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[cookies](koaoasrouter.iroutercontext.md#cookies)*

Defined in node_modules/@types/koa/index.d.ts:729

___

###  etag

• **etag**: *string*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[etag](koaoasrouter.iroutercontext.md#etag)*

Defined in node_modules/@types/koa/index.d.ts:393

Get/Set the ETag of a response.
This will normalize the quotes if necessary.

    this.response.etag = 'md5hashsum';
    this.response.etag = '"md5hashsum"';
    this.response.etag = 'W/"123456789"';

**`param`** 

**`api`** public

___

###  fresh

• **fresh**: *boolean*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[fresh](koaoasrouter.iroutercontext.md#fresh)*

Defined in node_modules/@types/koa/index.d.ts:115

Check if the request is fresh, aka
Last-Modified and/or the ETag
still match.

___

###  header

• **header**: *any*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[header](koaoasrouter.iroutercontext.md#header)*

Defined in node_modules/@types/koa/index.d.ts:38

Return request header.

___

###  headerSent

• **headerSent**: *boolean*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[headerSent](koaoasrouter.iroutercontext.md#headersent)*

Defined in node_modules/@types/koa/index.d.ts:327

Check if a header has been written to the socket.

___

###  headers

• **headers**: *any*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[headers](koaoasrouter.iroutercontext.md#headers)*

Defined in node_modules/@types/koa/index.d.ts:43

Return request header, alias as request.header

___

###  host

• **host**: *string*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[host](koaoasrouter.iroutercontext.md#host)*

Defined in node_modules/@types/koa/index.d.ts:96

Parse the "Host" header field host
and support X-Forwarded-Host when a
proxy is enabled.

___

###  hostname

• **hostname**: *string*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[hostname](koaoasrouter.iroutercontext.md#hostname)*

Defined in node_modules/@types/koa/index.d.ts:103

Parse the "Host" header field hostname
and support X-Forwarded-Host when a
proxy is enabled.

___

###  href

• **href**: *string*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[href](koaoasrouter.iroutercontext.md#href)*

Defined in node_modules/@types/koa/index.d.ts:58

Get full request URL.

___

###  idempotent

• **idempotent**: *boolean*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[idempotent](koaoasrouter.iroutercontext.md#idempotent)*

Defined in node_modules/@types/koa/index.d.ts:127

Check if the request is idempotent.

___

###  ip

• **ip**: *string*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[ip](koaoasrouter.iroutercontext.md#ip)*

Defined in node_modules/@types/koa/index.d.ts:154

Request remote address. Supports X-Forwarded-For when app.proxy is true.

___

###  ips

• **ips**: *string[]*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[ips](koaoasrouter.iroutercontext.md#ips)*

Defined in node_modules/@types/koa/index.d.ts:164

When `app.proxy` is `true`, parse
the "X-Forwarded-For" ip address list.

For example if the value were "client, proxy1, proxy2"
you would receive the array `["client", "proxy1", "proxy2"]`
where "proxy2" is the furthest down-stream.

___

###  lastModified

• **lastModified**: *Date*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[lastModified](koaoasrouter.iroutercontext.md#lastmodified)*

Defined in node_modules/@types/koa/index.d.ts:380

Get the Last-Modified date in Date form, if it exists.
Set the Last-Modified date using a string or a Date.

    this.response.lastModified = new Date();
    this.response.lastModified = '2013-09-13';

___

###  length

• **length**: *number*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[length](koaoasrouter.iroutercontext.md#length)*

Defined in node_modules/@types/koa/index.d.ts:322

Return parsed response Content-Length when present.
Set Content-Length field to `n`.

___

###  message

• **message**: *string*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[message](koaoasrouter.iroutercontext.md#message)*

Defined in node_modules/@types/koa/index.d.ts:311

Get response status message

___

###  method

• **method**: *string*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[method](koaoasrouter.iroutercontext.md#method)*

Defined in node_modules/@types/koa/index.d.ts:63

Get/Set request method.

___

###  origin

• **origin**: *string*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[origin](koaoasrouter.iroutercontext.md#origin)*

Defined in node_modules/@types/koa/index.d.ts:53

Get origin of URL.

___

###  originalUrl

• **originalUrl**: *string*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[originalUrl](koaoasrouter.iroutercontext.md#originalurl)*

Defined in node_modules/@types/koa/index.d.ts:728

___

###  params

• **params**: *any*

*Inherited from [IRouterParamContext](koaoasrouter.irouterparamcontext.md).[params](koaoasrouter.irouterparamcontext.md#params)*

Defined in node_modules/@types/koa-router/index.d.ts:51

url params

___

###  path

• **path**: *string*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[path](koaoasrouter.iroutercontext.md#path)*

Defined in node_modules/@types/koa/index.d.ts:69

Get request pathname.
Set pathname, retaining the query-string when present.

___

###  protocol

• **protocol**: *string*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[protocol](koaoasrouter.iroutercontext.md#protocol)*

Defined in node_modules/@types/koa/index.d.ts:142

Return the protocol string "http" or "https"
when requested with TLS. When the proxy setting
is enabled the "X-Forwarded-Proto" header
field will be trusted. If you're running behind
a reverse proxy that supplies https for you this
may be enabled.

___

###  query

• **query**: *any*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[query](koaoasrouter.iroutercontext.md#query)*

Defined in node_modules/@types/koa/index.d.ts:75

Get parsed query-string.
Set query-string as an object.

___

###  querystring

• **querystring**: *string*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[querystring](koaoasrouter.iroutercontext.md#querystring)*

Defined in node_modules/@types/koa/index.d.ts:80

Get/Set query string.

___

###  req

• **req**: *IncomingMessage*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[req](koaoasrouter.iroutercontext.md#req)*

Defined in node_modules/@types/koa/index.d.ts:726

___

###  request

• **request**: *Request*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[request](koaoasrouter.iroutercontext.md#request)*

Defined in node_modules/@types/koa/index.d.ts:724

___

###  res

• **res**: *ServerResponse*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[res](koaoasrouter.iroutercontext.md#res)*

Defined in node_modules/@types/koa/index.d.ts:727

___

### `Optional` respond

• **respond**? : *undefined | false | true*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[respond](koaoasrouter.iroutercontext.md#optional-respond)*

Defined in node_modules/@types/koa/index.d.ts:734

To bypass Koa's built-in response handling, you may explicitly set `ctx.respond = false;`

___

###  response

• **response**: *Response*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[response](koaoasrouter.iroutercontext.md#response)*

Defined in node_modules/@types/koa/index.d.ts:725

___

###  router

• **router**: *Router‹StateT, CustomT›*

*Inherited from [IRouterParamContext](koaoasrouter.irouterparamcontext.md).[router](koaoasrouter.irouterparamcontext.md#router)*

Defined in node_modules/@types/koa-router/index.d.ts:55

the router instance

___

###  search

• **search**: *string*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[search](koaoasrouter.iroutercontext.md#search)*

Defined in node_modules/@types/koa/index.d.ts:89

Get the search string. Same as the querystring
except it includes the leading ?.

Set the search string. Same as
response.querystring= but included for ubiquity.

___

###  secure

• **secure**: *boolean*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[secure](koaoasrouter.iroutercontext.md#secure)*

Defined in node_modules/@types/koa/index.d.ts:149

Short-hand for:

   this.protocol == 'https'

___

###  socket

• **socket**: *Socket*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[socket](koaoasrouter.iroutercontext.md#socket)*

Defined in node_modules/@types/koa/index.d.ts:132

Return the request socket.

___

###  stale

• **stale**: *boolean*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[stale](koaoasrouter.iroutercontext.md#stale)*

Defined in node_modules/@types/koa/index.d.ts:122

Check if the request is stale, aka
"Last-Modified" and / or the "ETag" for the
resource has changed.

___

###  state

• **state**: *StateT*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[state](koaoasrouter.iroutercontext.md#state)*

Defined in node_modules/@types/koa/index.d.ts:741

___

###  status

• **status**: *number*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[status](koaoasrouter.iroutercontext.md#status)*

Defined in node_modules/@types/koa/index.d.ts:306

Get/Set response status code.

___

###  subdomains

• **subdomains**: *string[]*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[subdomains](koaoasrouter.iroutercontext.md#subdomains)*

Defined in node_modules/@types/koa/index.d.ts:178

Return subdomains as an array.

Subdomains are the dot-separated parts of the host before the main domain
of the app. By default, the domain of the app is assumed to be the last two
parts of the host. This can be changed by setting `app.subdomainOffset`.

For example, if the domain is "tobi.ferrets.example.com":
If `app.subdomainOffset` is not set, this.subdomains is
`["ferrets", "tobi"]`.
If `app.subdomainOffset` is 3, this.subdomains is `["tobi"]`.

___

###  type

• **type**: *string*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[type](koaoasrouter.iroutercontext.md#type)*

Defined in node_modules/@types/koa/index.d.ts:371

Return the response mime type void of
parameters such as "charset".

Set Content-Type response header with `type` through `mime.lookup()`
when it does not contain a charset.

Examples:

    this.type = '.html';
    this.type = 'html';
    this.type = 'json';
    this.type = 'application/json';
    this.type = 'png';

___

###  url

• **url**: *string*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[url](koaoasrouter.iroutercontext.md#url)*

Defined in node_modules/@types/koa/index.d.ts:48

Get/Set request URL.

___

###  writable

• **writable**: *boolean*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[writable](koaoasrouter.iroutercontext.md#writable)*

Defined in node_modules/@types/koa/index.d.ts:431

Checks if the request is writable.
Tests for the existence of the socket
as node sometimes does not set it.

## Methods

###  accepts

▸ **accepts**(): *string[] | boolean*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[accepts](koaoasrouter.iroutercontext.md#accepts)*

Defined in node_modules/@types/koa/index.d.ts:216

Check if the given `type(s)` is acceptable, returning
the best match when true, otherwise `undefined`, in which
case you should respond with 406 "Not Acceptable".

The `type` value may be a single mime type string
such as "application/json", the extension name
such as "json" or an array `["json", "html", "text/plain"]`. When a list
or array is given the _best_ match, if any is returned.

Examples:

    // Accept: text/html
    this.accepts('html');
    // => "html"

    // Accept: text/*, application/json
    this.accepts('html');
    // => "html"
    this.accepts('text/html');
    // => "text/html"
    this.accepts('json', 'text');
    // => "json"
    this.accepts('application/json');
    // => "application/json"

    // Accept: text/*, application/json
    this.accepts('image/png');
    this.accepts('png');
    // => undefined

    // Accept: text/*;q=.5, application/json
    this.accepts(['html', 'json']);
    this.accepts('html', 'json');
    // => "json"

**Returns:** *string[] | boolean*

▸ **accepts**(...`types`: string[]): *string | boolean*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[accepts](koaoasrouter.iroutercontext.md#accepts)*

Defined in node_modules/@types/koa/index.d.ts:217

**Parameters:**

Name | Type |
------ | ------ |
`...types` | string[] |

**Returns:** *string | boolean*

▸ **accepts**(`types`: string[]): *string | boolean*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[accepts](koaoasrouter.iroutercontext.md#accepts)*

Defined in node_modules/@types/koa/index.d.ts:218

**Parameters:**

Name | Type |
------ | ------ |
`types` | string[] |

**Returns:** *string | boolean*

___

###  acceptsCharsets

▸ **acceptsCharsets**(): *string[] | boolean*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[acceptsCharsets](koaoasrouter.iroutercontext.md#acceptscharsets)*

Defined in node_modules/@types/koa/index.d.ts:240

Return accepted charsets or best fit based on `charsets`.

Given `Accept-Charset: utf-8, iso-8859-1;q=0.2, utf-7;q=0.5`
an array sorted by quality is returned:

    ['utf-8', 'utf-7', 'iso-8859-1']

**Returns:** *string[] | boolean*

▸ **acceptsCharsets**(...`charsets`: string[]): *string | boolean*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[acceptsCharsets](koaoasrouter.iroutercontext.md#acceptscharsets)*

Defined in node_modules/@types/koa/index.d.ts:241

**Parameters:**

Name | Type |
------ | ------ |
`...charsets` | string[] |

**Returns:** *string | boolean*

▸ **acceptsCharsets**(`charsets`: string[]): *string | boolean*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[acceptsCharsets](koaoasrouter.iroutercontext.md#acceptscharsets)*

Defined in node_modules/@types/koa/index.d.ts:242

**Parameters:**

Name | Type |
------ | ------ |
`charsets` | string[] |

**Returns:** *string | boolean*

___

###  acceptsEncodings

▸ **acceptsEncodings**(): *string[] | boolean*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[acceptsEncodings](koaoasrouter.iroutercontext.md#acceptsencodings)*

Defined in node_modules/@types/koa/index.d.ts:228

Return accepted encodings or best fit based on `encodings`.

Given `Accept-Encoding: gzip, deflate`
an array sorted by quality is returned:

    ['gzip', 'deflate']

**Returns:** *string[] | boolean*

▸ **acceptsEncodings**(...`encodings`: string[]): *string | boolean*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[acceptsEncodings](koaoasrouter.iroutercontext.md#acceptsencodings)*

Defined in node_modules/@types/koa/index.d.ts:229

**Parameters:**

Name | Type |
------ | ------ |
`...encodings` | string[] |

**Returns:** *string | boolean*

▸ **acceptsEncodings**(`encodings`: string[]): *string | boolean*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[acceptsEncodings](koaoasrouter.iroutercontext.md#acceptsencodings)*

Defined in node_modules/@types/koa/index.d.ts:230

**Parameters:**

Name | Type |
------ | ------ |
`encodings` | string[] |

**Returns:** *string | boolean*

___

###  acceptsLanguages

▸ **acceptsLanguages**(): *string[] | boolean*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[acceptsLanguages](koaoasrouter.iroutercontext.md#acceptslanguages)*

Defined in node_modules/@types/koa/index.d.ts:252

Return accepted languages or best fit based on `langs`.

Given `Accept-Language: en;q=0.8, es, pt`
an array sorted by quality is returned:

    ['es', 'pt', 'en']

**Returns:** *string[] | boolean*

▸ **acceptsLanguages**(...`langs`: string[]): *string | boolean*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[acceptsLanguages](koaoasrouter.iroutercontext.md#acceptslanguages)*

Defined in node_modules/@types/koa/index.d.ts:253

**Parameters:**

Name | Type |
------ | ------ |
`...langs` | string[] |

**Returns:** *string | boolean*

▸ **acceptsLanguages**(`langs`: string[]): *string | boolean*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[acceptsLanguages](koaoasrouter.iroutercontext.md#acceptslanguages)*

Defined in node_modules/@types/koa/index.d.ts:254

**Parameters:**

Name | Type |
------ | ------ |
`langs` | string[] |

**Returns:** *string | boolean*

___

###  append

▸ **append**(`field`: string, `val`: string | string[]): *void*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[append](koaoasrouter.iroutercontext.md#append)*

Defined in node_modules/@types/koa/index.d.ts:419

Append additional header `field` with value `val`.

Examples:

```
this.append('Link', ['<http://localhost/>', '<http://localhost:3000/>']);
this.append('Set-Cookie', 'foo=bar; Path=/; HttpOnly');
this.append('Warning', '199 Miscellaneous warning');
```

**Parameters:**

Name | Type |
------ | ------ |
`field` | string |
`val` | string &#124; string[] |

**Returns:** *void*

___

###  attachment

▸ **attachment**(`filename?`: undefined | string, `options?`: contentDisposition.Options): *void*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[attachment](koaoasrouter.iroutercontext.md#attachment)*

Defined in node_modules/@types/koa/index.d.ts:354

Set Content-Disposition to "attachment" to signal the client to prompt for download.
Optionally specify the filename of the download and some options.

**Parameters:**

Name | Type |
------ | ------ |
`filename?` | undefined &#124; string |
`options?` | contentDisposition.Options |

**Returns:** *void*

___

###  flushHeaders

▸ **flushHeaders**(): *void*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[flushHeaders](koaoasrouter.iroutercontext.md#flushheaders)*

Defined in node_modules/@types/koa/index.d.ts:436

Flush any set headers, and begin the body

**Returns:** *void*

___

###  get

▸ **get**(`field`: string): *string*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[get](koaoasrouter.iroutercontext.md#get)*

Defined in node_modules/@types/koa/index.d.ts:299

Return request header. If the header is not set, will return an empty
string.

The `Referrer` header field is special-cased, both `Referrer` and
`Referer` are interchangeable.

Examples:

    this.get('Content-Type');
    // => "text/plain"

    this.get('content-type');
    // => "text/plain"

    this.get('Something');
    // => ''

**Parameters:**

Name | Type |
------ | ------ |
`field` | string |

**Returns:** *string*

___

###  inspect

▸ **inspect**(): *any*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[inspect](koaoasrouter.iroutercontext.md#inspect)*

Defined in node_modules/@types/koa/index.d.ts:658

util.inspect() implementation, which
just returns the JSON output.

**Returns:** *any*

___

###  is

▸ **is**(...`types`: string[]): *string | boolean*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[is](koaoasrouter.iroutercontext.md#is)*

Defined in node_modules/@types/koa/index.d.ts:278

Check if the incoming request contains the "Content-Type"
header field, and it contains any of the give mime `type`s.
If there is no request body, `null` is returned.
If there is no content type, `false` is returned.
Otherwise, it returns the first `type` that matches.

Examples:

    // With Content-Type: text/html; charset=utf-8
    this.is('html'); // => 'html'
    this.is('text/html'); // => 'text/html'
    this.is('text/*', 'application/json'); // => 'text/html'

    // When Content-Type is application/json
    this.is('json', 'urlencoded'); // => 'json'
    this.is('application/json'); // => 'application/json'
    this.is('html', 'application/*'); // => 'application/json'

    this.is('html'); // => false

**Parameters:**

Name | Type |
------ | ------ |
`...types` | string[] |

**Returns:** *string | boolean*

▸ **is**(`types`: string[]): *string | boolean*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[is](koaoasrouter.iroutercontext.md#is)*

Defined in node_modules/@types/koa/index.d.ts:279

**Parameters:**

Name | Type |
------ | ------ |
`types` | string[] |

**Returns:** *string | boolean*

___

###  onerror

▸ **onerror**(`err`: Error): *void*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[onerror](koaoasrouter.iroutercontext.md#onerror)*

Defined in node_modules/@types/koa/index.d.ts:700

Default error handling.

**Parameters:**

Name | Type |
------ | ------ |
`err` | Error |

**Returns:** *void*

___

###  redirect

▸ **redirect**(`url`: string, `alt?`: undefined | string): *void*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[redirect](koaoasrouter.iroutercontext.md#redirect)*

Defined in node_modules/@types/koa/index.d.ts:348

Perform a 302 redirect to `url`.

The string "back" is special-cased
to provide Referrer support, when Referrer
is not present `alt` or "/" is used.

Examples:

   this.redirect('back');
   this.redirect('back', '/index.html');
   this.redirect('/login');
   this.redirect('http://google.com');

**Parameters:**

Name | Type |
------ | ------ |
`url` | string |
`alt?` | undefined &#124; string |

**Returns:** *void*

___

###  remove

▸ **remove**(`field`: string): *void*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[remove](koaoasrouter.iroutercontext.md#remove)*

Defined in node_modules/@types/koa/index.d.ts:424

Remove header `field`.

**Parameters:**

Name | Type |
------ | ------ |
`field` | string |

**Returns:** *void*

___

###  set

▸ **set**(`field`: object): *void*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[set](koaoasrouter.iroutercontext.md#set)*

Defined in node_modules/@types/koa/index.d.ts:405

Set header `field` to `val`, or pass
an object of header fields.

Examples:

   this.set('Foo', ['bar', 'baz']);
   this.set('Accept', 'application/json');
   this.set({ Accept: 'text/plain', 'X-API-Key': 'tobi' });

**Parameters:**

Name | Type |
------ | ------ |
`field` | object |

**Returns:** *void*

▸ **set**(`field`: string, `val`: string | string[]): *void*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[set](koaoasrouter.iroutercontext.md#set)*

Defined in node_modules/@types/koa/index.d.ts:406

**Parameters:**

Name | Type |
------ | ------ |
`field` | string |
`val` | string &#124; string[] |

**Returns:** *void*

___

###  throw

▸ **throw**(`message`: string, `code?`: undefined | number, `properties?`: undefined | object): *never*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[throw](koaoasrouter.iroutercontext.md#throw)*

Defined in node_modules/@types/koa/index.d.ts:693

Throw an error with `msg` and optional `status`
defaulting to 500. Note that these are user-level
errors, and the message may be exposed to the client.

   this.throw(403)
   this.throw('name required', 400)
   this.throw(400, 'name required')
   this.throw('something exploded')
   this.throw(new Error('invalid'), 400);
   this.throw(400, new Error('invalid'));

See: https://github.com/jshttp/http-errors

**Parameters:**

Name | Type |
------ | ------ |
`message` | string |
`code?` | undefined &#124; number |
`properties?` | undefined &#124; object |

**Returns:** *never*

▸ **throw**(`status`: number): *never*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[throw](koaoasrouter.iroutercontext.md#throw)*

Defined in node_modules/@types/koa/index.d.ts:694

**Parameters:**

Name | Type |
------ | ------ |
`status` | number |

**Returns:** *never*

▸ **throw**(...`properties`: Array‹number | string | object›): *never*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[throw](koaoasrouter.iroutercontext.md#throw)*

Defined in node_modules/@types/koa/index.d.ts:695

**Parameters:**

Name | Type |
------ | ------ |
`...properties` | Array‹number &#124; string &#124; object› |

**Returns:** *never*

___

###  toJSON

▸ **toJSON**(): *any*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[toJSON](koaoasrouter.iroutercontext.md#tojson)*

Defined in node_modules/@types/koa/index.d.ts:668

Return JSON representation.

Here we explicitly invoke .toJSON() on each
object, as iteration will otherwise fail due
to the getters and cause utilities such as
clone() to fail.

**Returns:** *any*

___

###  vary

▸ **vary**(`field`: string): *void*

*Inherited from [IRouterContext](koaoasrouter.iroutercontext.md).[vary](koaoasrouter.iroutercontext.md#vary)*

Defined in node_modules/@types/koa/index.d.ts:332

Vary on `field`.

**Parameters:**

Name | Type |
------ | ------ |
`field` | string |

**Returns:** *void*
