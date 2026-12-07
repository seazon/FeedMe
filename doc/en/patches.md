### 4.13.2
###### 2026-12-7
- [fix] Fixed the issue where Android 17 cannot access self-built services on the intranet. (#293)

### 4.13.1
###### 2026-12-6
- [new] Added a minimalist layout. (#281)
- [optimize] Improved podcast download support. (#174)
- [optimize] The article list widget now supports opacity settings.
- [fix] Fixed an issue where read articles remained visible after using “Mark All as Read.” (#209)
- [fix] Fixed an issue where HTTP images did not display on HTTPS pages. (#288)
- [fix] Fixed a time parsing error.
- [other] Other UI optimizations and minor bug fixes.

# 4.13.0
###### 2026-11-28
- [new] Reading review page. (top of sidebar)
  - Google Drive sync supported.
- [new] Podcast download manager. (under sidebar playlists)
  - Hide entry: `Settings` - `Interface` - `Custom Nav Items`.
- [new] Custom app icons: `Settings` - `Custom` - `App Icon`.
- [optimize] Online audio caching.
  - Clear cache: `Settings` - `Cache` - `Clear Cache` - `Other cached podcasts`.
- [optimize] One-click copy Feed URL in subscription setting dialog.
- [optimize] Player indicator for stream / local audio.
- [optimize] Tap notification controls & widget to open player.
- [fix] Cursor drag scrolling broken in input fields.
- [fix] UI not refreshing after saving prompts.
- [fix] No sound for partially downloaded audio.
- [other] Minor UI tweaks.

### 4.12.10
###### 2026-11-22
- [fix] Feed layout no longer resets after sync. (#262)
- [fix] Feed settings reset now takes effect. (#285)
- [fix] Action bar stays visible after tapping a link. (#282)
- [fix] Fix auto-refresh of the current article after sync. (#254)
- [other] Minor UI improvements.

### 4.12.9
###### 2026-11-13
- [fix] Fixed an issue where Local RSS synchronization does not work. https://github.com/seazon/FeedMe/issues/277
- [fix] Fixed the issue where YouTube video cannot be played. https://github.com/seazon/FeedMe/issues/276
- [fix] Fixed the issue where `Mark read 1 day ago` and `Mark read 1 week ago` failed.
- [other] Other UI optimization.

### 4.12.8
###### 2026-11-9
- [fix] Fixed an issue where extra categories were created for no reason. https://github.com/seazon/FeedMe/issues/266
- [fix] Restore the deleted `Interface`-`Mark Read` setting. https://github.com/seazon/FeedMe/issues/274

### 4.12.7
###### 2026-11-7
- [optimize] After reopening the app, the category directory will remain in its last expanded state. https://github.com/seazon/FeedMe/issues/242
- [optimize] Optimize Mobilizer related prompts in `Feed Settings`. https://github.com/seazon/FeedMe/issues/273
- [fix] Fixed the issue where local RSS import into OPML files failed. https://github.com/seazon/FeedMe/issues/269
- [fix] Fixed the problem that the check status of `Settings`-`Service`-`System Sharing` is not updated and multiple identical entries appear repeatedly in the action bar.
- [fix] Fixed the issue the click on refresh tips popup will penetrate and accidentally touch the underlying content. https://github.com/seazon/FeedMe/issues/271
- [other] Other UI optimizations and minor bug fixes.

### 4.12.6
###### 2026-10-30
- [optimize] The category list stays expanded when returning to the app after temporarily exiting. https://github.com/seazon/FeedMe/issues/242#issuecomment-6067114242
- [optimize] Added a Card layout for the image view; the image area is hidden when no image is available. https://github.com/seazon/FeedMe/issues/263
- [fix] The star (favorite) icon now uses the accent color. https://github.com/seazon/FeedMe/issues/264

### 4.12.5
###### 2026-10-25
- [optimize] Improved feed title color display. https://github.com/seazon/FeedMe/issues/255
- [fix] Fixed unread articles being marked as read on Folo category pull-to-refresh. https://github.com/seazon/FeedMe/issues/250
- [fix] Fixed images not displaying due to escaped characters in URLs. https://github.com/seazon/FeedMe/issues/253
- [other] Removed `Embedded` option from `Settings` - `Services` - `AI`.
- [other] Other UI optimizations and minor bug fixes.

### 4.12.4
###### 2026-10-18
- [new] `Settings`-`Service`-`AI` adds `Embedded`, supports Android AICore, no need to download model, supports device viewing: https://developers.google.com/ml-kit/genai#prompt-device
- [fix] Fixed the problem that the menu of the picture browsing page is not displayed. https://github.com/seazon/FeedMe/issues/249
- [other] Some crash fixes.

### 4.12.3
###### 2026-10-12
- [fix] Fixed crash on opening image block dialog.

### 4.12.2
###### 2026-10-11
- [optimize] Users can customize whether to use GPU or CPU accelerator.
- [fix] Fixed "Can not find OpenCL library on this device" issue. https://github.com/seazon/FeedMe/issues/243#issuecomment-6018788859
- [fix] Fixed the issue where layout settings become invalid after restarting the application.
- [fix] Fixed the problem of keyboard shortcuts not working.
- [fix] Fixed the issue where the pop-up dialog box does not display the URL when long pressing the URL. https://github.com/seazon/FeedMe/issues/244#issuecomment-6028547337
- [other] Other UI optimizations and minor bug fixes.

### 4.12.1
###### 2026-10-7
- [fix] Fixed the problem of deleting the model but not deleting the cache. https://github.com/seazon/FeedMe/issues/243#issuecomment-6018788859
- [fix] Fixed the issue of failure to open the browser. https://github.com/seazon/FeedMe/issues/245
- [other] Other UI optimizations and minor bug fixes.

# 4.12.0
###### 2026-10-6
- [important‼️] A large number of updates have been made at the code level (all Java codes are converted to Kotlin, and 99% of the UI uses Compose). If you find that existing functions are not working properly, please provide feedback in time and we will fix it as soon as possible.
- [new] `Settings`-`Service`-`AI` In addition to setting up the Cloud AI API, it also adds support for local AI models, allowing you to use AI capabilities without a network.
- [new] `Settings`-`Interface` adds `Layout Settings` to set different layouts for different content.
- [new] Added `FeedMe Neo` mobilizer, which uses different technologies to capture full text and supports account login to access content which requires authentication.
- [new] `Settings`-`Backup` adds starred entries to export to CSV, JSON and Markdown file. https://github.com/seazon/FeedMe/issues/176
- [new] Supports two-way synchronization of Feed layout for Folo. https://github.com/seazon/FeedMe/issues/234
- [new] The `View` menu of the article list adds the option of `Show Author`. The author is not displayed by default.
- [new] `Settings`-`Interface` adds the option of `Keep Groups Expanded`. https://github.com/seazon/FeedMe/issues/242
- [optimize] AI summary supports streaming output to reduce waiting time.
- [optimize] Optimize cache cleaning, which can clear more cached images and display the size of some cached data.
- [optimize] The chapter dialog in the player page now highlights the currently playing chapter.
- [fix] Fixed the issue where sharing on WeChat fails when retrieving pictures fails.
- [fix] Fixed the problem of failure to share Karakeep. https://github.com/seazon/FeedMe/issues/236
- [other] Rewrite the code of the settings page and multiple dialogs.
- [other] Other UI optimizations and minor bug fixes.

### 4.11.2
###### 2026-9-22
- [optimize] Optimize the pull-up experience and add the `Show next feed/category` option. https://github.com/seazon/FeedMe/issues/214
- [optimize] Add accent color `Exact Color` switch in `Theme` settings. https://github.com/seazon/FeedMe/issues/230
- [other] Other UI optimizations and minor bug fixes.

### 4.11.1
###### 2026-9-13
- [fix] Fixed the issue of escape characters in AI summary. https://github.com/seazon/FeedMe/issues/228

# 4.11.0
###### 2026-9-12
- [new] Audio playback refine
  - Rewritten player UI with better large-screen adaptation.
  - Unified audio playback notification.
  - Fixed an issue where the next episode did not auto-play after the current one ended.
  - Fixed an issue where the playlist was lost.
- [new] Premium feature: Full-article translation on the article page.
- [new] Premium feature: Added Sepia and Solarized themes.
- [optimize] Added option to globally disable image downloads. https://github.com/seazon/FeedMe/issues/227
- [optimize] Added support for caching article summaries.
- [fix] Fixed incorrect image display order in articles. https://github.com/seazon/FeedMe/issues/164
- [other] Various UX improvements and minor fixes.
- [other] Refactored code for the image viewer, built-in browser, and multiple dialogs.

### 4.10.3
###### 2026-9-5
- [optimize] Add the setting item of pull-up mark as read, go to `Settings`-`Control`-`Pull up to Mark Read`. https://github.com/seazon/FeedMe/issues/214
- [optimize] Add `unlimited` option to local cache. https://github.com/seazon/FeedMe/issues/217

### 4.10.2
###### 2026-8-29
- [optimize] Article list now supports marking articles as read by pulling up from the bottom.
- [optimize] Added a scroll indicator to the article list.
- [optimize] Optimized article preloading in the article list to ensure sufficient content for pagination. https://github.com/seazon/FeedMe/issues/215#issuecomment-5432205618
- [fix] Fixed an issue where swiping in the article view would incorrectly mark previous articles as read. https://github.com/seazon/FeedMe/issues/220
- [fix] Fixed an issue where hidden menu items were still displayed in the menu bar. https://github.com/seazon/FeedMe/issues/221#issuecomment-5380594511

### 4.10.1
###### 2026-8-21
- [new] New option: Whether to display more entries in the article list in `Settings` - `Interface` - `Show More Items When Width Allows`. https://github.com/seazon/FeedMe/issues/216
- [optimize] The synchronization completion prompt has been moved to the bottom. https://github.com/seazon/FeedMe/issues/202
- [fix] Fixed an issue with inaccurate page turning. https://github.com/seazon/FeedMe/issues/215
- [fix] Fixed an issue with the bottom action bar being too small. https://github.com/seazon/FeedMe/issues/218
- [fix] Fixed an issue where pull-to-refresh was unavailable when the article list was empty.
- [fix] Fixed some crash issues.

# 4.10.0
###### 2026-8-7
- [new] Displays more content in the article list when there is sufficient width (applies to all layouts except `Notifications` and `Social Media`).
- [new] Added a setting under `Interface` to control the aspect ratio of the article detail view; this setting also applies to the `Subscriptions` and `Explore` pages. https://github.com/seazon/FeedMe/issues/200
- [new] Added support for DPlayer. https://github.com/seazon/FeedMe/issues/207
- [new] Podcast chapter parsing now supports streaming and reading chapter information from Show Notes.
- [new] Added an option under `Controls` to disable horizontal swiping on the article detail page.
- [optimize] Adjusted the `Notifications` layout to display more items. https://github.com/seazon/FeedMe/issues/181
- [optimize] The `Card` layout now displays up to 7 lines for titles and supports showing summaries. https://github.com/seazon/FeedMe/issues/159#issuecomment-5093209716
- [optimize] Enhanced security for sending FreshRSS authentication credentials. https://github.com/seazon/FeedMe/issues/168
- [fix] Fixed an issue where the last item would not play.
- [other] Rewrote the code for the Subscriptions page, Explore page, Highlighter page, and several dialogs.
- [other] Removed the statistics page.
- [other] Various UI improvements and minor bug fixes.

### 4.9.16
###### 2026-8-7
- [fix] Fixed an issue where previously read items remained visible after marking all items as read. https://github.com/seazon/FeedMe/issues/209

### 4.9.15
###### 2026-7-26
- [fix] Fixed the issue where the read and star status of the menu bar were not updated when switching articles.
- [fix] Fixed some crash issues.

### 4.9.14
###### 2026-7-22
- [fix] Fixed the issue where feed/web cannot be switched on the article details page. https://github.com/seazon/FeedMe/issues/201#issuecomment-5013273961
- [fix] Fixed database issue on some devices.
- [others] Other UI optimizations.

### 4.9.13
###### 2026-7-18
- [fix] Fixed an issue where web pages would not display correctly after loading. https://github.com/seazon/FeedMe/issues/201
- [fix] Fixed an issue where certain text fonts did not match the system font.
- [fix] Fixed an issue where text link tags in the social layout would not display correctly under specific circumstances.
- [other] Rewrote the highlight tag editing dialog and the synchronization dialog.
- [other] Adjusted the widths of the article list and detail view; they now each occupy half the space.
- [other] Other UI improvements.

### 4.9.12
###### 2026-7-16
- [fix] Fixed the problem of mismatched articles when switching articles on the article details page and returning to the article list page. https://github.com/seazon/FeedMe/issues/189
- [fix] Fixed the problem that the feed management bottom sheet cannot be opened on the article list and article details page.
- [fix] Fixed the crash issue of the article list page in some cases. https://github.com/seazon/FeedMe/issues/195
- [fix] Show Action bar when switching articles. https://github.com/seazon/FeedMe/issues/196
- [other] Other performance and UI optimizations.

### 4.9.11
###### 2026-7-14
- [fix] FAB does not need to be displayed when split action bar is enabled.
- [fix] Fixed the problem that the bottom menu height is too small.
- [fix] Fixed the overlapping problem of bottom menu and bottom navigation bar. https://github.com/seazon/FeedMe/issues/180#issuecomment-4962012415

### 4.9.10
###### 2026-7-12
- [optimize] Optimize reading time. https://github.com/seazon/FeedMe/issues/188
- [fix] Fixed the problem that the article list cannot be refreshed when it is empty. https://github.com/seazon/FeedMe/issues/180#issuecomment-4934758822
- [fix] Fixed the issue where the currently selected feed is not displayed in the sidebar after marking it as read. https://github.com/seazon/FeedMe/issues/190
- [fix] Fixed the problem that the title is not updated when searching.

### 4.9.9
###### 2026-7-10
- [optimize] Optimize the sliding smoothness of the article list.
- [optimize] Caching the scroll position of articles. https://github.com/seazon/FeedMe/issues/180#issuecomment-4884672544
- [optimize] Social media layout supports links.
- [optimize] When sliding the list up and down in the article list, it is now less likely to trigger the left and right sliding of the list items.
- [optimize] When the list is empty, you can still pull down to refresh. https://github.com/seazon/FeedMe/issues/180#issuecomment-4887250458
- [optimize] Optimize the problem of unclear text when the visual widget has no picture.
- [optimize] Other minor UI detail optimizations.
- [fix] Sometimes there will be a few things left as read, and there will be no response when clicking to mark them all as read. https://github.com/seazon/FeedMe/issues/186
- [fix] Fixed the issue where marking read did not automatically jump to the next feed.
- [fix] The problem that the widget marked as read cannot be updated if it encounters an article that remains unread.
- [fix] Fixed the issue where all fluorescent labels in the sidebar are selected.

### 4.9.8
###### 2026-7-5
- [optimize] Removed the behavior where the first item in the article list is selected by default.
- [fix] Fixed an issue where widget images failed to display in certain scenarios. https://github.com/seazon/FeedMe/issues/137
- [fix] Fixed an issue where clicking an article in the widget failed to open it under certain circumstances. https://github.com/seazon/FeedMe/issues/128
- [fix] Fixed an issue where the UI did not refresh synchronously after marking as read.
- [fix] Fixed an issue where menu functions were unresponsive (e.g., AI summary in article list, page navigation).
- [fix] Fixed an issue where the article page did not refresh after switching to dark mode.
- [fix] Fixed several minor UI and interaction issues.

### 4.9.7
###### 2026-7-3
- [fix] Fixed an issue where the wrong article would open. https://github.com/seazon/FeedMe/issues/160#issuecomment-4861429918
- [fix] Fixed an issue where the article list did not remember the scroll position. https://github.com/seazon/FeedMe/issues/180#issuecomment-4872091347
- [fix] Fixed some minor issues.

### 4.9.6
###### 2026-7-3
- [fix] Fixed the problem of rapid flashing when sliding to the bottom when `auto mark read` is turned on. https://github.com/seazon/FeedMe/issues/160#issuecomment-4866625955
- [fix] Fixed the problem that `Interface`-`Layout` does not work. https://github.com/seazon/FeedMe/issues/181#issuecomment-4863699955
- [fix] Fixed FAB position, and restored shape and color. https://github.com/seazon/FeedMe/issues/182
- [fix] Display the count in the title bar of the article details page. https://github.com/seazon/FeedMe/issues/184

### 4.9.5
###### 2026-7-2
- [important‼️] Rewrite the code for the article list and article details page. If you find that existing functions are not working properly, please provide feedback in time and I will fix it ASAP. https://github.com/seazon/FeedMe/issues/180
- [new] Add padding settings in the view dialog of the article list.

### 4.9.4
###### 2026-6-29
- [fix] Fix show next feed not working issue. https://github.com/seazon/FeedMe/issues/161

### 4.9.3
###### 2026-6-21
- [fix] Fix TTRSS API error. https://github.com/seazon/FeedMe/issues/177

### 4.9.2
###### 2026-5-13
- [optimize] Update Simplified Chinese.
- [fix] Fix Gemini API call failed error for preview model. https://github.com/seazon/FeedMe/issues/165

### 4.9.1
###### 2026-5-8
- [fix] Fix the issue where marking read will return to top. https://github.com/seazon/FeedMe/issues/160
- [fix] Fix the issue that the next node cannot be displayed when marking all read. https://github.com/seazon/FeedMe/issues/161
- [fix] Stop translate title which is empty.
- [fix] Fix some tiny issues.

# 4.9.0
###### 2026-5-5
- Sidebar Changes
  - [new] Added view filter bar in the sidebar (purchase to unlock: `Orange`). No filter by default, displays all content. https://github.com/seazon/FeedMe/issues/117
  - [new] Added Custom Navigation Items under `Settings` - `Interface`, allowing you to hide certain sidebar items: `Playlist`, `Tags`, `Highlighter`, `View Filter Bar`. https://github.com/seazon/FeedMe/issues/113
  - [new] Long press the feed in the sidebar to set it directly.
- Article List
  - [optimize] Updated layout naming:
    - `Article`: Use for text-dominant content; legacy equivalent: `List`.
    - `Social`: Use for social media content (usually no title); legacy equivalent: `Twitter`.
    - `Audio`: Use for podcast content, with buttons for download, add to playlist and play; legacy equivalent: `Podcast`.
    - `Image`: Use for image-focused content; legacy equivalent: `Visual`.
    - `Video`: Use for video-focused content; legacy equivalent: `Video`.
    - `Notification`: For frequently updated feeds or quick title browsing; legacy equivalent: `Minimal`.
  - [optimize] Removed the `Card` layout.
  - [optimize] Improved image display in article list. More images can now be shown, and list images will also display correctly when entering the article detail page.
  - [fix] Fixed display issue of the download button in podcast layout.
- AI
  - [new] Added AI Summary for article list to summarize current feed contents (purchase to unlock: `Kiwi`). Only summarizes the first 50 articles when there are more than 50 entries.
  - [optimize] Set `enable_thinking=false` in AI API settings.
- Feed Management
  - [new] Added sourcefeed support for smart feed detection.
  - [optimize] Added layout settings on add/edit feed page; uses article layout by default, multi-select for categories is no longer supported.
  - [fix] Enabled feed editing for Folo, and fixed incorrect feedId parameter when editing Folo subscriptions. https://github.com/seazon/FeedMe/issues/152
  - [fix] Fixed URL parameter loss when opening Explore page after adding a subscription from feed source. https://github.com/seazon/FeedMe/issues/152
- In-App Purchase
  - [new] Add `Orange` to unlock the view filter feature.
  - [optimize] Redesigned and optimized the in-app purchase UI.
- [optimize] Unified UI style for partial bottom sheet dialog.
- [others] Refactored code for article list, feed management page, and feed add/edit interface.

### 4.8.6
###### 2026-4-17
- [fix] Fixed an issue where some feeds were marked as sync disabled but still continued to sync. https://github.com/seazon/FeedMe/issues/136
- [fix] Fixed unread fetch count overcounting issue.

### 4.8.5
###### 2026-4-6
- [optimize] update Dutch.
- [fix] Fix sync timeout issue of Folo.
- [fix] Fix crash issue while fetch favicon.

### 4.8.4
###### 2026-3-29
- [optimize] Load a more appropriate favicon. https://github.com/seazon/FeedMe/issues/134
- [optimize] Add test button for AI configuration dialog. https://github.com/seazon/FeedMe/issues/141
- [fix] Fix NAV side count can't update issue. https://github.com/seazon/FeedMe/issues/142
- [fix] Fix AI type can't change issue. https://github.com/seazon/FeedMe/issues/144
- [fix] Fix the issue of failure to download images in some cases.
- [fix] Fix some crash and tiny issues.

### 4.8.3
###### 2026-3-21
- [optimize] Updated German language.
- [optimize] Adjust the display when the widget function is locked.
- [optimize] Update the description text related to in-app payment.
- [optimize] Adjust the default theme to `Follow the system`.
- [Fix] Fix the problem of abnormal synchronization of stars. https://github.com/seazon/FeedMe/issues/135
- [Fix] Fix the issue where Folo cannot synchronize starred articles.
- [Fix] The `base url` in the AI configuration dialog is changed to `url`.

### 4.8.2
###### 2026-3-15
- [optimize] Support QWen, MiniMax, OpenAI.
- [optimize] AI model supports fill in manually.
- [optimize] New article layout: Video.

### 4.8.1
###### 2026-3-9
- [fix] Should not open IAB dialog when save non-custom AI.
- [fix] Fix trigger error of sync when launch.

# 4.8.0
###### 2026-3-6
- [new] New options for AI: GLM and Custom.
- [new] Custom prompt for AI.
- [new] Support save to Karakeep.
- [fix] Fix some crash and tiny issues.
- [other] New fruit: Kiwi, which can unload Custom AI and Custom prompt.

### 4.7.1
###### 2026-3-1
- [optimize] Optimize prompt. https://github.com/seazon/FeedMe/issues/127
- [optimize] Apply smart detect for local rss.
- [optimize] Add new host for Mastodon.
- [optimize] Show new emoji for subscribed user
- [fix] Fix paid feature still lock if only purchase grape.
- [fix] Fix text input field style.

# 4.7.0
###### 2026-2-22
- [new] Revamp explore page. https://github.com/seazon/FeedMe/issues/131
  - Smart detect
- [new] New widget: article vision. https://github.com/seazon/FeedMe/issues/131
- [optimize] Adjust widget background. https://github.com/seazon/FeedMe/issues/120

### 4.6.4
###### 2026-2-2
- [optimize] AI configuration improvement, need reset it. https://github.com/seazon/FeedMe/issues/127
  - Merge the configuration of AI translation and summary.
  - Support model selection.
  - Support Volcano Ark.
- [optimize] Add free trial tips for In-App Purchases.
- [fix] Fix In-App Purchases page crash issue for free user.
- [fix] RTL Text direction not correct on AI summary card. https://github.com/seazon/FeedMe/issues/64#issuecomment-3298471826
- [fix] Fix xml parser charset issue. https://github.com/seazon/FeedMe/issues/124

### 4.6.3
###### 2026-1-25
- [optimize] Article list and player widget improvement. https://github.com/seazon/FeedMe/issues/120
  - New option(`Settings`-`Custom`-`Dynamic Color`) to enable material you dynamic color, support Android 12+.
  - Fix image not show issue.
  - Fix article item not show issue.
- [optimize] Improve embedded X content. https://github.com/seazon/FeedMe/issues/119
- [optimize] Update Chinese.
- [fix] Fix some crash and tiny issues.

### 4.6.2
###### 2026-1-11
- [other] Revamp `In-app Billing` page and add subscription payment type. https://github.com/seazon/FeedMe/issues/115

### 4.6.1
###### 2026-1-4
- [fix] Hide `AI summary` layout in article page if key not set. https://github.com/seazon/FeedMe/issues/109#issuecomment-3707562538
- [fix] Hide `Feed Setting` menu in article list page for tag's article list.
- [fix] Fixed the problem of not displaying the AI summary after opening it again.

# 4.6.0
###### 2026-1-3
- [new] Show tag list in nav side. https://github.com/seazon/FeedMe/issues/71#issuecomment-3707037852
- [optimize] Add a button to trigger single AI summary. https://github.com/seazon/FeedMe/issues/109
- [optimize] Option for show refresh tips. https://github.com/seazon/FeedMe/issues/110
- [optimize] Custom share template also apply to 3rd party app. https://github.com/seazon/FeedMe/issues/100
- [fix] Fix Folo subscribe failed issue.
- [fix] Fix date parse issue. https://github.com/seazon/FeedMe/issues/97

### 4.5.16
###### 2025-12-8
- [optimize] Highlighter supports alphabetical sorting. https://github.com/seazon/FeedMe/issues/94
- [fix] Fix Gemini API not work issue. https://github.com/seazon/FeedMe/issues/96

### 4.5.15
###### 2025-12-7
- [optimize] Filter supports category. https://github.com/seazon/FeedMe/issues/87
- [optimize] Always show refresh list tips when sync is done.
- [fix] Fix InoReader missing some starred items. https://github.com/seazon/FeedMe/issues/93
- [fix] Fix 3rd-party app menu icon not displaying issue. https://github.com/seazon/FeedMe/issues/81

### 4.5.14
###### 2025-11-16
- [fix] Fix Folo search failed issue.
- [fix] Fix 3rd party app menu icon not display issue. https://github.com/seazon/FeedMe/issues/81
- [fix] Fix dropdown menu background issue. https://github.com/seazon/FeedMe/issues/82
- [fix] Fix some tiny issues.

### 4.5.13
###### 2025-9-12
- [optimize] Switching themes can update the widget's theme when the theme is set to follow system.
- [optimize] RTL enhancement. https://github.com/seazon/FeedMe/issues/64

### 4.5.12
###### 2025-8-29
- [optimize] RTL enhancement
  - If text has any RTL word, show as RTL. https://github.com/seazon/FeedMe/issues/64
  - Update some icon to support RTL direction, for example play icon.
- [fix] Fix Fever API sync issue. https://github.com/seazon/FeedMe/issues/68

### 4.5.11
###### 2025-8-22
- [optimize] Add Folo star and unstar API. https://github.com/seazon/FeedMe/issues/59
- [optimize] AI summary can be set separately for feeds or categories. https://github.com/seazon/FeedMe/issues/35
- [optimize] Increase the maximum number of subscriptions to 1000 for Local RSS.
- [fix] Fix lost keep unread state after sync. https://github.com/seazon/FeedMe/issues/61
- [fix] Fix automatic switching to dark mode not working issue. https://github.com/seazon/FeedMe/issues/57 https://github.com/seazon/FeedMe/issues/58

### 4.5.10
###### 2025-8-16
- [fix] Fix Fever sync issue. https://github.com/seazon/FeedMe/issues/53
- [fix] Re-supported chips for armeabi-v7a. https://github.com/seazon/FeedMe/issues/54
- [fix] Fix issue with Folo showing feeds with blank title.
- [fix] Fix issue that system tags were not hidden.
- [others] Remove Pocket.

### 4.5.9
###### 2025-8-10
- [fix] Fix sync issue.

### 4.5.8
###### 2025-7-27
- [fix] Fix The Old Reader subscribe API request timeout issue. https://github.com/seazon/FeedMe/issues/50

### 4.5.7
###### 2025-7-18
- [fix] Fix Feedly can't star issue. https://github.com/seazon/FeedMe/issues/44
- [fix] Fix sync related issue of Folo.
- [fix] Fix crash issue.

### 4.5.6
###### 2025-7-15
- [fix] Fix Fever auth failed issue.
- [fix] Fix FeedMe mobilizer return 406 issue. https://github.com/seazon/FeedMe/issues/41 

### 4.5.5
###### 2025-7-14
- [fix] Fix scroll is inaccurate and hide bar on wrong direction issue. https://github.com/seazon/FeedMe/issues/39
- [fix] Fix some Feedbin APIs not work issue.
- [fix] Fix Feedbin feed missing category issue.
- [fix] Fix feed/item incorrect display after log out and re-login.

### 4.5.4
###### 2025-7-10
- [fix] Fix crash issue. https://github.com/seazon/FeedMe/issues/38

### 4.5.3
###### 2025-7-9
- [others] Upgrade 3rd party libraries.

### 4.5.2
###### 2025-7-7
- [optimize] Show key required hint if no key set while use translator and summary feature.
- [optimize] Stop call AI summary if text less than 280.
- [fix] Fix can't switch to feed view on article page.
- [fix] Fix feed title rename issue.
- [fix] Fix link of document.
- [others] Upgrade 3rd party libraries.

### 4.5.1
###### 2025-7-2
- [new] Support subscribe and unsubscribe for Folo.
- [optimize] Support podcast RSS for Folo.

# 4.5.0
###### 2025-6-27
- [new] Support Folo. https://github.com/seazon/FeedMe/issues/24
- [new] Support AI summary on article page.
- [optimize] Article list title translation no need API key/token by default.

### 4.4.9
###### 2025-6-25
- [fix] Fix synchronization interrupted issue.

### 4.4.8
###### 2025-6-3
- [fix] Fix Local RSS synchronization failure issues. https://github.com/seazon/FeedMe/issues/30
- [fix] Fix crash issues.

### 4.4.7
###### 2025-5-18
- [fix] Fix GoogleReader and TTRSS synchronization failure and crash issues. https://github.com/seazon/FeedMe/issues/20

### 4.4.6
###### 2025-5-17
- [fix] Fix synchronization failure and crash issues. https://github.com/seazon/FeedMe/issues/20

### 4.4.5
###### 2025-5-16
- [optimize] Provide options for clean cache. https://github.com/seazon/FeedMe/issues/10 https://github.com/seazon/FeedMe/issues/13
- [fix] Fix synchronization failure and crash issues. https://github.com/seazon/FeedMe/issues/20

### 4.4.4
###### 2025-5-7
- [fix] Fix Fever synchronization failure and crash issues. https://github.com/seazon/FeedMe/issues/20

### 4.4.3
###### 2025-5-6
- [fix] Fix synchronization failure and crash issues. https://github.com/seazon/FeedMe/issues/20

### 4.4.2
###### 2025-5-6
- [fix] Fix TTRSS synchronization failure and crash issues. https://github.com/seazon/FeedMe/issues/20

### 4.4.1
###### 2025-4-30
- [fix] Fix a crash issue while login.

# 4.4.0
###### 2025-4-30
- [new] Article list title translation. https://github.com/seazon/FeedMe/issues/9
- [optimize] Update Spanish/Russian. https://github.com/seazon/FeedMe/issues/2
- [fix] Fix issue of time-consuming loading of articles. https://github.com/seazon/FeedMe/issues/14
- [fix] Webp image not show issue. https://github.com/seazon/FeedMe/issues/4

### 4.3.10
###### 2025-3-29
- [optimize] Update Spanish.
- [fix] Fix load web failed for WeChat Official Account link. https://github.com/seazon/FeedMe/issues/8
- [fix] Fix some tiny issues.

### 4.3.9
###### 2025-3-8
- [optimize] Update Chinese and German. https://github.com/seazon/FeedMe/issues/639#issuecomment-2609741358
- [fix] Fix sync never finishing issue. https://github.com/seazon/FeedMe/issues/778
- [fix] Fix crash issue. https://github.com/seazon/FeedMe/issues/809

### 4.3.8
###### 2025-2-22
- [new] New menu `Play list (title only)` on article list page.
- [optimize] New option to hide favicon. https://github.com/seazon/FeedMe/issues/444
- [optimize] Update article list max lines to 3 for widget.
- [fix] Fix widget image not display issue. https://github.com/seazon/FeedMe/issues/600
- [fix] Fix crash issues.

### 4.3.7
###### 2025-2-4
- [optimize] Image download and display logic update. https://github.com/seazon/FeedMe/issues/796
- [optimize] Display favicon in article list. https://github.com/seazon/FeedMe/issues/444
- [fix] Fix Thumbnails don't show in `Modern` and `Twitter` view. https://github.com/seazon/FeedMe/issues/795 https://github.com/seazon/FeedMe/issues/784
- [fix] Open image when tapping on image with link. https://github.com/seazon/FeedMe/issues/782 
- [fix] Fix missing widget rounded corners on some Android 15 devices.

### 4.3.6
###### 2025-1-8
- [optimize] New font: Atkinson Hyperlegible. https://github.com/seazon/FeedMe/issues/779
- [optimize] Play audio in FeedMe while tap audio icon in article page. https://github.com/seazon/FeedMe/issues/653
- [fix] Fix JSON Parse Error when syncing with Commafeed/Fever API. https://github.com/seazon/FeedMe/issues/695
- [fix] Fix crash issue.

### 4.3.5
###### 2024-12-2
- [fix] Fix `Settings`, `Explore` and `Subscriptions` isn't working on large screen. https://github.com/seazon/FeedMe/issues/772

### 4.3.4
###### 2024-12-1
- [fix] Fix crash issue on large screen. https://github.com/seazon/FeedMe/issues/772

### 4.3.3
###### 2024-11-30
- [optimize] Support Http proxy. https://github.com/seazon/FeedMe/issues/749#issuecomment-2439908378
- [optimize] Improve feed title color in dark theme. https://github.com/seazon/FeedMe/issues/767
- [optimize] Support customize Listen Note API token(for podcast search in `Explore` page) in `Settings` -> `Integrations`.
- [fix] Fix incorrect reading time issue. https://github.com/seazon/FeedMe/issues/761 / https://github.com/seazon/FeedMe/issues/764
- [fix] Fix Nav side count not update issue. https://github.com/seazon/FeedMe/issues/768

### 4.3.2
###### 2024-11-13
- [optimize] New option in feed settings to show/hide enclosure images of article. https://github.com/seazon/FeedMe/issues/170
- [optimize] Support for HTTP basic authentication. https://github.com/seazon/FeedMe/issues/345
- [fix] Fix crash issues.

### 4.3.1
###### 2024-10-20
- [optimize] Article list widget count configurable. https://github.com/seazon/FeedMe/issues/600
- [optimize] Display small image placeholder in article page. https://github.com/seazon/FeedMe/issues/740
- [fix] Fix article deeplink issue. https://github.com/seazon/FeedMe/issues/755 
- [fix] Fix podcast time parse error in player show note.
- [fix] Fix crash issues.

# 4.3.0
###### 2024-9-27
- [new] New widget: Article list.
- [optimize] Improve NAV panel on article detail page. https://github.com/seazon/FeedMe/issues/642
- [fix] Fix images are downloaded on mobile data despite setting Wi-Fi only option. https://github.com/seazon/FeedMe/issues/740
- [fix] Fix mark all read but still can see the items. https://github.com/seazon/FeedMe/issues/743
- [fix] Fix some integration app always show in menu. https://github.com/seazon/FeedMe/issues/729
- [fix] Fix E-Ink theme logic issue.

### 4.2.10
###### 2024-8-24
- [optimize] Add transparent touch area on article detail page to scroll up and down, only work for E-ink theme. https://github.com/seazon/FeedMe/issues/642
- [optimize] Share Template support author and date. https://github.com/seazon/FeedMe/issues/732
- [fix] Thumbnails switch should not display for `Modern` view. https://github.com/seazon/FeedMe/issues/728
- [fix] Optimize the lag when switching fragment on NAV side bar.
- [fix] Fix crash issues.

### 4.2.9
###### 2024-7-19
- [optimize] Optimize image loading logic to solve some issues:
  - Note: This version will affect the display of downloaded images. Please clear cache and resynchronize after updating the version for a better experience.
  - Speed up image show in article page. https://github.com/seazon/FeedMe/issues/721 
  - Fix image not show issue. https://github.com/seazon/FeedMe/issues/686 
  - Fix show first image when click any image issue. https://github.com/seazon/FeedMe/issues/379
- [fix] Fix RSS URL parse issue.

### 4.2.8
###### 2024-7-12
- [fix] Fixed selected category is expanded on Nav side.

### 4.2.7
###### 2024-7-11
- [optimize] Add `Anti-Accidental Touch` option in `Lab`. https://github.com/seazon/FeedMe/issues/720
- [fix] Fix not moves to the next feed/category while mark all read. https://github.com/seazon/FeedMe/issues/713
- [fix] Fix favicons not display issue. https://github.com/seazon/FeedMe/issues/714
- [fix] Remove Google Web Light mobilizer. https://github.com/seazon/FeedMe/issues/719
- [fix] Fix some tiny issues.

### 4.2.6
###### 2024-7-7
- [fix] Reduces the probability of crash. https://github.com/seazon/FeedMe/issues/718

### 4.2.5
###### 2024-7-4
- [fix] New option(Settings -> Lab -> disable Enable Browser JavaScript) to disable JavaScript to solve webview blank page issue temporary. https://github.com/seazon/FeedMe/issues/700
- [fix] Fix crash issue.

### 4.2.4
###### 2024-6-22
- [optimize] Show feed url in feed setting page.
- [fix] Fix crash while tap on NAV side.
- [fix] Fix icon non-clickable issue. https://github.com/seazon/FeedMe/issues/693#issuecomment-2145085680
- [others] Upgrade 3rd party libraries.

### 4.2.3
###### 2024-6-3
- [optimize] Support search by author and text. https://github.com/seazon/FeedMe/issues/703
- [optimize] Feed filter also works for article text. https://github.com/seazon/FeedMe/issues/672
- [optimize] Upgrade German. @IngoBN
- [fix] Fix incorrect expansion behavior when clicking on the NAV bar icon. https://github.com/seazon/FeedMe/issues/693
- [fix] Fix auto mark read not work for button navigation.
- [fix] Fix video can't play issue. https://github.com/seazon/FeedMe/issues/708
- [fix] Fix crash issue.

### 4.2.2
###### 2024-5-11
- [fix] Fix the issue of playing the article list content when using talkback tools on the article page.
- [fix] Fix image block not work issue. https://github.com/seazon/FeedMe/issues/701
- [fix] Fix WebView not support adjust layout in full screen mode when soft keyboard is visible .
- [fix] fix duplicate items in login screen. https://github.com/seazon/FeedMe/issues/688#issuecomment-2020040906

### 4.2.1
###### 2024-3-9
- [new] Add new option to disable auto marking as read. https://github.com/seazon/FeedMe/issues/531
- [optimize] Update Italian.
- [fix] Fix subscription issue. https://github.com/seazon/FeedMe/issues/683
- [fix] Fix crash and performance issue on subscription detail screen.

# 4.2.0
###### 2024-3-4
- [new] Support local RSS.
- [new] Add Miniflux service.
- [new] UI redesign.
  - Login screen.
  - Subscription list & detail screen.
  - New OPML feed selection dialog.
  - Move `Settings` - `Sync` - `Advanced` to subscription list screen.
- [new] Feedly support edit subscription.
- [optimize] FeedMe no longer responds to http/https URL intent from external app. https://github.com/seazon/FeedMe/issues/678
- [optimize] Add option(`Settings` - `Interface` - `Full Screen Playback`) to disable auto landscape when playing video in full screen. https://github.com/seazon/FeedMe/issues/661
- [optimize] Support Feedbin thumbnails. https://github.com/seazon/FeedMe/issues/646
- [optimize] Adjust video height. https://github.com/seazon/FeedMe/issues/675
- [optimize] Always show sync icon on NAV side. https://github.com/seazon/FeedMe/issues/682
- [optimize] Adjust sync loading indicator offset. https://github.com/seazon/FeedMe/issues/681
- [fix] Fix OPML import not work on Android 14.
- [fix] Other minor updates.

### 4.1.8
###### 2024-1-18
- [fix] Fix scrolling freezes issue when navigating previous or next articles. https://github.com/seazon/FeedMe/issues/671

### 4.1.7
###### 2024-1-5
- [fix] Fix crash issue.

### 4.1.6
###### 2023-12-31
- [fix] Fix the problem of exiting abnormally after video full screen. https://github.com/seazon/FeedMe/issues/665

### 4.1.5
###### 2023-12-07
- [optimize] Improve style for HTML code tag.
- [optimize] New option in `setting` - `control` to disable open image in article page.
- [fix] Fix wrong parsing in code tag. https://github.com/seazon/FeedMe/issues/659
- [fix] Fix some crash issues.

### 4.1.4
###### 2023-11-27
- [fix] Fix crash while play audio on Android 14.
- [fix] Fix the `Split Action Bar` description error. https://github.com/seazon/FeedMe/issues/660

### 4.1.3
###### 2023-11-12
- [fix] Fix LED color config issue. https://github.com/seazon/FeedMe/issues/654

### 4.1.2
###### 2023-11-9
- [optimize] Improve NAV side header layout.
- [optimize] Improve alert popup.
- [fix] Fix pre tag format issue. https://github.com/seazon/FeedMe/issues/652

### 4.1.1
###### 2023-10-23
- [fix] Upgrade lib version.

# 4.1
###### 2023-10-21
- [new] FeedMe Mobilizer Selector. https://github.com/seazon/FeedMe/issues/622
- [new] New widget: player widget.
- [optimize] `Settings` - `Interface` - `Layout`, more options for layout.
- [optimize] Update switch style.
- [fix] Fix image parser issue for FeedMe Mobilizer. https://github.com/seazon/FeedMe/issues/364

### 4.0.4
###### 2023-10-8
- [optimize] Include highlighter data in backup. https://github.com/seazon/FeedMe/issues/615
- [fix] Fix Feedbin mobilizer issue. https://github.com/seazon/FeedMe/issues/602 https://github.com/seazon/FeedMe/issues/577

### 4.0.3
###### 2023-10-6
- [fix] Fix not possible to set auto sync interval of 4 hours. https://github.com/seazon/FeedMe/issues/630
- [fix] Fix dark mode not work in built-in web browser.

### 4.0.2
###### 2023-9-15
- [optimize] Support set article list margin.
- [fix] Fix show side nav not working when launch. https://github.com/seazon/FeedMe/issues/612
- [fix] Fix sync on app start is not working issue. https://github.com/seazon/FeedMe/issues/607
- [fix] Fix back action wrong logic.

### 4.0.1
###### 2023-9-2
- [optimize] Adjust the minimum value of article page margin.
- [fix] Fix the problem that the page margin of the article is too large.
- [fix] Fix the problem of automatically scrolling to the last reading position when opening the app. https://github.com/seazon/FeedMe/issues/591
- [others] Remove AD.

### 4.0.0
###### 2023-8-30
- [fix] Fix failed to import/export OPML issue.

### 4.0.0-Canary-11
###### 2023-8-20
- [DE-BUFF] Show AD in article list.
- [optimize] Tips for add to ignore battery optimizations whitelist. https://github.com/seazon/FeedMe/issues/91#issuecomment-1683809364
- [optimize] Sync interval add new option: 10 minutes.
- [optimize] Disable `Compact Layout` will always show single screen. https://github.com/seazon/FeedMe/issues/556#issuecomment-1660290318
- [fix] Fix images are showed in music format. https://github.com/seazon/FeedMe/issues/364
- [fix] Fix bluetooth controls not work issue. https://github.com/seazon/FeedMe/issues/581
- [fix] Fix can't auto mark read when reach the bottom. https://github.com/seazon/FeedMe/issues/574

### 4.0.0-Canary-10
###### 2023-8-2
- [fix] Fix mobilizer not work issue. https://github.com/seazon/FeedMe/issues/567

### 4.0.0-Canary-9
###### 2023-8-1
- [new] Add compact layout option. https://github.com/seazon/FeedMe/issues/556
- [fix] Fix crash issue when update sync interval. If you upgrade from Canary 8, need update `Settings` - `Cache` - `Reading List` to avoid crash again. https://github.com/seazon/FeedMe/issues/561 
- [fix] Fix images are showed in music format. https://github.com/seazon/FeedMe/issues/364
- [fix] Fix menu bar disappears after switching from "Starred items" to "All items". https://github.com/seazon/FeedMe/issues/560
- [fix] Fix sidebar not clickable after exiting from fullscreen video. https://github.com/seazon/FeedMe/issues/554

### 4.0.0-Canary-8
###### 2023-7-29
- [optimize] Add option for flip percent.
- [optimize] New color picker for accent color and highlighter color.
- [optimize] Alert dialog button list vertically.
- [optimize] Show url in url dialog. https://github.com/seazon/FeedMe/issues/517#issuecomment-1629953259
- [optimize] Nav can close by swipe now. https://github.com/seazon/FeedMe/issues/546
- [optimize] Optimize the color of selected item. https://github.com/seazon/FeedMe/issues/538
- [fix] Fix can't mark read for double panel case. https://github.com/seazon/FeedMe/issues/543
- [fix] Always show tool bars when immersive off.
- [fix] Add bottom space for navigation bar. https://github.com/seazon/FeedMe/issues/553

### 4.0.0-Canary-7
###### 2023-7-14
- [optimize] Remember article position. https://github.com/seazon/FeedMe/issues/526
- [optimize] Better support for navigation bar if it shows at left or right of screen.
- [fix] Fix crash issue while share in built-in browser. https://github.com/seazon/FeedMe/issues/522#issuecomment-1605891128
- [fix] Fix can't load second page for article list. https://github.com/seazon/FeedMe/issues/542

### 4.0.0-Canary-6
###### 2023-6-22
- [fix] Fix large blank on article list. https://github.com/seazon/FeedMe/issues/532

### 4.0.0-Canary-5
###### 2023-6-21
- [fix] Fix action bar menus not show correctly. https://github.com/seazon/FeedMe/issues/517#issuecomment-1594359875
- [fix] Fix article list scroll automatically when back from other screen. https://github.com/seazon/FeedMe/issues/528

### 4.0.0-Canary-4
###### 2023-6-17
- [new] Click the feed title in article page to goto this feed's article list page. https://github.com/seazon/FeedMe/issues/523
- [optimize] Update immersive mode. https://github.com/seazon/FeedMe/issues/517#issuecomment-1590289087
- [fix] Fix Tiny Tiny RSS can't fetch unread items issue. https://github.com/seazon/FeedMe/issues/525
- [fix] Video stop play after rotate screen. https://github.com/seazon/FeedMe/issues/517#issuecomment-1586380529
- [fix] Fix crash issue while share to Wechat. https://github.com/seazon/FeedMe/issues/522#issuecomment-1593792701

### 4.0.0-Canary-3
###### 2023-6-15
- [fix] Fix the problem that the article page menu is not updated. https://github.com/seazon/FeedMe/issues/517#issuecomment-1589336638
- [fix] Fix pull-to-refresh not working. https://github.com/seazon/FeedMe/issues/517#issuecomment-1589351824

### 4.0.0-Canary-2
###### 2023-6-13
- [fix] Accent background color issue on article list. https://github.com/seazon/FeedMe/issues/517#issuecomment-1586292674
- [fix] The name and the actual function do not match for swipe left and right feature. https://github.com/seazon/FeedMe/issues/517#issuecomment-1587651850

# 4.0.0-Canary-1
###### 2023-6-11
#### New UI based on Material You
- Flattened cards, rounded corners *
- Accent color uses desaturated color in dark mode
- Launch icon support Material You (Android 13+)
#### Large screen adaptation
- Display different layouts according to screen size
- Keyboard shortcut support *
#### Audio
- Support direct streaming, no download required
- Audio support for skipping silence
- sleep time supports the end of a single episode
- Support playing searched, unsubscribed episodes
- Remove the star addition function in the player interface
- Podcast download configurable
#### Video
- Video supports full-screen playback
#### Subscribe
- When entering some website addresses, it will be automatically converted to rss addresses *
#### Other
- Mark read optimization
  - When long press to mark all read, more options will pop up (mark one day ago as read, mark one week ago as read)
  - Long press the article besides mark above as read, add mark below as read
- Remove the feature and setting item that the picture on the article page occupies the full width, and now it is always aligned with the text
- Optimize favicon display *
- Article Paragraph Table of Contents *
- New in-app payment item: Durian
- When the built-in browser opens an external link, there will be a prompt, and it can remember your choice. You can also reset it in Settings-Cache-Clear Default Action.

`*` indicates that the function is available, but it will continue to be improved in future versions
