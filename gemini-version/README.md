# BhashaTarang

1. In `index.html`, set `SUPABASE_URL` and `SUPABASE_ANON_KEY` (the anon JWT key, safe for browsers). Never put the Gemini key there.
2. Supabase CLI:
   supabase link --project-ref YOUR_REF
   supabase secrets set GEMINI_API_KEY=your_key
   supabase functions deploy process-textbook
   supabase functions deploy check-answer
3. Host `index.html` on any HTTPS host.

Lovable: add GEMINI_API_KEY under Cloud secrets, attach these files and ask it to deploy both functions unchanged and serve this UI.

Before going public: anyone with the page can call these functions and spend your Gemini quota. Add sign-in or rate limiting and a billing cap.
