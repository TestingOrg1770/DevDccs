---
title: "Auth Sdk"
---

Here is ready-to-paste documentation content for your **Auth Sdk** page in `cloudsync`:

&nbsp;

## Overview

The **Cloudsync Auth SDK** handles user authentication, session persistence, and automatic token refresh for your applications. Use it to protect API requests, manage login flows, and keep user sessions in sync across tabs and devices.

&nbsp;

## Installation

Install the SDK using your preferred package manager:

&nbsp;

Bash

```shell
npm install @cloudsync/auth-sdk

```

Bash

```shell
yarn add @cloudsync/auth-sdk

```

## Quick Start

Initialize the auth client once at the entry point of your application using your project credentials from the workspace settings.

&nbsp;

TypeScript

```typescript
import { CloudsyncAuth } from '@cloudsync/auth-sdk';

export const auth = new CloudsyncAuth({
  projectId: process.env.CLOUDSYNC_PROJECT_ID!,
  apiKey: process.env.CLOUDSYNC_API_KEY!,
  redirectUri: 'https://your-app.com/auth/callback',
  autoRefresh: true,
});

```

## Core Methods

### Sign In

Authenticate a user with email and password, or trigger an OAuth flow.

&nbsp;

TypeScript

```typescript
// Email & Password
const { user, session } = await auth.signInWithPassword({
  email: 'dev@example.com',
  password: 'your-secure-password',
});

// OAuth Provider
await auth.signInWithOAuth({
  provider: 'github',
  scopes: ['read:user', 'user:email'],
});

```

### Get Current Session

Retrieve the active user session and access token. Returns `null` if the user is not signed in.

&nbsp;

TypeScript

```typescript
const session = await auth.getSession();

if (session) {
  console.log('Signed in as:', session.user.email);
  console.log('Access token:', session.accessToken);
}

```

### Listen for Auth State Changes

Subscribe to session events (`SIGNED_IN`, `SIGNED_OUT`, `TOKEN_REFRESHED`) to keep your UI updated.

&nbsp;

TypeScript

```typescript
const { unsubscribe } = auth.onAuthStateChange((event, session) => {
  console.log('Auth event:', event);
  if (event === 'SIGNED_OUT') {
    // Redirect to login page
  }
});

// Clean up listener when unmounting
unsubscribe();

```

### Sign Out

Revoke the current session token and clear local storage.

&nbsp;

TypeScript

```typescript
await auth.signOut();

```

## Error Handling

All SDK methods throw a `CloudsyncAuthError` with a standardized `code` and `message`:

| **Error Code** | **Description** | **Recommended Action** |
| --- | --- | --- |
| `invalid_credentials` | Email or password is incorrect | Prompt the user to retry |
| `token_expired` | Access or refresh token has expired | Redirect the user to sign in again |
| `rate_limit_exceeded` | Too many auth attempts | Wait briefly and retry with backoff |
| `network_error` | Failed to reach auth servers | Check connectivity and retry |

TypeScript

```typescript
import { CloudsyncAuthError } from '@cloudsync/auth-sdk';

try {
  await auth.signInWithPassword({ email, password });
} catch (err) {
  if (err instanceof CloudsyncAuthError) {
    console.error(`[${err.code}] ${err.message}`);
  }
}

```

## Configuration Options

| **Option** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| `projectId` | `string` | Required | Your Cloudsync project ID |
| `apiKey` | `string` | Required | Public client API key |
| `autoRefresh` | `boolean` | `true` | Automatically refresh expired tokens |
| `storage` | `'local' \| 'session' \| 'memory'` | `'local'` | Where session tokens are persisted |
