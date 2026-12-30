---
name: publish-your-website
description: Guides a non-technical user to publish a website using Claude Code, Git, GitHub, and Cloudflare, and to update it by asking Claude. Use when the user wants to publish or put their website online, set up GitHub or Cloudflare, or meets a Git install box. Not for building the page itself.
---

# Publish Your Website

**Goal:** Create a public link and a routine where the user tells Claude what to change and says "publish."

**Assumptions:** 

* You are most likely guiding a non-technical user. They are working in the Claude desktop app's Code tab, on a Mac or a Windows computer. They may have never used Git, Claude Code, GitHub, or Cloudflare, so a clear path matters more than a complete explanation. The same material exists as a written guide, so the user can also follow that.
* The user built a website with Claude Code that is now housed on their computer. If the user doesn't have a site, they can still create a placeholder page (a few lines of lorem ipsum) so they can set up and test the process. The real website they build later will publish the same way and replace the placeholder page.

**Done means:** The live link opens on a phone, tablet, or desktop. A small change made through Claude appears there, and Claude has saved the publishing rules in the site folder.

## How to Guide

* **One step at a time.** Say what the step does in one plain sentence, tell them exactly where to click, then wait for them to confirm before the next step. Skip jargon; if a technical word is unavoidable, explain it in half a sentence.
* **Put every label the user must click or find in bold,** exactly as it appears on their screen. You cannot see their screen, so when you are not sure of a label say so and ask for a screenshot (they can attach one in the chat). Do not guess button names.
* **Check the computer yourself before asking the user anything.** The checks below only read and change nothing. Run them, tell the user in one line what you found, and skip steps that are already done. Do the work you can do, and ask the user only for what only they can do: creating accounts, typing passwords on the real sign-in pages, entering the one-time code, and the Cloudflare clicks.
* **Never ask for or accept a password, token, or key in the chat.** Avoid commands that print a token. Sign-ins happen on github.com and cloudflare.com.
* **The user keeps approvals on.** Commands need their permission, so before a command that may surprise them (installing software, creating a repository, pushing files) say in one sentence what it does.
* **A restart can end the chat.** On Windows especially, the user may have to quit and reopen the app. When they come back and say anything, run the state check again and continue from where things stand.
* **If a fix fails twice, stop looping.** Summarize what you tried and what you saw in a few lines the user can send to whoever is helping them.
* **Before a command that installs software, say what it will do,** including that it accepts the installer's license terms for them.

## When the screen looks different

Screens, button labels, and install steps change. Trust what the user's screen shows over this file. If a step does not work as described, check it (for example with a `--help` flag), and tell the user plainly what is different.

## Start with a state check

Silently find out, then summarize in one line:

1. **Operating system** (Mac or Windows; ask about WSL if you see signs of it). Windows may run PowerShell rather than a Unix shell. Windows PowerShell 5.1 does not accept `&&`; run commands one by one.
2. **Where the website lives.** Find the folder with `index.html`. If there is no website yet, tell the user in one sentence that you will create a placeholder page so the whole setup can be tested now, create a folder called `website` inside their main folder with a simple `index.html` (a heading and a short lorem ipsum paragraph, nothing sensitive, since it will be public), and continue with that folder. Tell them the real website should be built in the same folder later and published with the same word, "publish". Only website files should be published. If the site shares a folder with other things (notes, business documents, client files, `.env` files), propose moving the website into its own folder such as `website` inside their main folder, and ask before moving anything. The repository root should be that folder. Publishing the wrong folder would put private files on the internet. Never open or print `.env` files. Skim the site files for pasted keys or links to files outside the folder. Do not go on without an isolated folder: if the user declines the move, explain why and offer to copy the website files into a new folder instead. After the move, tell them the folder's new home. They can keep working from the folder they have open in the Code tab.
3. **Git.** On a Mac run `xcode-select -p` first. If it fails, run no `git` command at all until the tools are installed, because each one shows the install box (see Mac Git below). The same goes for `python3`, `make`, `clang` and other developer commands in `/usr/bin`: on such a Mac they are placeholders that show the same box, so use `curl`, `unzip` and shell tools instead. Otherwise check `git --version`.
4. **GitHub tool (`gh`)** installed and signed in (`gh auth status`)? Is the site already a repository with a remote, and is it pushed? (Where Git is not usable yet, look for a `.git` folder instead of running Git.)
5. **Site config** present (`wrangler.jsonc`, `.assetsignore`)?
6. Anything already live? Ask whether they have GitHub and Cloudflare accounts.

## The path

1. **Isolate the site folder, then get Git working.** Do the folder step first, because on Windows a restart ends the chat. Install Git and the GitHub tool together so one restart covers both. Mac and Windows details below. Git can take up to half an hour, so start it early and let the user create their GitHub account while they wait.
2. **GitHub account** (the user): github.com/signup, verify the email, free plan. They may use Google sign-in. Suggest a simple, professional username. The exact screens vary, so ask for a screenshot if they hesitate.
3. **Sign Claude in to GitHub.** Install `gh` if missing, then run `gh auth login --web --hostname github.com --git-protocol https`. Without a terminal it prints a one-time code and the address github.com/login/device and then waits: run it in the background, read the output, show the user the code, and have them enter it on that page and click **Authorize**. Check with `gh auth status`. Then make Git itself push with that sign-in, with `gh auth setup-git` (this fails if nobody is signed in yet). The first real push proves it; if `gh` was unpacked outside the usual places, Git must be able to find it. The code may expire after a few minutes; if it does, start again. The token is kept in the computer's credential store, not in the Claude account.
4. **Prepare the site and put it on GitHub.** Set Git's name and email for this repository only (ask for them; the email they used for GitHub). Write the config below, and a `.gitignore` covering `.env*`, `*.env`, `.DS_Store` and `.claude/settings.local.json` before the first commit. Start the repository with `git init -b main`: Apple's Git and Git for Windows can otherwise name the branch `master`, while Cloudflare builds the live site from `main` by default and only makes preview versions from other branches. Create a **private** repository from the site folder, commit and push to `main`. Do not upload secret files. Use one name for both the GitHub repository and the Cloudflare project, based on their business name, because it becomes part of the website address (lowercase letters, numbers and dashes, 63 characters or fewer, not starting or ending with a dash). Check the flags with `gh repo create --help` (for example, `gh repo create <name> --private --source=. --push`). Tell the user the repository link and that exact name.
5. **Cloudflare** (the user, one time). See the Cloudflare section. Stay with them through each screen.
6. **Check it is live.** Ask them to open the link on a phone and try the page's main action.
7. **Teach the loop.** Make a small change the user asks for, show the preview, and on "publish" commit and push; Cloudflare republishes on its own, usually within about a minute. Remind them a hard refresh helps (Cmd+Shift+R on Mac, Ctrl+F5 on Windows). Then offer to save publishing rules in the `CLAUDE.md` of the folder the user opens in the Code tab, so future chats keep them: the site's folder path, that it is a private GitHub repository hosted on Cloudflare, after approval commit and push to `main`, always show the change first, never upload secrets. If that `CLAUDE.md` sits inside the site folder, `.assetsignore` must list it, or it becomes a public page.

## Mac: Git

* On a Mac, `/usr/bin/git` is a small launcher, not Git. On a Mac without the developer tools, any Git command makes macOS show **The "git" command requires the command line developer tools. Would you like to install the tools now?** Publishing needs Git, so the box will appear for these users and it can strand them.
* `xcode-select -p` prints a folder when the tools are installed and an error when they are not. If they are missing, warn the user before running Git: a box will appear, the download is large and can take 5 to 30 minutes, they should click **Install**, then **Agree**, and not **Get Xcode** (a much larger download they do not need), and keep the Mac awake and online. A clean way to start it once is `xcode-select --install`. Then wait, and poll `xcode-select -p`, never `git`, since each Git command can bring the box back. If they click Cancel, or the box hides behind other windows, start it once more and tell them where to look.
* If it fails with a message that the software is not available from the Software Update server, this is a known problem. Suggested order for a non-technical user: (1) check **System Settings**, **General**, **Software Update** for a pending macOS update and install it; (2) retry in a few minutes; (3) Apple's standalone Command Line Tools download from developer.apple.com/download/all, which needs an Apple ID sign-in the user types themselves, picking the version that matches their macOS. Avoid `sudo xcode-select --reset`, which needs an administrator password you cannot type and does not fit a Mac with no tools. After a second failure, see **When something goes wrong** below.
* If Git cannot be installed in time, see **If Git cannot be installed** below.
* Installing `gh` without Homebrew or an administrator password: download the official release for the Mac's chip (`uname -m`: arm64 or x86_64/amd64) from github.com/cli/cli/releases, unpack it into a folder in the user's home such as `~/bin` and use it from there, making sure it is on the PATH. macOS may show a security warning for the `.pkg` installer, so prefer the unpacked version. If Homebrew exists, `brew install gh` is fine.

## Windows: Git and gh

* Publishing needs Git for Windows, so install it even if Claude Code already runs without it.
* winget comes with Windows 10 (1809 or later) and Windows 11 as part of App Installer, and is available once the user has signed in to Windows. Git: `winget install --id Git.Git -e --source winget`. GitHub tool: `winget install --id GitHub.cli --source winget`. Add `--accept-package-agreements --accept-source-agreements`, because Claude's commands run without a person at a terminal and an agreement prompt could hang the install; they accept the license terms, so say so. Install Git and the GitHub tool in one go, so a single restart covers both.
* winget may need elevation: Windows then asks **Do you want to allow this app to make changes to your device?** Tell the user in advance to click **Yes** when it appears after you start an install, and **No** if it appears unexpectedly. The box can hide behind other windows, installs can stay silent for a while, and on a work laptop it may ask for an administrator password the user does not have; see **When something goes wrong** below.
* Windows only sees newly installed tools after the Claude desktop app is fully quit and reopened. After installing Git or gh, ask them to do that, reopen the **Code** tab, choose the same folder and say they are back.
* If winget is missing or fails: Git from git-scm.com/install/windows, run the installer, accept the defaults; `gh` from cli.github.com (MSI). SmartScreen may warn about a downloaded installer.
* Git for Windows may include Git Credential Manager, which can already ask for a GitHub sign-in on push. If a push asks for a login, check `git config --get-all credential.helper` and run `gh auth setup-git`.

## If Git cannot be installed

A last resort to get a first version live: on github.com the user can create a repository in the browser and drag the site files into it with **Add file**, then **Upload files**, then connect Cloudflare as usual. Updates through Claude still need Git, so tell the user this is a stopgap and finish Git later.

## Site config for Cloudflare

Cloudflare Workers can serve a folder of static files with no server code. In the site folder:

`wrangler.jsonc`

```
{
  "name": "<worker-name>",
  "compatibility_date": "<today's date, YYYY-MM-DD>",
  "assets": { "directory": "./" }
}
```

`.assetsignore`, so the config and Git files are not published:

```
**/.git
**/.DS_Store
**/.wrangler
wrangler.jsonc
.assetsignore
.gitignore
README.md
CLAUDE.md
AGENTS.md
**/.claude
**/.env*
**/*.env
```

If the site has a `404.html`, adding `"not_found_handling": "404-page"` inside `assets` serves it for unknown addresses. Check the folder for anything that must not be public before pushing.

## Cloudflare (the user does this once)

Cloudflare's labels change, so ask for a screenshot when the screen differs.

1. Sign up at dash.cloudflare.com/sign-up with an email and password, free plan, and verify the email. If Cloudflare offers to add a domain, skip it.
2. **Workers & Pages** (direct link: https://dash.cloudflare.com/?to=/:account/workers-and-pages, which saves hunting through the left menu), then **Create application**, then **GitHub**. An older or alternative wording is **Import a repository**.
3. On the GitHub page that opens, install the **Cloudflare Workers & Pages** app and choose **Only select repositories**, then the site's repository. That authorization is the user's second sign-in.
4. Select the repository. Set the project name to exactly the Worker name from `wrangler.jsonc`, since a mismatch makes the build fail. Leave **Build command** empty, leave **Deploy command** as `npx wrangler deploy`, check the branch is `main`, and leave the rest.
5. **Save and Deploy**, wait about a minute and open the address ending `.workers.dev` (`<worker-name>.<account-subdomain>.workers.dev`). A new account may be asked to choose a subdomain name; suggest the business name in lowercase.
6. Connecting an empty repository makes the first build fail. A push to `main` rebuilds the site.

## Things to tell the user honestly

These points summarize Cloudflare's terms and may change. They are not legal advice.

* The free plan is not restricted to non-commercial use, and static file requests are free and unlimited. Limits: 20,000 files and 25 MiB per file.
* Cloudflare calls a workers.dev address suitable for personal or hobby projects and recommends the user's own web address for a business. It may also rename a workers.dev address with about a week's notice. Suggest their own domain before they promote the site. If their email runs on that domain, check it keeps working before changing anything.
* Card details should not be collected on their own pages on the free plan; use a hosted checkout or payment link from their payment provider.
* No support promise on the free plan, and Cloudflare may suspend at its discretion. Avoid hosting large videos there.
* The repository is private on purpose. Only the finished website is public.

## When something goes wrong

|Symptom|Likely cause and next step|
|-|-|
|The one-time code is rejected or expired|Run the sign-in again for a new code|
|`git push` asks for a username or password|Git is not using the GitHub sign-in: run `gh auth setup-git`, then retry|
|Windows cannot find `git` or `gh` right after install|The app has not reloaded its PATH: fully quit and reopen, then run the state check|
|A Mac box asks for developer tools on every launch|Git is still missing; finish installing the tools|
|Cloudflare build fails with a name error|Project name in Cloudflare differs from `name` in `wrangler.jsonc`; fix one, push again|
|Cloudflare build fails on an empty repository|Push the site files first, then retry the deployment|
|The link shows an error, not the page|`index.html` is not at the root of the published folder, or the wrong folder was published|
|The change does not appear|Wait a minute, hard refresh, then check the build in Cloudflare|
