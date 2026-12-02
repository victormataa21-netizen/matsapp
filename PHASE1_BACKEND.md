# MAtSapp Phase 1 – Backend (Real Messaging)
**MAT KAI STUDIOS · Mataaxion**

## Goal
Two different phone numbers on two devices can:
1. Register / login
2. Start a chat
3. Send messages
4. See messages on the other device (via database + refresh/realtime)

---

## Step 1 – Open Supabase SQL Editor

1. Go to: https://supabase.com/dashboard/project/ulpuafxqtzmobapseytd
2. Left menu → **SQL Editor**
3. Click **New query**
4. Paste **everything** from `supabase_phase1.sql`
5. Click **Run**

You should see: **Success. No rows returned** (or similar).

---

## Step 2 – Confirm tables exist

Left menu → **Table Editor**

You must see:
- `profiles`
- `conversations`
- `conversation_members`
- `messages`
- `app_config`

If any are missing, run the SQL again and check for red errors.

---

## Step 3 – Enable Realtime (double-check)

1. Left menu → **Database** → **Publications** (or **Realtime**)
2. Ensure `messages`, `conversations`, `conversation_members` are in `supabase_realtime`

Or run again:

```sql
ALTER PUBLICATION supabase_realtime ADD TABLE public.messages;
ALTER PUBLICATION supabase_realtime ADD TABLE public.conversations;
ALTER PUBLICATION supabase_realtime ADD TABLE public.conversation_members;
```

(Ignore “already member” errors.)

---

## Step 4 – Deploy latest web app

Upload the latest `MAtSapp-web` files to GitHub Pages (especially `js/db.js`, `js/chat.js`, `js/app.js`, `js/config.js`).

Clear site data on **both** test phones.

---

## Step 5 – Two-device test

### Device A
1. Login: `+2567XXXXXXX` (your real number) → code `123456`
2. Set name: **Alice**
3. Green chat button → **New contact**
4. Enter Device B number **exactly** (with +256…)
5. Send: `Phase1 test from Alice`

### Device B
1. Login with **that same number** → code `123456`
2. Set name: **Bob**
3. Wait up to 5 seconds (list auto-refreshes)
4. Open chat with Alice
5. Reply: `Phase1 test from Bob`

### Device A
- Open the chat again (or wait) – Bob’s reply should appear

---

## Step 6 – Verify in database (critical)

**Table Editor → messages**

After Alice sends, you must see a new row:
- `sender_id` = Alice’s phone
- `content` = Phase1 test from Alice
- `conversation_id` = something like `+2567..._+2567...`

**conversation_members** must have **2 rows** for that conversation (both phones).

**profiles** must have both phones.

---

## If messages table stays empty

Possible causes:
1. SQL was not run
2. RLS blocking (re-run the open policies in `supabase_phase1.sql`)
3. Wrong Supabase URL/key in `js/config.js`
4. Browser console shows an error

**How to see the error:**
1. On phone: open site in Chrome
2. Or on computer: open the site → press F12 → **Console**
3. Send a message
4. Look for red text containing `sendMessage error` or `Failed to send`

Copy that error and send it to Mataaxion.

---

## Phase 1 success criteria

- [ ] Tables exist in Supabase
- [ ] Both users appear in `profiles`
- [ ] Conversation appears in `conversations`
- [ ] Both users in `conversation_members`
- [ ] Messages appear in `messages` when sent
- [ ] Second device can open the chat and see history
- [ ] Replies from B appear for A (refresh or realtime)

When all boxes are checked, Phase 1 is complete.  
Then we start Phase 2: ticks (sent/delivered/read), typing, online status.
