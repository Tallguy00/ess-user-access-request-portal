<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://lh3.googleusercontent.com/d/1wqaNrU4Aga0Sciqqoq2BVodC-2Siv3bc" />
</div>

# Run and deploy your ESS Access Portal app

This contains everything you need to run your app locally.

View your app in: 

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Copy [.env.example](.env.example) to `.env` and set `SUPABASE_URL` plus `SUPABASE_KEY` or `SUPABASE_ANON_KEY`.
3. Keep `VITE_ENABLE_LIVE_OAUTH="false"` until Google/Apple providers are enabled in Supabase. Set it to `"true"` after the provider credentials and redirect URLs are configured.
4. Run the app:
   `npm run dev`
