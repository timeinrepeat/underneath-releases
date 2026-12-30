# UNDERNEATH

**Focus deeper. Discover more.**

A focus timer for Windows x64. Complete sessions to discover gemstones, track your streak and build a collection. Your session history stays on your PC.

[Visit the UNDERNEATH website](https://underneath-focus.considerateshrew1024.chatgpt.site)

## [Download the latest release](https://github.com/timeinrepeat/underneath-releases/releases/latest)

1. Open the latest release and choose the **UNDERNEATH-Setup** file ending in **.exe** under Assets. The JSON file is for the updater.
2. Run the installer. It is not Windows code-signed, so Windows may show an unknown publisher warning. You can compare the file's SHA-256 checksum with the one on the release page.
3. Launch UNDERNEATH and choose **Focus**. No GitHub account is needed.

Already installed an older version? Install version 1.4.0 or newer once to enable GitHub updates. Install over your existing copy to keep your local data. You can export your progress first in Settings.

## Updates and privacy

Starting with 1.4.0, UNDERNEATH checks GitHub Releases at startup and periodically while running. It shows patch notes and waits for your approval to install. Update prompts wait for your focus session to finish. You can also use **Settings → Software updates → Check for updates**.

Update checks contact GitHub for a small signed release file. Your focus history, app choices and website list are not sent. You can use the timer offline.

## Profile pictures • 1.8.0

Open **Account → Upload photo** and choose a JPG, PNG or WebP up to 10 MB. Adjust the crop, then choose **Save changes** or **Create account**. Only a small cropped copy is shared in encrypted friend messages. Select a gemstone and save to switch back. Both friends need 1.8.0 or later to see photos.

## Focus together • 1.7.0

1. Update both PCs. Open **Account** to choose your display name and picture. The account is optional and stays on this Windows profile. It has no cloud recovery.
2. Go to **Friends → Copy my code** and share it privately. Your friend pastes it into **Add a friend** and selects **Send request**. Check the code before accepting. Keep both apps online for delivery.
3. Use Flexible, Focus or Strict with **Block selected**. Pick your friend, choose **Focus together** and choose a duration. Your friend has five minutes to join. Keep your clocks synchronized.
4. You each get your own timer, local block lists and rewards. Shared timers cannot pause. Leaving early affects only your reward.

**Privacy** — Friends uses ntfy.sh to relay encrypted requests, profile updates, invitations and timer events. The relay sees connection metadata such as IP addresses, delivery topics, timing and message sizes. Use **Account → Go offline** to disconnect. Solo focus works without an account or internet.

## Browser extension • 1.6 and later

The Windows installer includes UNDERNEATH Focus for Brave, Chrome and Edge. You do not need a second download.

- **New profile** — In UNDERNEATH go to Settings → Browser extension → Copy folder path. Open brave://extensions, chrome://extensions or edge://extensions, enable Developer mode, choose Load unpacked and paste the folder path. Do this once per profile.
- **Upgrading from 1.5 or earlier** — Install the app update, then click Reload on the existing UNDERNEATH Focus extension once in each browser profile. Check Settings → Browser extension for the connected version.
- **Future updates** — Leave Developer mode enabled and keep the original extension folder in place. When UNDERNEATH installs a newer version, the browser will refresh the extension automatically after your session ends. If the browser is closed, open it while UNDERNEATH is running.

**Extra Focus in 1.6.1** — Open your browser before starting. Select your allowed websites and check that the confirmation shows your browser as connected.

Website blocking is optional. The extension checks tab addresses locally to enforce your rules. The desktop app receives the browser type and extension version for connection status.

## Extra Focus

Choose **Focus → Extra Focus**, add allowed apps and websites, then check the duration before starting. Extra Focus covers other supported desktop apps. There is no regular pause, reset or early finish. If you need immediate access, **Emergency unlock** in Focus or the tray ends the session and forfeits its reward. Windows system controls and accessibility tools remain available.

In every mode, closing the window during a session sends it to the tray. Quit becomes available again when the session ends.

### Allow only selected websites

1. Open **chrome://extensions** or **edge://extensions**. Follow the one-time setup above for each profile you use.
2. Keep that browser open. In Flexible, Focus or Strict choose **Allow only** on the Focus page. Extra Focus uses this rule automatically.
3. Select **Allowed sites** and add your domains. Subdomains are included. An empty list blocks all web pages in connected profiles.
4. Save any forms you have open before starting. Other web tabs are replaced with a focus page and reloaded when the session ends.

Website rules apply to HTTP and HTTPS tabs in profiles running the extension. Browser settings, other profiles and protected Windows apps may remain accessible. This is a personal focus aid.

## Optional blocking

Use **Focus → Choose apps to block** for Windows apps. For individual websites, use **Settings → Browser extension** and follow the instructions for Chrome or Edge. Keep your browser out of the whole-app block list if you want other tabs to stay available.

This repository hosts public downloads and release information only.
