manners is a tool for developers and should be as easy to use as possible! As developers will use it to experiment and validate their services, the tool should be as helpful as possible when something goes wrong. Meaningful error messages play an important role in this and should be treated as an important feature.

When using manners, errors can occur in many places:

- when using the cli-tool incorrectly (e.g. with incorrect arguments)
- when a language specific client library has a bug and is sending invalid data
- when the tool gets into an invalid state (e.g. fake-provider)
- when requests / responses don't match the expectations
- when a contract can't be parsed

In all those cases ...

- we should be as verbose as possible.
- The error message should appear as close to the user as possible
- We should always provide a suggestion for a solution (be friendly)
- If we can't provide a solution, it should be easy for users to report a defect to the open source project


## Error Reporting

### When the cli-tool is used incorrectly

We should always:
- say what exactly went wrong (e.g. missing argument)
- be able to print meaningful help for each feature in particular
- Mention a FAQ / "How to get help" guide the user can go to

###  When a client library sends garbage

Client libraries will always talk to the HTTP API. This api should always return with a `500` and a json response that mentions what went wrong (e.g. an important field was missing or not expected, the content could not be parsed, etc.) 

`{ error: {} }` (see json web api spec for details)

### When the tool gets into an invalid state

- be able to print a log of transactions that produced this state (to allow reproducing it)
- the "invalid state" plus transactions that got it their could either go into a log file or also be exposed via JSON api.

### when requests / responses don't match the expectations

- provide a detailed diff view
- list all errors that we find at once, but stop traversing when the first error occurs
- also return with a 500 error json response, and include a structured description of what went wrong.
- each of those errors can actually contain a `url` field which links to a service that generated a nice html description of the error with more help (like angular does)

Exposing errors via the http response allows client libraries to directly render the error messages in their preferred format and allow users not to care about the output of the manners utility to much.