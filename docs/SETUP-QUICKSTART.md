# WhatsApp Setup Quick-Start (2026)

> 🎯 **You've already done most of this if you're reading this on BlueOwl-CRM.**
> This is a condensed version of [docs/meta-whatsapp-setup.md](./docs/meta-whatsapp-setup.md).

## The 5 Things You Actually Need

| # | What | Where | Your Value |
|---|------|-------|------------|
| 1 | **Phone Number ID** | Meta App → WhatsApp → API Setup | `1264381520084129` |
| 2 | **WABA ID (Production)** | [business.facebook.com](https://business.facebook.com) → Settings → WhatsApp Accounts | `1558023045964120` |
| 3 | **Permanent Access Token** | Created via System User in Business Settings | Starts with `EA...` |
| 4 | **Verify Token** | You make this up | `blueowl_verify_2026` |
| 5 | **2-Step PIN** | Set in WhatsApp Manager → Phone Numbers | `948796` |

## The #1 Pitfall

**The System User MUST have BOTH the App AND the Production WABA assigned.**

```
System User → Assets → Apps → [Your App] (Full Control) ✅
System User → Assets → WhatsApp Accounts → [Production WABA] (Full Control) ✅
```

If the System User only has the Test WABA or only the App, you'll get:
```
"Object with ID '1558023045964120' does not exist or cannot be loaded due to missing permissions."
```

**Fix:** At `business.facebook.com` → Settings → System Users → Add Assets → WhatsApp Accounts → pick the production WABA → generate a new token.

## The Flow (30 minutes)

```
1. Set ENCRYPTION_KEY + META_APP_SECRET in Vercel env vars → Redeploy
2. Go to CRM → Settings → WhatsApp → enter credentials → Save
3. See "Credentials valid" + "Registered — Meta will deliver events"
4. Go to Meta App → WhatsApp → Configuration → set webhook URL
5. Enter same verify token → Verify → Subscribe to "messages" field
6. Send a message from your phone → ✅ appears in inbox
```

## Webhook URL

```
https://blueowl-crm.vercel.app/api/whatsapp/webhook
```

## Test Webhook

Open this in your browser — should return your challenge string:

```
https://blueowl-crm.vercel.app/api/whatsapp/webhook?hub.mode=subscribe&hub.challenge=test123&hub.verify_token=blueowl_verify_2026
```

## Common Errors

| Error | Fix |
|-------|-----|
| "Unsupported get request" | System User doesn't have production WABA assigned |
| "Token corrupted" | ENCRYPTION_KEY changed between saves |
| "Meta API error" | Wrong WABA ID or expired token (used temp instead of permanent) |
| Webhook verify fails | META_APP_SECRET not set, or verify token doesn't match |
| Messages not arriving | Webhook "messages" field not subscribed, or 2-step PIN missing |
