# Integration Specification Document: Slack & MS Teams Interactive Notifications

This document outlines the architectural flow, credential acquisition steps, payload structures, and implementation requirements for integrating Slack and Microsoft Teams into your application for notifications and interactive approvals.

---

## 1. Architectural Overview

Both Slack and Microsoft Teams handle one-way alerts cleanly through simple incoming webhooks. However, to support **interactive approvals** (where a user clicks "Approve" or "Reject" directly inside the chat client), the integration must use a two-way asynchronous communications architecture.

1. **Trigger:** An event (e.g., a candidate offer generation) happens in the FastAPI backend.
2. **Outbound Dispatch:** The backend formats a platform-specific interactive card payload and POSTs it to the platform's API endpoint using registered credentials.
3. **User Action:** The user interacts with the card buttons in Slack or Teams.
4. **Inbound Callback:** The chat platform securely POSTs the interactive payload back to a public FastAPI endpoint (`/integrations/slack/actions` or `/integrations/teams/messages`).
5. **Resolution:** The backend processes the action, updates the database, and returns a payload that dynamically updates the chat message in-place to reflect the resolution state (e.g., "Approved by Debanjan").

---

## 2. Slack Integration Setup & Specifications

### Credential Acquisition Steps

1. Navigate to the [Slack API Dashboard](https://api.slack.com/apps) and click **Create New App** -> **From scratch**. Name it and choose the target workspace.
2. Under **Features** -> **OAuth & Permissions**, scroll down to **Bot Token Scopes** and add:
* `chat:write`: Allows the app to send messages and approval layouts.
* `chat:write.public`: Allows sending messages to public channels without joining them.


3. Scroll to the top of **OAuth & Permissions** and click **Install to Workspace**. Authorize it to generate your **Bot User OAuth Token** (starts with `xoxb-`).
4. Navigate to **Basic Information**, scroll to **App Credentials**, and copy the **Signing Secret**.

### Environment Variables

```env
SLACK_BOT_TOKEN=xoxb-xxxx-xxxx-xxxx
SLACK_SIGNING_SECRET=xxxx-xxxx-xxxx

```

### Outbound Block Kit Payload

Slack uses Block Kit for layout construction. Send a POST request to `https://slack.com/api/chat.postMessage` with the `Authorization: Bearer <SLACK_BOT_TOKEN>` header:

```json
{
  "channel": "C123456",
  "text": "New Offer Pending Approval",
  "blocks": [
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "*New Offer Pending Approval*\n*Candidate:* John Doe\n*Role:* Full-Stack Engineer"
      }
    },
    {
      "type": "actions",
      "block_id": "offer_approval_123",
      "elements": [
        {
          "type": "button",
          "text": { "type": "plain_text", "text": "Approve" },
          "style": "primary",
          "value": "approved",
          "action_id": "approve_btn"
        },
        {
          "type": "button",
          "text": { "type": "plain_text", "text": "Reject" },
          "style": "danger",
          "value": "rejected",
          "action_id": "reject_btn"
        }
      ]
    }
  ]
}

```

### Inbound Interactivity Handling

* **Callback Endpoint:** Expose a public route such as `POST /integrations/slack/actions`.
* **Verification:** You **must** calculate the HMAC SHA256 signature using the `X-Slack-Signature`, the `X-Slack-Request-Timestamp`, the raw request body, and your `SLACK_SIGNING_SECRET`. Reject requests if signatures mismatch.
* **Resolution:** Extract the `response_url` from the incoming payload. Once the backend finishes handling the database transaction, make a POST request to `response_url` with an updated message body to clear out the buttons and prevent double-clicks.

---

## 3. Microsoft Teams Setup & Specifications

### Credential Acquisition Steps

1. Log into the [Microsoft Entra Admin Center](https://www.google.com/search?q=https://entra.microsoft.com/) or Azure Portal and go to **App registrations** -> **New registration**.
2. Select **Accounts in any organizational directory (Any Microsoft Entra ID tenant - Multitenant)** to support multi-tenant environments later. Leave Redirect URI blank and click **Register**. Copy the **Application (client) ID**.
3. Inside the app page, navigate to **Certificates & secrets** -> **Client secrets** tab -> **New client secret**. Copy the generated secret string immediately from the **Value** column.
4. Access the [Teams Developer Portal](https://www.google.com/search?q=https://dev.teams.microsoft.com/), create a new Bot registration, and link it directly to the Application ID obtained in Step 2.

### Environment Variables

```env
MICROSOFT_APP_ID=xxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
MICROSOFT_APP_SECRET=xxxxxxxxxxxxxxxxxxxxxxxx

```

### Outbound Adaptive Card Payload

MS Teams uses Adaptive Cards. To trigger actions, use the `Action.Execute` format which provides secure cryptographic tracking back to your bot framework service:

```json
{
  "type": "message",
  "attachments": [
    {
      "contentType": "application/vnd.microsoft.card.adaptive",
      "content": {
        "type": "AdaptiveCard",
        "version": "1.4",
        "body": [
          {
            "type": "TextBlock",
            "text": "New Offer Pending Approval",
            "weight": "Bolder",
            "size": "Medium"
          },
          {
            "type": "TextBlock",
            "text": "Candidate: John Doe\nRole: Full-Stack Engineer",
            "wrap": true
          }
        ],
        "actions": [
          {
            "type": "Action.Execute",
            "title": "Approve",
            "verb": "offer_decision",
            "data": {
              "offer_id": "123",
              "status": "approved"
            }
          },
          {
            "type": "Action.Execute",
            "title": "Reject",
            "verb": "offer_decision",
            "data": {
              "offer_id": "123",
              "status": "rejected"
            }
          }
        ]
      }
    }
  ]
}

```

### Inbound Activity Handling

* **Callback Endpoint:** Set your Messaging Endpoint in the Bot Framework portal to `POST /integrations/teams/messages`.
* **Verification:** The Microsoft Bot Framework SDK automatically validates incoming JWT tokens against public Microsoft keys (`https://login.botframework.com/v1/.well-known/openidconfiguration`).
* **Resolution:** When processing an `Action.Execute` invoke activity, returning an HTTP `200 OK` response containing a new Adaptive Card JSON payload will instantly update the interface within the user's view.

---

## 4. Proposed Backend Architecture Layout

Maintain a clean division of labor inside your FastAPI application by isolating platform concerns into specific services:

```
services/
│
├── notification_dispatcher.py   # Business logic layer parsing routing targets
├── slack_service.py             # Formats Block Kit and signs Slack interactions
└── teams_service.py             # Formats Adaptive cards and builds Bot Framework responses

```

This ensures that adding new alerting channels down the line will not contaminate core application routines.
