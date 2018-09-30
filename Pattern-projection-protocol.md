# Pattern projection protocol

We want to use a simple and standard communication protocol. We don't require super-fast communication either.

In a previous project I used JSON-RPC and it was easy to use and debug, and did the job just fine. So at least initially we'll use this for communication between the computer and projector.

### JSON-RPC

The [official JSON-RPC specification](https://www.jsonrpc.org/specification) is pretty clear and concise, but we'll repeat here some basic details.

A request message looks like this:

```json
{
	"jsonrpc": "2.0",
	"method": "subtract", 
	"params": [42, 23], 
	"id": 1
}
```

And the result might be:

```json
{
	"jsonrpc": "2.0", 
	"result": 19, 
	"id": 1
}
```

If a method call fails the server will return an error response instead:

```json
{
    "jsonrpc": "2.0",
    "id": 1
    "error": {
        "code": -32601,
        "message": "Method not found"
    }
}
```

# Methods

We basically need only two methods, one to send the patterns and other to project them.

## Set patterns data

This sets the data of the patterns that will be available for use later. Afterwards we'll use them just by id.

### Request

```json
{
	"jsonrpc": "2.0",
	"id": 2
	"method": "projector.setPatterns",
	"params": {
		"patterns": [
			{
				"id": 10,
				"width": 1,
				"height": 1,
				"data": "<Base64 encoded binary RGBA 8 bit data>"
			},
			{
				"id": 41,
				"width": 1280,
				"height": 1,
				"data": "<Base64 encoded binary RGBA 8 bit data>"
			}
		]
	}
}
```

### Response

If the request is executed correctly the result will be just null (if it fails you'll get the standard error response!).

```json
{
	"jsonrpc": "2.0",
	"id": 2
	"result": null
}
```

## Project sequence of patterns

This will display a sequence of patterns specified by their ids.

### Request

```json
{
	"jsonrpc": "2.0",
	"id": 2
	"method": "projector.projectPatterns",
	"params": {
		"patterns": [
			{
				"id": 0
			}, {
				"id": 1
			}, {
				"id": 2
			}, {
				"id": 13
			}
		],
		"delay": 200, // minimum delay between patterns, in msecs
	}
}
```

### Response

If the request is executed correctly the result will be just null (if it fails you'll get the standard error response!).

```json
{
	"jsonrpc": "2.0",
	"id": 2
	"result": {}
}
```

# TODO

## Project sequence of patterns (v2)

This will display a sequence of patterns specified by their ids but I would like to add extra parameters:

### Request

```json
{
	"jsonrpc": "2.0",
	"id": 2
	"method": "projector.projectPatterns",
	"params": {
		"patterns": [
			{
				"id": 0, // id is the only mandatory parameter
				// other optional parameters like:
				"offset": { 
					// where should the pattern be positioned
					"x": 0, // default == 0
					"y": 0 // default == 0
				},
				"wrap": { 
					// how should the pattern be extended to fill the screen?
					"vertical": "clamp", // default == repeat
					"horizontal": "repeat", // default == repeat
				},
				"delay": 400, // override delay to use for this pattern
			}, {
				"id": 1
				// will use defaults for other parameters
			}, {
				"id": 22
				// will use defaults for other parameters
			}
		],
		"delay": 200, // default delay between patterns, in msecs
		// other optional parameters?
	}
}
```

### Response

If the request is executed correctly the result will be just null (if it fails you'll get the standard error response!).

```json
{
	"jsonrpc": "2.0",
	"id": 2
	"result": {
		"taskId": 234 // a number that can be used to cancel or see the status of the projection in progress
	}
}
```
