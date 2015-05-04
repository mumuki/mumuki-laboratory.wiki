# Introduction

Mumuki language definitions are pluggable: you can add a new language at any moment. For security reasons adding a language to the main platform is enabled only to admins, so if you have a runner that you want add to it just create an issue. 

In order to add a new language plugin, you must tell mumuki the following things: 
* Language name
* Language file extension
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
 "content": "...the submission...",
 "test": "...the test code ...",
 "extra": "...extra code...",
 "expectations": [
    {"binding":"..the binding...", "inspection": "...the inspection..."},
    ...
 ]
}
```

## Expected output:

```json
{
  "exit":"passed/failed",
  "out":"....the test runner raw output ...." ,
  "expectationResults": [
    {"expectation":{"binding":"..the binding...", "inspection": "...the inspection..."}, "result":true/false},
    ...
  ]
}
```

Servers are required to process content and test; extra code processing is important but not essential. Finally, processing expectations is optional. Returning an empty expectationResults array is fine in those cases.  

# Bootstrap the process

Developing a server is not complex, but a little tedious. If you just need to concatenate strings for compiling your submission, and running a command for running the tests, then you should use [MumuKit](https://github.com/uqbar-project/mumukit). It is a gem for building simple test runner servers, using sinatra. 

There are several samples of runners developed using mumukit: rspec-server, pluint-server, cspec-server.

## Bootstraping the expectations 

If you want to process expectations, there is another gem you can include into you runner: mumukit-inspection, which helps with parsing the Mumuki inspection language. 