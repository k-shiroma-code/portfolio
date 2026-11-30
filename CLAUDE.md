# CLAUDE.md

Personal portfolio site built with Jekyll and deployed on GitHub Pages.

**Everything in this repo is public.** Anything committed here (HTML, JS, CSS, PDFs, images, config) ends up in a public GitHub repo, and usually on the live site too. Treat every change as if it will be published.

## Sensitive information: do not go looking for it

- Do not search for, open, read or print credential files: `.env*`, `*.pem`, `*.key`, `id_rsa*`, `credentials*.json`, `secrets.*`, `.npmrc`, `.netrc`, `.claude/settings.local.json`, or anything outside this repo such as `~/.ssh`, `~/.aws` or browser and password-manager data.
- Do not scan the machine, other repos or environment variables for tokens, passwords or personal data. Only work with the files a task needs.
- If you come across a secret by accident, don't repeat it in output, logs or commit messages. Tell the user which file has it and stop.
- Only keep the personal details the owner already chose to publish (name, school, public email, LinkedIn/GitHub links, resume PDFs). Do not add new ones like phone numbers, home addresses, student IDs, birthdates or transcripts unless the owner explicitly asks.
- The resume PDFs and images in `assets/` are already public. Don't extract their contents and send them to outside services.

## API keys: never leak one

This is a static site. Anything in HTML, JS, CSS or `_config.yml` is downloaded by every visitor, so **there is no safe place for a secret in this repo.**

- Never hardcode API keys, tokens, passwords, webhook URLs or private endpoints in any file, including comments, sample code, test pages and commit messages.
- If a feature needs a secret (an LLM API, a form backend, an analytics API), stop and tell the user. The key must live server-side, e.g. in a serverless function or a GitHub Actions secret, never in the site's files. Keys that are designed to be public (e.g. a domain-restricted Maps or form key) are OK only when the user confirms it.
- Don't create `.env` files in this repo. If one is truly needed, make sure `.gitignore` covers it before writing it.
- Never put secrets in URLs, query strings or `fetch()` headers in client-side code.

## Before every commit

1. Review the staged diff (`git diff --cached`). Don't use `git add -A` / `git add .` without looking at what it picks up.
2. Scan staged changes for secrets:
   ```sh
   git diff --cached | grep -nEi "(api[_-]?key|secret|token|passw(or)?d|bearer|authorization|private[_-]?key|sk-[a-z0-9]|AKIA[0-9A-Z]{16}|ghp_[A-Za-z0-9]{36}|AIza[0-9A-Za-z_-]{35})"
   ```
   If anything matches, stop and show the user the file and line (not the secret's value) before committing.
3. Never commit `.env*`, key files, `.claude/settings.local.json` or anything listed in `.gitignore`.
4. Commit or push only when the user asks.

## If a secret was ever committed

Tell the user right away and recommend **rotating or revoking the key first**. Deleting it in a later commit, or even rewriting history, does not undo the exposure, because a public repo may already have been cloned or scraped. Don't force-push or rewrite history without explicit approval.
