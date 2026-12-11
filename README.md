# WPI - Windows Policy Inspector
## Windows Policy Inspector (WPI)
**Download [Windows Policy Inspector](https://github.com/tech-salman/WPI/raw/refs/heads/main/Windows-Policy-Inspector.exe)**  

Windows Policy Inspector is a portable app for anyone who's opened Windows Settings, seen **“Some settings are managed by your organization,”** and wondered who changed their personal PC. WPI helps you find the rule behind a locked setting, see whether it affects your account or the whole computer, and undo supported local changes with a backup.

### *No installation is needed.Opening the app starts a read-only scan.*

---

**Find out why a Windows setting is greyed out and whether you can change it.** Windows Policy Inspector is a portable Windows app for messages like “Some settings are managed by your organization” or “Task Manager has been disabled by your administrator.” It shows the rule behind a setting when Windows can identify it. For supported local rules, you can remove the restriction and keep a backup in case you want to undo the change.

**Download [Windows Policy Inspector](https://github.com/tech-salman/WPI/raw/refs/heads/main/Windows-Policy-Inspector.exe)**  

## Why does my personal PC say “managed by your organization”?

Windows calls a rule that controls a setting a **policy**. Imagine someone uses a setup tool to turn off Task Manager on a shared laptop. Windows saves that choice as a rule. Later, when you try to open Task Manager, Windows says an administrator disabled it. You can see that message on your own laptop, even if you've never signed in with a work or school account.

A rule can apply to **your Windows account**, the **whole PC**, or **one browser profile**. It can come from a local Group Policy, a setup or privacy tool, or a work or school management service. The message usually leaves out the detail you need most: *which rule controls this setting?* WPI checks several places Windows stores or reports these rules. That gives you a specific setting to investigate without having to edit the Windows Registry yourself.

## Find your problem

| What you see | What to look for |
| --- | --- |
| A Windows Settings page has disappeared | Search WPI for `SettingsPageVisibility`. This rule can hide individual pages or allow only a short list of pages to appear. |
| “Task Manager has been disabled by your administrator” | Search for `Task Manager`. Select the result to see whether the rule applies to your account. You can also search for `Command Prompt` or `Registry Editor` if one of those tools is blocked. |
| Microsoft Edge says “Sign-in is set to be disabled for your browser by policy” | Type `edge://policy` in Edge's address bar. Look for `BrowserSignin`. A value of `0` turns off browser sign-in. Search for that same name in WPI under **Local fixes**. |
| You can't open an InPrivate or Incognito window, visit a website, or install an extension | In **Tools → Open browser policy page**, choose your browser. Check the rules it lists for the affected feature or website, then search for that rule in WPI. |

## How to fix a locked setting

1. **Start in the account where you see the problem.** Open WPI and let it scan. **Applied policies** is the first view. It shows rules the scan could confirm are active.
2. **Find out what the rule does.** Search for a feature from the table above and click a result. **Scope** tells you who it affects. **Source** tells you where WPI found it. **Effect / status** helps you decide if it explains your problem.
3. **Choose exactly what to fix.** Click **Review local fixes**. Eligible items can already be checked. To change just one, choose **Tools → Uncheck all local fixes**, tick your item, then click **Fix checked**. WPI backs up the selected values before applying the change. Windows may ask for administrator permission for a computer-wide fix.
4. **Try the original setting again.** Reopen Settings or the affected browser. Removing a rule gives you back the ordinary choice when that rule was the cause. For example, after removing the Edge sign-in restriction, you can open Edge and sign in yourself. If you need to restart, save your work and choose **Restart PC…**, which appears after a successful change.

**To undo a fix**, open **Tools → Restore a backup…** on the same PC and select the backup from before the change. **Tools → Open backup folder** shows your saved backups.

## What if there is no fix or the message comes back?

**The scan shows no applied policies.** Open **Local fixes** to see whether WPI found a supported local setting. **Recorded evidence** shows saved values whose present effect is uncertain. **Coverage** tells you which sources Windows allowed WPI to read. If access was limited, **Tools → Scan as administrator…** can help. A greyed-out control can also depend on your Windows edition, hardware, or another setting.

**There is a work or school note at the top.** WPI displays the note when it detects a connection or signs of organization management. Otherwise the banner stays hidden. If your organization controls a rule, its management service can apply it again. Right-click the result and choose **Open policy source** for details, or use **Tools → Export scan report…** to save the findings for your administrator.

**The browser still says it's managed.** Check the policy page in the same browser profile where you saw the message. A second rule can keep the general management label visible even after your original problem is fixed. Edge and Chrome can also receive rules through a browser account. Export the policy list as JSON from `edge://policy` or `chrome://policy`, then choose **Tools → Read a browser policy export…** to inspect that profile's report in WPI.

## Which policies does Windows Policy Inspector support?

WPI reads Windows Group Policy, local policy files, Windows management settings, and browser policies for Microsoft Edge, Google Chrome, Brave, Chromium, and Firefox. **System reports** provides more detail on features such as AppLocker (which apps may run) and BitLocker (drive encryption). Some results are available for inspection only.

Version 1.1 includes **207 built-in local fix rules**. WPI can recognize more using the Windows policy templates already installed on your computer. On the test PC, those templates added **280**, for **487 supported fixes**. For your PC's total, open **Coverage → Local fix support**. For the settings you can actually change today, open **Local fixes**.
