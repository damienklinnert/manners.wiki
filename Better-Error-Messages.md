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