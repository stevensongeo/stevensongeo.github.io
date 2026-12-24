# How to put this website online for free

This folder is the whole website. Open `index.html` in your browser to see it.

## 1. Fill in the blanks
Search each `.html` file for **EDIT** (Ctrl+F). Those are the spots to change:
- game descriptions, Steam / itch.io links, and key art (save images in `assets/`)
- your social media links (delete any you don't use)
- the registered office address in the footer (see the note below)

Open the files in a text editor such as Notepad++ or VS Code. Refresh the browser to check.

## 2. Publish it on GitHub Pages (free)
1. Make a free account at github.com (use the business email).
2. Click **New repository**. Name it `doubleewe.github.io` if your username is `doubleewe`
   (the name must be `<your-username>.github.io`). Make it **Public**.
3. On the new repository page, click **uploading an existing file** and drag in everything
   inside this `Website` folder (not the folder itself). Click **Commit changes**.
4. Go to **Settings > Pages**. Under "Branch", pick `main` and `/ (root)`, then Save.
5. After a minute or two the site is live at `https://<your-username>.github.io`.

To update later: upload the changed file again on GitHub. It goes live in a minute or two.

IMPORTANT: Only ever upload the `Website` folder. Never upload `doubleEwe.xlsx` or anything
from the `Compaines House` folder. They hold login codes and bank details.

## 3. Later: your own domain (about £5 to £12 a year)
When you buy a domain (for example doubleewe.com or doubleewe.co.uk), in GitHub go to
**Settings > Pages > Custom domain**, type it in, and follow GitHub's DNS instructions.
Tick **Enforce HTTPS** once it appears.

Then change the share image line in `index.html` to the full address, e.g.
`https://doubleewe.com/assets/share-card.jpg`, so link previews show the logo.

## Registered office note
UK law says a company website must show the company's registered office address.
Don't put your home address here. Change the registered office to a virtual address
service first, then add that address to the footer of `index.html` and `presskit.html`.


## Your domain
The site now lives at https://doubleewe.co.uk (bought on Cloudflare, Dec 2026).
The `CNAME` file in this folder tells GitHub Pages which domain to use: keep it in the repository.
