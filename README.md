# Overlap

Find the time that works for everyone. Make an event, send the link, and everyone taps the times they're free.

This folder is ready for Netlify. The pages live in `public/`, and a small Netlify Function (`netlify/functions/api.mjs`) saves events and everyone's times in Netlify Blobs. Netlify Blobs comes with every Netlify site, so there's no database to set up.

## Deploy it (no terminal needed)

Netlify's drag-and-drop upload can't run functions, so the site has to deploy from GitHub. It's all done in the browser:

1. **Put the files on GitHub**
   - Make a free account at github.com if you don't have one.
   - Create a new repository (for example `overlap`). Leave "Add a README" unchecked.
   - On the empty repository page, click **uploading an existing file**.
   - Unzip this folder on your computer, open it, select **everything inside it** (`public`, `netlify`, `netlify.toml`, `package.json`, `README.md`) and drag it all onto the page. Then click **Commit changes**.
   - Check that `netlify.toml` sits at the top level of the repository, not inside another folder.

2. **Connect it to Netlify**
   - In Netlify, add a new site and choose to import an existing project from **GitHub**.
   - Pick the `overlap` repository.
   - Leave the build settings as they are, because `netlify.toml` already sets them (publish folder `public`, functions folder `netlify/functions`).
   - Click **Deploy**. Netlify gives you an address like `something.netlify.app`.

3. **Use your own domain (optional)**
   - In the site's **Domain management** settings, add your domain and follow the DNS steps Netlify shows you.

From then on, any change you commit on GitHub redeploys the site automatically.

## How sign-in works

Sign-in works like When2meet. It's per event, and nobody needs an account.

- People type their **name** and an optional **password**.
- A name with a password can only be changed by someone who knows that password.
- A name without a password can be edited by anyone who types that name. The sign-in form tells people this.
- Passwords are stored as salted scrypt hashes, never as plain text.

## Good to know

- Event links look like `yoursite.com/e/AbC123`.
- Events are deleted automatically 60 days after their last day by a daily cleanup function (`netlify/functions/cleanup.mjs`). Change `KEEP_DAYS` there to keep them longer, and update the line near the bottom of `public/app.js` that says "deleted 60 days after".
- Limits: 31 days per event, 200 people per event.
- Netlify's free plan includes a monthly allowance of function runs. A busy site could go past it, so check your usage page in Netlify now and then.
