# Mataax AI setup (Phase 6)

## Local mode (works immediately)
After uploading the web app, open Mataax AI from the menu.  
Without an Edge Function it answers in **local mode** (MAtSapp help + basic replies).

## Full cloud AI (recommended)

1. Install Supabase CLI and login  
2. From your machine:

```bash
supabase login
supabase link --project-ref ulpuafxqtzmobapseytd
supabase secrets set OPENAI_API_KEY=sk-your-key-here
supabase functions deploy mataax-ai
```

3. The function code is in:
`supabase/functions/mataax-ai/index.ts`

4. Reload MAtSapp – AI replies will use the cloud model.

## Security
- Never put OPENAI_API_KEY in `config.js` or any frontend file.
- Only the Edge Function reads the secret.

## Cost
Uses `gpt-4o-mini` by default (change model in the Edge Function if needed).
