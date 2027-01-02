---
title: Privacy Policy
description: Privacy Policy for the VisionFocus Chrome Extension
---

# Privacy Policy

**Last updated: January 2, 2027**

This Privacy Policy explains what information VisionFocus, a Chrome extension provided by machina.gg ("we", "us", "our"), handles, how that information is used, and where it goes.

## Key Points

- Your settings and records are stored on your device, in Chrome's storage area for extensions
- Usage statistics are sent to Google Analytics 4 only if you agree. You can withdraw your consent at any time
- All features are free. VisionFocus itself never handles payment information

## Information We Collect

### Information Stored on Your Device

The following information is stored in Chrome's `chrome.storage.local`:

- **Registered sites**: the domains you block, allow, or track, when you added them, daily time limits, and settings for hiding parts of YouTube
- **Records for each site**: for each registered site, the time spent per day (the number of seconds its pages were visible), the number of times it was blocked, and the number of times you unblocked it
- **Schedules**: names, time ranges, days of the week, and the style to use
- **New tab display**: your goal text, supporting text, colors, fonts, backgrounds, saved styles, and background images you upload
- **Other settings**: notifications, the hold time for unblocking, password protection settings, whether you agreed to usage statistics and when you chose, when you closed the support prompt, and whether you opened the support page
- **Time limit notification records**: the domains of sites you were notified about and the date of the last notification for each, so that the same notification is not repeated on the same day
- **Information for usage statistics**: a random ID, session information, and the date the version and display language were last sent, stored only if you agree to usage statistics

Your password is stored as a hash (SHA-256), not as the original text.

The host name of the last blocked site and the reason it was blocked are kept in `chrome.storage.session` (temporary, in-memory storage) so that the block screen can show them. They are cleared when you close the browser.

### How Page URLs Are Handled

VisionFocus reads the URLs of the pages you open, within the extension, to decide whether to block them and to measure time spent. Time spent and block counts are saved only for registered sites. Nothing is recorded for sites you have not registered, or for allowed sites whose recording is turned off. Page URLs and page content are never sent outside your device.

### Usage Statistics Sent Only with Your Consent

VisionFocus asks whether you want to send usage statistics when you first open the popup or the settings page. Nothing is sent until you choose to allow it. If you agree, the following is sent to Google Analytics 4:

| When                                                                                                                                                                                                            | What is sent                                                                |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| While Chrome is running, at most once a day (based on your device's date)                                                                                                                                       | The extension version and display language (Japanese or English)            |
| When you add or remove a site on the block list, create a schedule or turn one on or off, create or apply a style, export a CSV file, upload a background image, download a wallpaper, or open the support page | The name of the feature you used                                            |
| When a background image upload fails                                                                                                                                                                            | The type of error                                                           |
| In all of the cases above                                                                                                                                                                                       | A random ID, a session ID (the time the session started), and a fixed value |

**What is not sent**: which sites you registered, blocked, or unblocked (including domain names and any value calculated from them), page URLs, browsing history, time spent, block counts, goal text, style names and images, schedule contents, and your password or its hash.

Because of how internet communication works, your IP address and information such as your browser type also reach Google when statistics are sent.

## How We Use Information

- **Information on your device**: used to block sites, apply time limits and notifications, display the new tab page, and show analytics and reports
- **Usage statistics**: used to understand which features are used, find problems, and decide which languages and versions to support, so that we can improve VisionFocus

We do not use this information to show ads or to determine creditworthiness, and we do not sell it.

## Who Information Is Shared With

VisionFocus does not send data to servers of our own. Information goes outside your device only in these cases:

- **Google (Google Analytics 4)**: if you agree to usage statistics, the items in the table above are sent. Google handles them under the [Google Privacy Policy](https://policies.google.com/privacy)
- **X**: when you press "Share to X" on the Analytics tab, an image of the chart is copied to your clipboard and the X posting page opens. The prepared text contains your total block count, your total time spent, and the domain name of your most blocked site, and it reaches X as soon as the posting page opens. You choose on X whether to post it
- **Google Forms**: opens when you press "Send us feedback" in Help. We receive what you enter and submit in the form through Google Forms
- **Buy Me a Coffee**: pressing the support button opens our support page. It never opens unless you press the button. Payment details are entered on Buy Me a Coffee and are not handled by VisionFocus

Once you open an external page, that service's own privacy policy applies.

## Compliance with Chrome Web Store Policies

VisionFocus's use of information received from Google APIs will adhere to the [Chrome Web Store User Data Policy, including the Limited Use requirements](https://developer.chrome.com/docs/webstore/program-policies/limited-use).

## Retention and Deletion

- **Records for each site**: records older than 365 days are deleted by a periodic process
- **Time limit notification records**: deleted by a periodic process after the date changes
- **Delete all records**: press "Reset" on the Analytics tab to delete all records of time spent, blocks, and unblocks, and all time limit notification records
- **Delete one site's records**: when you stop tracking a site on the Analytics tab, its records and its time limit notification record are deleted too. The same applies to sites that are no longer registered after you import a settings file. Removing a site from the block list alone does not delete them. If a site is blocked, remove it from the block list first, and then stop tracking it
- **Delete all data**: removing VisionFocus from Chrome deletes the data stored on your device. Files you have exported remain

## Your Choices

- **Withdraw consent to usage statistics**: turn off "Share anonymous usage statistics" under "Data & Privacy" on the Settings tab, and nothing more will be sent. The information stored on your device for usage statistics (the random ID, session information, and the date of the last send) is all deleted at the same time. If you agree again, a new ID is created. Statistics already sent are not deleted automatically when you turn this off
- **View and change**: you can view and change your registered sites, schedules, styles, and settings in the extension
- **Export**: use "Settings Backup" on the Settings tab to save your registered sites, schedules, styles, and settings as a JSON file. On the Analytics tab, you can save your records as CSV files

## Data Protection

- Data on your device is kept in Chrome's storage area for extensions. VisionFocus does not add its own encryption, so please keep other people from using your device and Chrome profile
- Usage statistics are sent over an encrypted connection (HTTPS)

## Age Restrictions

VisionFocus is not intended for children under 13.

## Policy Changes

When we change this Privacy Policy, we update this page and its "Last updated" date.

## Contact Us

If you have questions about this Privacy Policy, please contact us below. Anyone can read GitHub Issues, so please do not include personal information there.

- GitHub Issues: [https://github.com/machina-gg/vision-focus/issues](https://github.com/machina-gg/vision-focus/issues)
- Email: privacy@machina.gg
