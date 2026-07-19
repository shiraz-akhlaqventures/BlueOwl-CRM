# WhatsApp Business API Setup Guide (2026)

> **Last updated:** July 18, 2026
> **Based on:** Real-world setup of BlueOwl-CRM (wacrm fork)
> **Meta API version:** v21.0

This guide covers the complete flow to connect your **WhatsApp Business Account** to wacrm — from creating a Meta app all the way to seeing inbound messages in your inbox. It includes the edge cases and pitfalls discovered during the BlueOwl-CRM deployment.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Step 1: Create a Meta App](#step-1-create-a-meta-app)
- [Step 2: Add the WhatsApp Product](#step-2-add-the-whatsapp-product)
- [Step 3: Create/Claim a WhatsApp Business Account](#step-3-createclaim-a-whatsapp-business-account)
- [Step 4: Register Your Phone Number](#step-4-register-your-phone-number)
- [Step 5: Set Up a System User (for Permanent Access Token)](#step-5-set-up-a-system-user-for-permanent-access-token)
- [Step 6: Configure Env Vars on Your Server](#step-6-configure-env-vars-on-your-server)
- [Step 7: Connect in the wacrm Dashboard](#step-7-connect-in-the-wacrm-dashboard)
- [Step 8: Configure the Webhook in Meta](#step-8-configure-the-webhook-in-meta)
- [Step 9: Test the Integration](#step-9-test-the-integration)
- [Troubleshooting](#troubleshooting)
- [Multiple WABAs — What to Do](#multiple-wabas--what-to-do)
- [Credential Reference Sheet](#credential-reference-sheet)

---

## Prerequisites

Before you start, make sure you have:

| Item | Notes |
|------|-------|
| A personal WhatsApp number | To test receiving/sending messages |
| A business phone number | This will be your WhatsApp Business number |
| A Meta (Facebook) personal account | Free — sign up if needed |
| Your wacrm instance deployed | Vercel, Hostinger, or local dev |
| Supabase project with migrations | Already set up during wacrm installation |

---

## Step 1: Create a Meta App

1. Go to **[developers.facebook.com](https://developers.facebook.com)**
2. Click **My Apps** → **Create App**
3. When asked "What do you want your app to do?" — select:
   - **"Other"** (NOT "Business")
   - Then select **"Business"** as the app type when prompted
4. Fill in:
   - **App name:** e.g., `BlueOwl-CRM`
   - **Contact email:** Your email
   - **Business portfolio:** Select or create one
5. Click **Create App**

> ⚠️ Despite Meta's prompts suggesting the "Business" use case during app creation flow, the codebase's webhook verification calls `verifyMetaWebhookSignature` which uses `META_APP_SECRET` from meta's Basic settings. Both app types work; the key is having the WhatsApp product added.

---

## Step 2: Add the WhatsApp Product

1. In your new app's dashboard, look for **"Add a Product"** section
2. Find **WhatsApp** and click **Set Up**
3. You'll be taken to the WhatsApp API Setup page

This page shows the basics you'll need later:

- **Phone Number ID** — the ID of whatever phone number you add
- **WhatsApp Business Account ID (WABA)** — the business account your number is in
- **Temporary Access Token** — ⚠️ expires in 24 hours, NOT for production

---

## Step 3: Create/Claim a WhatsApp Business Account

This is where most people hit confusion. Meta's console may show multiple WABAs:

| WABA ID | Name | Status | What to do |
|---------|------|--------|------------|
| `1558023045964120` | BlueOwl (Production) | Registered | ✅ Use this one |
| `2194460968065404` | BlueOwl (Unverified) | Unverified | ❌ Ignore |
| `2047405776652363` | Test WhatsApp Business Account | Sandbox | ❌ Ignore |

### How to find your WABAs

1. Go to **[business.facebook.com](https://business.facebook.com)** (Meta Business Suite)
2. Click **Settings** (gear icon, bottom left)
3. Scroll to **Accounts** → **WhatsApp Accounts**
4. You'll see all WABAs associated with your Business Portfolio

### Important

- If you have **multiple WABAs**, only one is usually production-ready (has a registered phone number)
- The **Test WhatsApp Business Account** is auto-created by Meta for sandbox testing — it only works with predefined test numbers and has limited functionality
- **Unverified/Incomplete WABAs** were probably created by mistake during setup — ignore them

**Record your production WABA ID** — you'll need it in the next steps.

---

## Step 4: Register Your Phone Number

1. In **[business.facebook.com](https://business.facebook.com)** → **Settings** → **WhatsApp Accounts**
2. Click on your production WABA
3. Go to **Phone Numbers** tab
4. Click **Add Phone Number**
5. Enter your business phone number and follow verification (SMS/call)
6. **Set up Two-Step Verification:**
   - Click on the phone number → **Two-step verification**
   - Set a **6-digit PIN** — you'll need this for the CRM setup later

> 💡 **Test numbers vs Real numbers:**
> - Meta test numbers (from the API Setup page) are pre-registered and don't need a PIN
> - Production/real numbers REQUIRE the 6-digit PIN to receive inbound webhook events
> - Without the PIN, Meta won't route messages to your webhook

---

## Step 5: Set Up a System User (for Permanent Access Token)

> ⚠️ **Critical step.** The temporary token on the API Setup page expires in 24 hours. You need a **Permanent Access Token** created via a System User in Meta Business Suite.

### Why a System User?

A System User is like a "bot account" inside your Business Portfolio. It can hold a Permanent Access Token that never expires (until revoked). Regular user tokens expire after 24h to a few months.

### Step-by-step

1. Go to **[business.facebook.com](https://business.facebook.com)** → **Settings** (gear icon)
2. Under **Users** → click **System Users**
3. Click **Add** and create:
   - **Name:** e.g., `Employee` (or any name)
   - **Role:** Admin
4. Click **Add Assets** → select **Apps**
   - Find your Meta App (e.g., BlueOwl-CRM)
   - Set **Full Control**
5. **Add Assets again** → this time select **WhatsApp Accounts**
   - Find your **PRODUCTION WABA** (e.g., BlueOwl — `1558023045964120`)
   - Set **Full Control** or **Manage Phone Numbers** + **Manage Templates**
6. Click **Generate New Token**
   - Select your Meta App
   - Select the permissions your app needs:
     - `whats_business_messaging`
     - `whats_business_management`
   - Click **Generate**
7. **⚠️ COPY THE TOKEN IMMEDIATELY.** This is the only time you'll see it. Store it somewhere safe (password manager).

### The Trap: The System User Needs BOTH App AND WABA Access

This was the root cause of the "Unsupported get request" error during BlueOwl-CRM setup:

```
Meta API error: (#100) Unsupported get request. Object with ID '1558023045964120'
does not exist, cannot be loaded due to missing or expired permissions.
```

This happens when:
- The System User has **Full Control on the App** ✅
- The System User has **ONLY Test WABA access** (not production WABA) ❌

**Fix:** Give the System User Full Control on your **production WABA** (Step 5.5 above), then generate a **fresh token**.

---

## Step 6: Configure Env Vars on Your Server

In your Vercel dashboard (or hosting platform), set these environment variables:

| Variable | Required | Value | Where to Get It |
|----------|----------|-------|-----------------|
| `META_APP_SECRET` | ✅ Yes | Your App Secret | Meta App → Settings → Basic → App Secret |
| `ENCRYPTION_KEY` | ✅ Yes | 64 hex characters | Generate: `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"` |
| `NEXT_PUBLIC_SUPABASE_URL` | ✅ Yes | Supabase Project URL | Supabase Dashboard → API |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | ✅ Yes | Supabase Anon Key | Same as above |
| `SUPABASE_SERVICE_ROLE_KEY` | ✅ Yes | Supabase Service Role Key | Same as above |
| `NEXT_PUBLIC_SITE_URL` | Recommended | Your deployment URL | e.g., `https://blueowl-crm.vercel.app` |

> ⚠️ **CRITICAL:** `ENCRYPTION_KEY` must be **identical** across all environments (local, staging, production). If it changes, your saved WhatsApp tokens become unreadable and you'll get "Token corrupted" errors.

After updating env vars, **redeploy your app**.

---

## Step 7: Connect in the wacrm Dashboard

Now enter the credentials into the CRM itself.

### What you need ready

| Field | Source | Example |
|-------|--------|---------|
| **Phone Number ID** | Meta App → WhatsApp → API Setup | `1264381520084129` |
| **WhatsApp Business Account ID** | Meta Business Suite → Settings → WhatsApp Accounts | `1558023045964120` |
| **Permanent Access Token** | From System User (Step 5) | `EAArkB2...` |
| **Webhook Verify Token** | You make this up | `blueowl_verify_2026` |
| **Two-step PIN** | Set in WhatsApp Manager (Step 4) | `948796` |

### Steps in the CRM

1. Open your wacrm deployment → log in
2. Go to **Settings → WhatsApp connection**
3. Fill in the form:
   - **Phone Number ID** — paste your phone number ID
   - **WhatsApp Business Account ID** — paste your production WABA ID
   - **Permanent Access Token** — paste the System User token
   - **Webhook Verify Token** — enter your custom string
   - **Two-step verification PIN** — enter your 6-digit PIN (or leave blank if using test number)
4. Click **Save Configuration**

### What happens behind the scenes

The app will:
1. ✅ Call Meta's API to verify your credentials (`GET /{phone_number_id}`)
2. ✅ Encrypt your access token with `ENCRYPTION_KEY` and store in Supabase
3. ✅ Register the phone number for inbound webhooks (`POST /{phone_number_id}/register` + PIN)
4. ✅ Subscribe the WABA to your app (`POST /{waba_id}/subscribed_apps`)

You should see:
- **"Credentials valid"** green status
- **"Registered — Meta will deliver events to wacrm"** green banner
- **Your phone info** (display_phone_number, verified_name) shown

---

## Step 8: Configure the Webhook in Meta

This tells Meta **where** to send incoming WhatsApp messages.

1. Go to **[developers.facebook.com](https://developers.facebook.com)** → your app
2. In the left sidebar → **WhatsApp** → **Configuration**
3. Find the **Webhook** section → click **Edit**
4. Enter:
   - **Callback URL:** `https://your-domain.vercel.app/api/whatsapp/webhook`
     (copy this from the CRM: Settings → WhatsApp → Webhook Callback URL)
   - **Verify Token:** The exact string you entered in Step 7
5. Click **Verify and Save**

   If verification succeeds → Meta shows "Verified" next to the URL.

6. **Subscribe to webhook fields:**
   - Click **Manage** next to "Webhook fields"
   - Enable **`messages`** — required for inbound messages
   - Optionally enable `message_template_status_update` — for template status changes
   - Click **Subscribe**

> ⚠️ If verification fails:
> - Check your CRM is deployed and accessible
> - Check `META_APP_SECRET` env var is set correctly
> - Make sure the verify token matches exactly what's in the CRM
> - Try accessing `https://your-domain.vercel.app/api/whatsapp/webhook?hub.mode=subscribe&hub.challenge=test&hub.verify_token=YOUR_TOKEN` — if it returns `test`, it's working

---

## Step 9: Test the Integration

### Test inbound message

1. From your **personal WhatsApp number**, send a message to your **WhatsApp Business number**
2. Wait a few seconds → refresh your CRM inbox
3. The message should appear as a new conversation

### Test outbound message

1. From the CRM inbox, type a reply and send
2. Check your personal WhatsApp — the reply should arrive

### Check webhook delivery

1. In Meta Developer Console → your app → **WhatsApp** → **Configuration**
2. Scroll to **Webhook** → click **View Logs**
3. You should see recent `200 OK` entries — these are successful deliveries to your CRM

---

## Troubleshooting

### "Unsupported get request" / Object does not exist

```
Error: (#100) Unsupported get request. Object with ID '1558023045964120'
does not exist, cannot be loaded due to missing or expired permissions.
```

**Cause:** The System User's token doesn't have access to the WABA you're trying to use.

**Fix:**
1. Go to **business.facebook.com** → Settings → System Users
2. Select the System User you generated the token for
3. Click **Add Assets** → **WhatsApp Accounts**
4. Add the **correct production WABA** (the ID you put in the CRM)
5. Set **Full Control**
6. Generate a **new token** and update it in the CRM

> **Your specific scenario (BlueOwl-CRM):** You had 3 WABAs. The System User only had access to the Test WABA. The CRM was using the Production WABA ID. After adding the Production WABA to the System User's assets and generating a new token, everything worked.

### "Token corrupted" error in CRM dashboard

```
The stored access token cannot be decrypted with the current ENCRYPTION_KEY.
This usually means the key changed, or it differs between environments.
```

**Cause:** The `ENCRYPTION_KEY` env var is different now than when the token was saved.

**Fix:**
1. Click **Reset Configuration** in the CRM
2. Make sure `ENCRYPTION_KEY` is the same in all environments (local, Vercel, etc.)
3. Re-enter your credentials and save

### "Meta API error" after saving

**Cause:** Usually wrong WABA ID, wrong phone number ID, or expired/temporary token (not permanent).

**Fix:**
1. Double-check your credentials
2. Make sure you're using a **Permanent Access Token** from a System User, not the temporary one from API Setup
3. Verify the System User has access to the production WABA (see above)

### Webhook verification fails

**Cause:** Meta can't reach your callback URL, or the verify token doesn't match.

**Fix:**
1. Is your CRM publicly accessible? Test by opening `https://your-domain.vercel.app/api/whatsapp/webhook?hub.mode=subscribe&hub.challenge=test&hub.verify_token=YOUR_TOKEN` in a browser — should return `test`
2. Make sure `META_APP_SECRET` env var is set
3. Verify token must match **exactly** what's in the CRM

### "Registered" but messages not arriving

**Cause:** Number is registered but webhook subscription fields aren't selected.

**Fix:**
1. In Meta App → WhatsApp → Configuration → Webhook
2. Click **Manage** → make sure **`messages`** field is subscribed
3. Check webhook logs for errors

### Multiple WABAs — which one do I use?

You may see several WABAs when setting up:

| Type | What it is | Use it? |
|------|-----------|---------|
| **Production WABA** | Your real business account with a registered phone number | ✅ Yes |
| **Test WABA** | Auto-created for sandbox testing | ❌ No (unless intentionally sandboxing) |
| **Unverified WABA** | Partially created during setup | ❌ No |

To identify your production WABA:
1. Go to **business.facebook.com** → Settings → WhatsApp Accounts
2. Look for the one with a **phone number** linked to it
3. That's your production account

---

## Multiple WABAs — What to Do

If your Meta Business Portfolio has accumulated multiple WABAs (common during setup experimentation):

### How it happens

- Meta automatically creates a **Test WhatsApp Business Account** when you first add the WhatsApp product
- You might start setting up in the test account
- Then you create a **proper production WABA** for your real business
- If the process is interrupted or restarted, you may end up with **partial/unverified WABAs**

### How to clean up

1. In **business.facebook.com** → **Settings** → **WhatsApp Accounts**, review each WABA
2. For each one:
   - Does it have a phone number? → Keep it
   - Is it unverified/no phone? → It's safe to ignore
   - Is it the test WABA (auto-created)? → Ignore for production
3. Use only the **production WABA ID** in your CRM

### Future-proofing

When adding or rotating credentials later:
1. Always verify the System User has access to the production WABA
2. Generate a new token after changing permissions
3. Update the CRM with the new token

---

## Credential Reference Sheet

Keep this handy for future reference. Fill in your values:

| Credential | Your Value | Where to Find |
|------------|-----------|---------------|
| Meta App ID | — | Meta App → Settings → Basic |
| Meta App Secret | — | Meta App → Settings → Basic → Show |
| Phone Number ID | — | Meta App → WhatsApp → API Setup |
| WABA ID (Production) | — | business.facebook.com → Settings → WhatsApp Accounts |
| System User ID | — | business.facebook.com → Users → System Users |
| System User Token | ⚠️ Save now | Generated in System User (shown once) |
| Verify Token | — | You create this |
| 2-Step PIN | — | WhatsApp Manager → Phone Numbers → Two-step verification |
| Webhook URL | `https://your-domain.vercel.app/api/whatsapp/webhook` | Copied from CRM Settings |

---

## Quick Reference: The Complete Flow

```
1. Create Meta App on developers.facebook.com
2. Add WhatsApp product
3. Create/identify production WABA on business.facebook.com
4. Register phone number + set 2-step PIN
5. Create System User → assign both App AND WABA → generate Permanent Token
6. Set META_APP_SECRET + ENCRYPTION_KEY in Vercel env vars
7. Redeploy → go to CRM Settings → WhatsApp → enter credentials
8. Save → verify green "Registered" status
9. In Meta App → WhatsApp → Configuration → set webhook URL + verify token
10. Subscribe to "messages" field
11. Send test message → ✅ appears in inbox
```

---

## Related

- [Public API docs](./public-api.md) — for the REST API
- [MCP server docs](./mcp.md) — for AI assistant integration
- Meta Official: [WhatsApp Cloud API docs](https://developers.facebook.com/docs/whatsapp/cloud-api)
