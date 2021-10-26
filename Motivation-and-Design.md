## Motivation

We write a lot of integration code with 3rd party HTTP APIs. We want a test framework that:

- requires no instrumentation in application code (the user can use any http client that runs on Wai)
- can record real requests and responses and
- can replay prior responses under test

It should be easier to write these tests than manually mocking responses.

We want to test with real data.

It should be easy to extend the framework to your particular use-case (ie: to filter/modify recorded responses on-the-fly, etc).

## Prior Art

1. https://github.com/fused-effects/fused-effects/blob/master/docs/reinterpreting_effects.md
1. https://github.com/vcr/vcr
1. https://miragejs.com/
1. https://github.com/gojup/http-mock/blob/master/src/Network/HTTP/Mock.hs