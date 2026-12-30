---
title: "How it works"
---

## <u>Overview</u>

Connect **Cloudsync** with your existing developer tools, AI frameworks, and data pipelines. Integrations allow you to automate workflows, sync data in real time, and extend your workspace without building custom glue code.

&nbsp;

## Supported Categories

| **Category** | **Use Case** | **Examples** |
| --- | --- | --- |
| **AI & LLM Frameworks** | Connect vector stores, chains, and retrieval pipelines | LangChain, RAG pipelines |
| **Authentication & Identity** | Manage SSO, OAuth providers, and role-based access | GitHub, Google, SAML/OIDC |
| **Databases & Storage** | Sync schemas, backups, and real-time records | PostgreSQL, MySQL, S3 |
| **CI/CD & Repositories** | Trigger builds and publish docs automatically | GitHub Actions, GitLab CI |

## Setting Up an Integration

1. Navigate to **Workspace → Settings → Integrations** in your Cloudsync dashboard.
2. Select the integration you want to enable and click **Connect**.
3. Authenticate using an API key, OAuth flow, or webhook URL.
4. Configure the sync scope (read/write permissions and target collections).
5. Save your configuration and run a test sync to verify the connection.

## Quick Example: Webhook Integration

Use webhooks to notify external services whenever a document or record is created, updated, or deleted.

&nbsp;

```json
{
  "event": "document.updated",
  "projectId": "proj_12345",
  "timestamp": "2026-12-30T12:00:00Z",
  "payload": {
    "documentId": "doc_98765",
    "path": "/docs/auth-sdk.md",
    "status": "published"
  }
}

```

### Verifying Webhook Signatures

Always validate incoming webhook requests using the `X-Cloudsync-Signature` header to ensure they originate from Cloudsync:

&nbsp;

TypeScript

```typescript
import crypto from 'crypto';

export function verifySignature(payload: string, signature: string, secret: string) {
  const expected = crypto
    .createHmac('sha256', secret)
    .update(payload)
    .digest('hex');

  return crypto.timingSafeEqual(Buffer.from(signature), Buffer.from(expected));
}

```

## Managing Integration Permissions

All integrations follow the principle of least privilege. You can inspect, rotate, or revoke API tokens for any connected service from **Workspace → Settings → API Keys**.
