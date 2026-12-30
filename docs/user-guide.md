# **How to Publish Your Website Using Claude Code, Git, GitHub, and Cloudflare**

This guide explains how to set up and publish a website using Claude Code, Git, GitHub, and Cloudflare. We recommend this approach as it gives you full control, and your site and its contents aren't locked inside a website builder.

This guide will show you how to: 

- Build your website using Claude Code.  
- Publish your site using Git, GitHub, and Cloudflare.  
- Make quick updates by telling Claude what you want in plain words.

Below is a brief description of how these tools work together. 

| Element | What it's for |
| :---- | :---- |
| **Your site folder** | Where your website content is maintained. Only you can see it. |
| **GitHub** | Online storage for your folder. Claude sends your page here. |
| **Cloudflare** | Displays your content in GitHub as a website. It automatically updates when GitHub changes. |
| **Claude Code** | Sends the updates for your site. You never need to touch GitHub or Cloudflare again after the initial setup. |

You’ll perform the following tasks one time: 

- Set up your site folder.  
- Create two free accounts.  
- Approve two sign-ins. 

You’ll use Claude for everything else.

**No website yet?** Use Claude to set everything up with a placeholder page and publish it to test the process. When you’re ready, put your final website content into the same folder, and publish it at the same link.

**Time:** 

- **Prep work:** Part 0 is where you’ll install Git. It will take up to 30 minutes.   
- **Setup:** Parts 1-6 will take approximately 40 minutes. 

**Cost:** A paid subscription to Claude. GitHub and Cloudflare are free.

## **Important Guardrails**

When working with artificial intelligence, it’s important to take some precautions:

- **Never paste a password into Claude.** Type passwords only on [github.com](https://github.com/) and [cloudflare.com](https://cloudflare.com).  
- **Set up Claude to ask for permission before it runs commands.** Keep the permission mode on manual (the default setting). Read each request. If it is about GitHub, Cloudflare, Git, or your site folder, click to approve. If it looks unrelated, say no and ask Claude why it wants it.

## **Choose How to Use This Guide: Option A or B**

You have two options for setting up your website:

**Option A (easiest): Turn it over to Claude.** Install the helper skill, then ask Claude to publish your website. Claude checks your computer, skips what is already done, and tells you exactly what to click, one step at a time. You still create the accounts and approve the sign-ins yourself.

To take the easiest route, follow these steps:

- [ ] **A.1** [Download the skill file](../publish-your-website.zip). **Do not open or unzip it**; you’ll upload the zip file to Claude.

  **Note:** Mac users, Safari may automatically unzip the file and place it in the Downloads folder. In that case, go to Downloads and right-click the **publish-your-website** folder, choose ***Compress***, and use the new **.zip** file in the next step.

- [ ] **A.2** In the Claude app, click ***Plugins*** \> ***Skills*** \> ***Add*** dropdown menu \> ***Upload plugin***, and choose the downloaded file. Then switch the skill on with the toggle next to it.

  If you see no ***Skills*** option, or it is greyed out, open ***Settings*** \> ***Capabilities***, and switch on ***Code execution and file creation*** (newer versions call it ***Create and edit files***). Then try again.

- [ ] **A.3** Open the ***Code*** tab, start a new session, choose your website folder (or create a folder for your placeholder page if you have no website yet), and send this message:

**Message to send:**

```text
Use the publish-your-website skill and help me put my website online. 
```

**Option B: Follow the guide step-by-step.** Start with Part 0 and use this guide like a checklist.

**Note:** If you get stuck at any time during this process, check the [Troubleshooting](#troubleshooting) section for guidance on how to use Claude to fix the issue. 

## **Part 0: Get Ready (This is Your Prep Work)**

This section helps you get everything ready to publish your website.

### **Prepare Your Website Content**

- [ ] **0.1** Open the Claude desktop app and click ***Code***.  
- [ ] **0.2** Choose the folder that holds your website information (or download your site and place it into its own folder).  
  - Only your website files should be sent to GitHub and made public.   
  - If your website sits among other files, such as notes or client documents, Claude will move it into its own folder in Part 3 first.  
  - **No website yet?** Skip 0.2 and 0.3. In Part 3, Claude creates a folder and a simple placeholder page for you.  
- [ ] **0.3** Check that your page opens in Claude's preview and looks the way you want. Fix it before moving forward.

### **Install Git**

Git is the free tool that sends your files to GitHub. Claude needs it for every publish request.

#### Git on Mac

If you’ve never used Git on your Mac, you’ll be asked to install "developer tools." The download is large and can take 5 to 30 minutes. 

- [ ] **0.4** In the ***Code*** tab, send this message:

**Message to send:**

```text
Check whether Git works on this computer by running git --version. If a box 
appears asking to install developer tools, tell me exactly what to click. 
```
- [ ] **0.5** If a box appears that says **The "git" command requires the command line developer tools**, click ***Install***, then ***Agree***.  
  - **Warning:** Do not click ***Get Xcode***. It is a much larger download you don’t need.  
  - Keep your Mac awake and online until it says the software was installed.  
  - If a box continues to appear when you open Claude, Git is still missing. It will stop once Git is installed.   
- [ ] **0.6** Tell Claude: **Done**. Claude runs the check again.  
  - If the installer says it cannot install the software because it is not available from the Software Update server, send Claude the message from [Troubleshooting](#troubleshooting), and ask for help.  
  - If Claude replies with a version, for example **git version 2.39**, Git is ready.

#### Git on Windows

- [ ] **0.7** In the ***Code*** tab, send this message:

**Message to send:**

```text
Check whether Git for Windows and the GitHub command-line tool (gh) are installed. 
Install whichever is missing with winget, or both at the same time, and tell me 
exactly what to click. Then tell me when I need to close and reopen Claude. 
```

- [ ] **0.8** If Windows asks **Do you want to allow this app to make changes to your device?**, click ***Yes***. It may ask twice, once for Git and once for the GitHub tool.

  **Warning:** click ***Yes*** only when Claude has just told you it is installing something. Click ***No*** if you did not expect the box.

- [ ] **0.9** When Claude says the install is finished, restart the app, as Windows only sees new tools after the app restarts. Open ***Code*** and choose your folder.   
- [ ] **0.10** Send this message:

**Message to send:**

```text
I'm back. Run git --version and tell me the result.
```

- If winget is not found, or Claude cannot install Git, download it yourself from [git-scm.com/install/windows](https://git-scm.com/install/windows), open the file and click through the installer with the default choices. Then repeat 0.9 and 0.10.  
- If Claude replies with a version, for example **git version 2.39**, Git is ready.

## **Part 1: Create Your GitHub Account**

In this step, you’ll create a GitHub account.

**Already have a GitHub account?** Sign in at [github.com](https://github.com) and skip to Part 2\.

- [ ] **1.1** Open [github.com/signup](https://github.com/signup).  
- [ ] **1.2** Sign up with your email, or click ***Continue with Google***. Follow the prompts.  
  - Choose a username. We recommend your name or your business name.  
  - If GitHub asks you to pick a plan, choose ***Free***.  
- [ ] **1.3** GitHub sends you a code by email. Enter it on the page to verify your email.

  **Note:** If you cannot find the email, check spam and promotions. If the code has expired, use the resend button on the page.

- [ ] **1.4** Sign in. You should see your GitHub home page with your username in the top right corner.

## **Part 2: Let Claude Sign In to GitHub**

By following these steps, you’ll allow Claude to send files to your GitHub account.

- [ ] **2.1** In the ***Code*** tab, with your site folder open, send this message:

**Message to send:**

```text
I want to publish my website through GitHub. Check whether the GitHub 
command-line tool (gh) is installed. If it is missing, install it in the 
simplest way (on a Mac without needing an administrator password, on Windows 
with winget). Then sign me in to GitHub using the browser method, and make 
sure Git itself can send files with that sign-in. Show me the one-time code 
and tell me exactly what to do. Do not ask me for a password or a token.
```

- [ ] **2.2** Approve Claude's requests as they appear. This is normal; Claude is checking your computer and installing a small, free GitHub tool.  
  - On a Mac, if a box appears asking to install developer tools, go back and complete Part 0\.   
  - On Windows, if you’re asked **Do you want to allow this app to make changes to your device?**, click ***Yes***. It is the GitHub tool installing. 
- [ ] **2.3** Claude shows you a one-time code that looks like **ABCD-1234**. Copy it.  
- [ ] **2.4** Open [github.com/login/device](https://github.com/login/device).

  **Warning:** Enter the code only on this page, and check that the address bar says github.com.

- [ ] **2.5** Paste the code and click ***Continue***. On the next page click ***Authorize***. If the code has expired, tell Claude: "The code expired, please give me a new one."  
- [ ] **2.6** Go back to Claude and write: **Done.** Claude checks the sign-in and tells you your GitHub username. If Claude asks for your name and email to label your changes, give your name and the email you used for GitHub.

## **Part 3: Use Claude to Put Your Site on GitHub**

Follow these steps to put your site in a private GitHub repository (a folder on GitHub). 

- [ ] **3.1** Send this message:

**Message to send:**

```text
Prepare this site to be hosted on Cloudflare Workers as a static site, and add 
the configuration it needs. If I do not have a website yet, first create a folder 
called “website” with a simple placeholder page (a heading and short lorem ipsum 
text) and publish that. Publish only my website files. If my website sits among 
other files, tell me and move it into its own folder, but ask me before you move 
anything. Create a private GitHub repository from that folder and push it there. 
Never upload passwords, keys, or secret files. When done, tell me the link to the 
repository, the exact project name to type in Cloudflare, and the exact settings 
to enter there. Use only lowercase letters, numbers, and dashes in the name. 
```

- [ ] **3.2** Approve Claude's requests. Claude may ask permission to create the repository and to send files. Approve both.  
- [ ] **3.3** Open the repository link Claude gives you. You should see your site files.

  **Note:** The repository is private on purpose. Only you can see it. Your website will be public through Cloudflare.

At the end of this process, you should have three things: 

- GitHub repository link   
- Project name you'll use in Cloudflare  
- Settings to enter in Cloudflare (an empty build command and a deploy command that says `npx wrangler deploy`)

## **Part 4: Create and Connect Your Cloudflare Account** 

At the end of this step, your website will be live at a public link.

- [ ] **4.1** Open [dash.cloudflare.com/sign-up](https://dash.cloudflare.com/sign-up). Create an account using an email and password.  
- [ ] **4.2** Cloudflare sends a verification email. Click the link in it. If Cloudflare offers to add a domain or a website, skip it.   
- [ ] **4.3** Open [Workers & Pages](https://dash.cloudflare.com/?to=/:account/workers-and-pages). If this link does not take you straight there, click on ***Workers & Pages*** on the left menu.  
- [ ] **4.4** Click ***Create application***.  
- [ ] **4.5** Choose ***GitHub***.  
  - If your screen shows ***Import a repository*** instead, choose that. Cloudflare changes its screens from time to time.  
- [ ] **4.6** A GitHub page asks you to allow Cloudflare. Click ***Install & Authorize***.  
  - Choose ***Only select repositories*** and pick the repository Claude just created.  
  - **Note:** This page is on [github.com](https://github.com) and is the second of the two sign-ins you need to approve.  
- [ ] **4.7** Go back to Cloudflare and select your repository.  
- [ ] **4.8** Enter the settings Claude gave you:  
  - **Project name:** exactly the name Claude gave you.  
  - **Build command:** leave it empty.  
  - **Deploy command:** leave it as it is: `npx wrangler deploy`.  
  - **Branch:** `main`.  
  - Leave everything else as it is.  
- [ ] **4.9** Click ***Save and Deploy***. Wait about a minute while Cloudflare builds your site. You’ll see a progress log.  
  - If Cloudflare asks you to choose a name for your account's address (a "subdomain"), type your business name in lowercase letters. It becomes part of your website address.  
  - If the build fails, copy the message, send it to Claude and ask what to fix. Claude fixes it and sends the change to GitHub. Cloudflare then tries again by itself.  
- [ ] **4.10** When the build finishes, click the link that ends in **.workers.dev**. Your website opens. Verify that the page that opens matches your preview from Part 0\.

## **Part 5: Confirm Your Website is Live** 

To verify that your site is now live, follow these steps. 

- [ ] **5.1** Copy the **.workers.dev** link and open it on a different device to see what visitors see.  
- [ ] **5.2** Try doing the main thing a visitor can do, such as clicking a button, opening the menu, or filling in the form. If something does not work, tell Claude what you did and what you expected. Part 6 shows how to fix it and publish the fix.

### **Your own web address (Do this before you promote the site)**

Your site works at its **.workers.dev** link, which Cloudflare recommends for personal or hobby projects. However, you’ll want a custom web address (domain) like yourname.com for a business. Cloudflare also says they may change a workers.dev name with short notice, so you’ll want to avoid that headache. This guide is not intended to recommend a domain service or provide the how-to steps to obtain a domain. You can use Claude or another AI tool for that. 

If you have a domain and your email already runs on it, tell Claude before changing anything and ask it to check that your email keeps working. 

## **Part 6: Update Your Website Using Claude**

This section describes how to update your live website by telling Claude what to change.

- [ ] **6.1** In the ***Code*** tab, send the following message (replace the words in brackets with a small change you want to see):

**Message to send:**

```text
Change [the headline of my page] to [your new words]. Show me the preview first. 
When I say "publish," send the change to GitHub so my live website updates. 
```

- [ ] **6.2** Look at the preview. If you like it, write: **Publish**.  
- [ ] **6.3** Wait one minute. Refresh your **.workers.dev** page. The change is live.

  **Note:** If you still see the old version, refresh the page: ***Cmd \+ Shift \+ R*** on a Mac, ***Ctrl \+ F5*** on Windows.

- [ ] **6.4** Send this message so Claude remembers how to publish in all future chats:

**Message to send:**

```text
Save these publishing rules in the instructions file (CLAUDE.md) of the folder 
I have open now. Write down exactly which folder my website lives in. It is 
stored in a private GitHub repository and hosted on Cloudflare. After I approve 
a change, commit it and push it to GitHub. Cloudflare will publish it automatically. 
Always show me the change first. Never upload passwords, keys, or secret files.
```

In the future, to change your website, tell Claude what to change, check the preview, and tell it to ***Publish***. 

If you started with the placeholder, build your real website in the same **website** folder, and it replaces the placeholder at the same link. You do not need to open GitHub or Cloudflare again.

## **Troubleshooting**

If you run into an issue during this setup process, send the following message to Claude, with a screenshot of your screen attached:

**Message to send:**

```text
I am following a guide to publish my website with GitHub and Cloudflare. 
I am stuck at step [number]. Here is a screenshot. Explain in plain 
words what is wrong, then fix it or tell me exactly what to click. 
```

Some common issues:

- **The one-time code expired.** Ask Claude for a new one.  
- **Cloudflare's build fails.** Send Claude the red error message. The usual cause is that the project name in Cloudflare is not exactly the name in your files.  
- **The link shows an error instead of your page.** Ask Claude to check that your main page is named index.html and sits in the main folder.  
- **Your Mac asks to install developer tools.** Click ***Install*** and wait for it to finish. See Part 0 for more information. 

## **Frequently Asked Questions**

**Can anyone see my files on GitHub?** No. The repository is private. Only the finished website is public.

**What does it cost?** You need a paid Claude plan. GitHub and Cloudflare hosting are free. A custom domain (web address) costs a yearly fee but is optional.

**What if I stop paying for Claude?** Your website stays online. You only lose Claude's help with changes.

**Can I use a different host?** Yes, but check its rules before you do. Some free hosts forbid business use.

**Can I run a business on the free plan?** Please confirm Cloudflare's terms yourself, but it is our understanding that they do not forbid it. However, the free plan has no support promise, and Cloudflare may suspend a site at its own discretion, so we recommend the following restrictions: 

- Do not collect credit card details on your own pages; use a hosted checkout or payment link from your payment provider.  
- Do not host large videos on it.
