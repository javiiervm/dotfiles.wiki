# Publishing the Wiki

This repository has documentation sources under `wiki/`, but **GitHub Wiki is a separate repository**. Copying Markdown to the main repository alone does not populate the Wiki tab.

## Option A — Create a first Wiki page on GitHub

1. Open **[the repository](https://github.com/javiiervm/dotfiles)**.
2. Open **Wiki** (enable it under **Settings → Features → Wikis** if necessary).
3. Create a new first page named `Home` to initialize the wiki repository.
4. Save the page and then follow option B for the remaining pages.

## Option B — Publish the Markdown pages with Git

Once the GitHub Wiki repository exists:

```bash
git clone https://github.com/javiiervm/dotfiles.wiki.git
cd dotfiles.wiki
```

From the **main dotfiles checkout** (not from inside the wiki clone), copy the prepared Markdown files into the root of the wiki checkout. Example with absolute locations (adjust them):

```bash
cp ~/path/to/dotfiles/wiki/*.md ~/path/to/dotfiles.wiki/
```

Then commit and push from the wiki checkout:

```bash
cd ~/path/to/dotfiles.wiki
git add .
git commit -m "docs: publish initial dotfiles wiki"
git push
```

`Home.md` defines the landing page, and `_Sidebar.md` defines the navigation tree. Wiki links use double-bracket syntax, for example `[[Installation]]`.

## Synchronization policy

When you update a feature, update both its wiki page in the **main repository** and the dedicated Wiki repository. The source files remain reviewable in normal pull requests. You may automate synchronization later with a GitHub Actions workflow, but that would require permissions, a publishing policy and testing; it is **not included in this package**.

## Recommended public repo setup

- Keep the root `README.md` concise and link to the wiki.
- Keep `wiki/` pages detailed and modular.
- Add issue templates and a contributing guide once the install experience has been tested.
- Verify licensing and attribution before choosing a public license.
- Publish a release only after testing on an actual Arch/CachyOS machine.

Official reference: https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages
