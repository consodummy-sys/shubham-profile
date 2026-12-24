# CA Shubham Patel website

Plain HTML, CSS and JavaScript. Nothing to install or build.
Preview: unzip and open index.html in a browser.

## Publish free on GitHub Pages
1. Create a public GitHub repository, for example `shubham-website`.
2. Upload index.html, posts.js, README.md and the assets folder to the root of the main branch.
3. Repository > Settings > Pages > Source: Deploy from a branch > main, /(root) > Save.
4. On the same screen set Custom domain to shubham.conso.in and Save.
5. In the DNS settings of conso.in add: Type CNAME, Name shubham, Value <your-github-username>.github.io
6. After the DNS check passes, tick Enforce HTTPS.

## Add a daily post
1. On GitHub, upload the post image into assets/ (keep it under about 300 KB).
2. Open posts.js, click the pencil icon, copy one block, paste it at the top and edit the text.
3. Commit changes. The site updates on its own, usually within a few minutes.

Keep quotes around text and a comma between blocks, or the posts will not show.
Everything in a public repository can be seen by anyone, so upload only what you want public.
