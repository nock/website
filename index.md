---
title: "Nock"
description: "HTTP server mocking and expectations library for Node.js."
layout: home
---

<div class="home-layout">
<div class="home-intro">

<p class="home-eyebrow">Nock</p>
<h1>Mock HTTP requests in Node.js</h1>
<p class="home-tagline">Test HTTP clients in isolation with precise matching and predictable replies.</p>

<div class="home-actions">
  <a class="home-action home-action-primary" href="/getting-started.html">Get started</a>
  <a class="home-action home-action-secondary" href="/api/expectations.html">API reference</a>
</div>

<p class="home-install-label">Install Nock</p>

::: code-group

```sh [pnpm]
pnpm add -D nock
```

```sh [npm]
npm install --save-dev nock
```

```sh [yarn]
yarn add --dev nock
```

:::

</div>

<div class="home-example">
<div class="home-demo">

<div class="home-demo-header">
  <span class="home-demo-dots" aria-hidden="true"><i></i><i></i><i></i></span>
  <span>mock-api.test.ts</span>
</div>

```ts
import nock from 'nock'

// Match a request and control its response.
const scope = nock('https://api.example.test')
  .get('/users')
  .query({ role: 'maintainer' })
  .reply(200, { users: [{ name: 'Ada' }] })

const response = await fetch('https://api.example.test/users?role=maintainer')
console.log(await response.json()) // { users: [{ name: 'Ada' }] }

// Verify the expected request was made.
scope.done()
```

</div>

[See the full example →](/getting-started#create-a-mock)

</div>
</div>
