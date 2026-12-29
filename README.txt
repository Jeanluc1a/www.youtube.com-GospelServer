GOSPEL SERVER + SUPABASE STARTER
=================================

Files:
- index.html: your existing public site, with published Supabase content loading added.
- admin.html: administrator sign-in and content manager.
- supabase-config.js: project URL and publishable key configuration.

UPLOAD
1. Keep a backup of your current GitHub Pages repository files.
2. Upload/replace index.html in the same folder as the existing website.
3. Upload admin.html and supabase-config.js into that same folder.
4. Keep logo.png and any other existing image assets in place.
5. Wait for GitHub Pages to deploy, then open your public site.

ADMIN
Open: https://jeanluc1a.github.io/www.youtube.com-GospelServer/admin.html
Sign in with the email/password created in Supabase Authentication.
Only the UUID added to public.admin_users should pass the admin authorization check.

IMPORTANT
- The key in supabase-config.js is a publishable browser key, not a secret key.
- Never put an sb_secret_ key or database password in GitHub.
- Keep Supabase RLS enabled. Do not remove the policies.
- This starter does not store prayer requests or contact messages in Supabase.
- Public site dynamically loads published daily verses, teachings, videos, and Bible studies.
- Events/resources can be managed in the dashboard; public display sections for those can be added in a later iteration.
- Use a current browser and serve through GitHub Pages (HTTPS). Do not test by opening index.html as file://.
