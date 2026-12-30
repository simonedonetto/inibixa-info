# INIBIXA Mail privacy policy

English · [Italiano](PRIVACY.it.md) · [Español](PRIVACY.es.md)

Version of 30 December 2026, valid for INIBIXA Mail 1.8.2 and later.

This policy explains which data the INIBIXA Mail app for Windows processes, where the data is kept, who receives it and which rights you have. It is provided under Articles 12 and 13 of Regulation (EU) 2016/679 (GDPR).

## 1. Data controller

Simone Donetto, Italy (“the author”). Contact: [inibixa.privacy@gmail.com](mailto:inibixa.privacy@gmail.com).

The author is the controller for the data described in sections 5 and 6. The author carries out no processing of the data that stays on your PC or passes between your PC and the mail services: the author does not receive your mail and does not decide how it is used.

## 2. Summary

- The app runs on your PC and communicates directly with the mail services you connect.
- The author has no servers through which your mail passes. The author does not receive your messages, passwords or addresses, and cannot read them.
- The app contains no advertising, collects no statistics and does not track you.

## 3. Data kept on your PC

| Data | Where it is kept | Protection |
|---|---|---|
| Messages, drafts, addresses, signatures, settings | The app's archive | Encrypted |
| Attachments, downloaded or waiting to be sent | The app's folder | Encrypted individually |
| Account passwords, access authorizations, data key | Windows Credential Manager | Provided by Windows and tied to your Windows user account |
| Safety copies of accounts, drafts and outgoing mail | The app's folder | Encrypted |
| Technical error log | The app's folder | Not encrypted. It contains no message text, addresses or passwords and is never sent |

Encryption protects your data if someone takes the disk or uses another user account on the same PC. It does not protect your data from someone who uses your own Windows user account, or from malicious software that you run.

Encryption does not cover:

- **attachments you open** with another program, which stay in a temporary folder until the app is closed;
- anything you **save, print or copy**;
- **notifications**. Unless you change the setting, they only say that new mail has arrived. If you choose to show the sender and subject, this information is passed to Windows, which can show it even on the lock screen and keep it in the notification center. The message text never appears. You can change this in Settings › Notifications; the choice applies to later notifications, and those already received can be removed from the notification center;
- the working files of the **Windows web engine** (WebView2), which shows messages in private mode.

## 4. External communications

The app communicates only with the following parties.

- **The mail services you connect** (Apple, Google, Microsoft or others), to receive, send and organize your mail. The connection is always encrypted. These services receive what they receive from any email program, including your network (IP) address. While you write, the draft is also saved in the Drafts folder of your account, before you send it.
- **Microsoft's sign-in page**, if you connect an Outlook, Hotmail or Live account. You sign in through your browser, where the address you typed in the app is already filled in. The app does not see your password: it receives the account's address and an authorization to read and send your mail, which it keeps in Windows Credential Manager. You can revoke the authorization at any time on your [Microsoft account page](https://microsoft.com/consent).
- **The domain of your email address**, when you add an account from a service the app does not know. To find the right servers, the app asks the DNS service used by your PC about the part of the address after the @ sign and tries to connect to that domain over encrypted connections. This search does not transmit your full address or your password.
- **The sites that host the images in a message**, only if you choose to show them. Unless you change the setting, they are blocked, because they can reveal to the sender when and from where the message was opened.
- **The sites of the links you open**, including links to the INIBIXA Mail website. They open in your browser, which follows its own rules.
- **Microsoft**, from which the app is downloaded and updated through the Microsoft Store. The app is free: it requires no payment and checks no license.

Windows, WebView2 and the Microsoft Store belong to Microsoft, which may collect data on its own behalf under its own policies. INIBIXA Mail asks Windows not to report its crashes and, in the web engine, turns off address checking and the upload of error files.

When you close the window, the app can stay active next to the clock and continue to receive mail. You can turn this off in Settings › Notifications. Starting with Windows is off unless you choose it.

## 5. Data processed by the author

**The author receives no data from the app.** The data described in sections 3 and 4 stays on your PC or passes directly between your PC and the parties listed there.

**The Microsoft Store** gives the author aggregated data about downloads and usage. Microsoft may also show the author technical error reports collected by Windows, if they are enabled on the PC; the app asks Windows not to create them.

**Reviews.** If you publish a review in the Microsoft Store, the author sees the name you use in the Store, your country, the text, the rating, the date and the version of the app. The author uses this data only to read the review, reply and fix the defects you report, on the basis of the legitimate interest in doing so (Article 6(1)(f) GDPR). The author reads the reviews on Microsoft's site and makes no copies of them. Reviews and public replies are visible to everyone and stay in the Store for the time and under the rules set by Microsoft.

**Requests for help.** If you write to the author, the following rules apply.

| Item | Rule |
|---|---|
| Data processed | Your email address and the content of the messages you send to the author |
| Purpose | To answer you and, if necessary, to fix the defects you report |
| Legal basis | Requests from people who use or intend to use the app: Article 6(1)(b) GDPR. Other cases: legitimate interest in answering those who write and in fixing defects, Article 6(1)(f) |
| Retention | No more than 12 months from the last reply, or less if you ask for earlier deletion |
| Mail service provider | Google (Gmail), which hosts the author's mailbox. It may also process the data outside the European Union, under its own [policy](https://policies.google.com/privacy) and with the [safeguards for transfers](https://policies.google.com/privacy/frameworks) described there |

Writing to the author is optional; without an address, however, you cannot receive a reply. Please do not send passwords or other people's messages. The author discloses the data only to the provider named in the table and, where the law requires it, to the authorities. The author does not sell the data, makes no automated decisions and creates no profiles.

## 6. The INIBIXA Mail website

The website uses no cookies, collects no statistics and loads no content from other sites. It is hosted by Cloudflare, which, in order to show and protect the pages, processes the network address and technical data of visitors. It does so on the author's behalf, as a processor, under a [data processing agreement](https://www.cloudflare.com/cloudflare-customer-dpa/). For some purposes of its own, such as the security of its network, it acts as an independent controller. The purposes and retention periods are described in [Cloudflare's policy](https://www.cloudflare.com/privacypolicy/). For transfers outside the European Union, Cloudflare states that it is certified under the EU-U.S. Data Privacy Framework and applies the standard contractual clauses, as [described on this page](https://www.cloudflare.com/trust-hub/gdpr/). The author neither collects nor keeps data about visits. The legal basis is the legitimate interest in making the website available securely (Article 6(1)(f) GDPR).

## 7. Your rights

The following rights concern the data the author receives, described in sections 5 and 6. To exercise them, just write to the contact in section 1; it costs nothing and the author replies within one month. You can request:

- **access**: to know whether the author holds data about you and to receive a copy;
- **rectification**: to have incorrect or incomplete data corrected;
- **erasure**: to have your data deleted;
- **restriction**: to have the use of your data suspended, for example while its accuracy is being checked;
- **portability**: to receive, in a commonly used format, the data processed under Article 6(1)(b).

**Right to object.** Where the legal basis is legitimate interest, you can object to the processing at any time, on grounds relating to your particular situation. The author stops using that data, unless the author demonstrates compelling legitimate grounds that override your rights, or the data is needed to establish, exercise or defend legal claims.

**Complaints.** You can contact the supervisory authority of the country where you live, where you work or where you believe the infringement took place. In Italy it is the [Garante per la protezione dei dati personali](https://www.garanteprivacy.it).

For your mail, you exercise your rights with the service that hosts it: the author does not receive your mail and cannot view, correct or delete it.

## 8. Access to your data and deletion

You can consult your data directly in the app. Your mail is also available on the website of the service that hosts it. The files on the disk are encrypted and cannot be read outside the app.

To delete your data:

- **One account**: Settings › Accounts › Disconnect. This removes the account's mail, attachments and password from this PC. Nothing changes on the server.
- **All data**: Settings › Reading and privacy › Delete all data. Do this **before** uninstalling the app, because Windows removes the app's files but not the entries in Credential Manager.
- **One message, permanently**: deleting it from the trash also removes it from the server, and therefore from all your devices.
- **The access authorization**: revoke it on your Apple or Google account page, by deleting the app password, or on your Microsoft account page. The app cannot do this for you.

Deletion does not cover what is outside the app: files you saved or printed, attachments still open in other programs and data kept by the mail services. On an SSD, no program can guarantee that deleted data cannot be recovered with specialized tools.

## 9. Children

INIBIXA Mail is not directed at children and does not ask for the user's age.

## 10. Changes

If a new version of the app changes what is described here, this policy is updated before that version is published, with the new date.
