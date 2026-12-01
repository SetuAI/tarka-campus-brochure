# Prompt to paste into Claude Code

I have a static brochure website in this folder:

- index.html: the brochure page (pure HTML + CSS, no build step)
- Tarka_Upskilling_Brochure.pdf: the downloadable PDF, linked from the "Download PDF" button
- vercel.json: Vercel config (clean URLs, PDF content type)

Please:
1. Run `git init`, commit all files and push to a new GitHub repo named `tarka-campus-brochure` (use `gh repo create`).
2. Deploy to Vercel as a static site with no framework and no build command:
   - `npm i -g vercel` if it isn't installed
   - `vercel login` (I will finish the login in my browser)
   - `vercel --prod` from this folder; accept "Other" as the framework, with blank build and output settings
3. Open the production URL and check that:
   - all 4 brochure pages show, centred, on a grey background
   - the "Download PDF" button downloads the PDF
   - on a phone-width window, the pages scale down without horizontal scrolling
4. Optional: add the custom domain `campus.tarkaupskilling.com` in Vercel (Project → Settings → Domains) and tell me the DNS record (CNAME to cname.vercel-dns.com) to add with my domain provider.

Do not change the design or content of index.html.
