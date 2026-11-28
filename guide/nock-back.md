---
title: "Nock Back"
description: "Record and replay HTTP fixtures in your tests with Nock Back."
---

# Nock Back

Use Nock Back to record real HTTP interactions to fixture files, then replay those fixtures in later test runs. This is useful when tests need realistic responses without depending on a live service every time.

## Configure the fixture directory

Set the fixture directory and recording mode before loading a fixture:

```ts
import nock from 'nock'

const nockBack = nock.back
nockBack.fixtures = './nockFixtures'
nockBack.setMode('record')
```

In `record` mode, Nock Back replays an existing fixture or records requests when the fixture is missing. The fixture is written when you call `nockDone()`. Recording makes real network requests, so use it when you intend to create or update fixtures.

## Use a fixture in a test

Load a fixture around the code that makes the HTTP request. Call `nockDone()` in a `finally` block so recording can finish and the fixture can be written even if an assertion fails:

```ts
import assert from 'node:assert/strict'

const { nockDone, context } = await nockBack('users.json')

try {
  const response = await fetch('https://api.example.test/users')
  assert.equal(response.status, 200)
  context.assertScopesFinished()
} finally {
  nockDone()
}
```

When recording a new fixture, Nock Back makes the request to the network. On later runs, the recorded response is replayed. `context.assertScopesFinished()` checks that the test used all required interceptors in a loaded fixture.

## Choose a mode

- Use `record` to create missing fixtures while replaying existing ones.
- Use `update` when you intend to replace existing fixtures.
- Use `lockdown` in tests that must not make unmatched network requests.
- The default `dryrun` mode replays existing fixtures but allows unmatched requests to reach the network; it does not record missing fixtures.

See the [Nock Back API reference](/api/nock-back) for all modes, fixture options, and context methods. For manually capturing interactions as Nock definitions instead of managing fixture files, see the [Recorder API reference](/api/recorder).
