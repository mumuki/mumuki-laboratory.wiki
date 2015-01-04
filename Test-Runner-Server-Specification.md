# Introduction

Mumuki language definitions are pluggable: you can add a new language at any moment - although there is not UI for adding them, yet.

In order to add a new language plugin, you must tell mumuki the following things: 
* Language name
* Language extension
* Language icon url 
* Test Runner Server 

The first items are really straightforward. But the latter requires further explanation.  

# Test Runner Server API

A Test Runner Server is an HTTP written in any language, that supports a test operation: 

```
POST /test
```

It expects a JSON as body, and must return a JSON too, and a status 200. 

## Expected input: 

```json
{
 "content":".. .the submission...",
 "test":"... the test code ..."
}
```

## Expected output:

```json
{
  "exit":"passed/failed",
  "out":"....the test runner raw output ...." 
}
```

# Bootstrap the process

Developing a server is not complex, but a little tedious. If you just need to concatenate strings for compiling your submission, and running a command for running the tests, then you should use [MumuKit](https://github.com/flbulgarelli/mumukit). It is a gem for building simple test runner servers, using sinatra. 