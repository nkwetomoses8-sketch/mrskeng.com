# mrskeng.com

Official site for **Mr Skeng**.

## Live URL (after setup)

- GitHub Pages: https://nkwetomoses8-sketch.github.io/mrskeng.com/
- Custom domain: https://mrskeng.com (once DNS is pointed)

## Setup steps

1. **Upload assets**  
   On the repo page → **Add file** → **Upload files** → drag the entire `assets` folder (all images + `trading-live.mp4`) and commit.

2. **Enable GitHub Pages**  
   **Settings** → **Pages** → Source: **Deploy from a branch** → Branch **main** / **(root)** → Save.  
   Site goes live at the URL above in 1–2 minutes.

3. **Custom domain**  
   Same Pages settings → Custom domain: `mrskeng.com` → Save.  
   At your domain registrar, add the DNS records GitHub shows (A or CNAME).  
   Enable **Enforce HTTPS** after DNS propagates.

4. **1WIN link**  
   Edit `index.html`, find `const LINK_1WIN = "";` and put your sign-up URL between the quotes, then commit.

Put **https://mrskeng.com** in your Instagram bio once the domain works.
