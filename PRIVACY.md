# INIBIXA Mail privacy policy

English · [Italiano](PRIVACY.it.md) · [Español](PRIVACY.es.md)

Version of 30 December 2026, valid for INIBIXA Mail 1.7.0 and later.

Author and data controller for this policy: Simone Donetto, Italy. Contact: [inibixa.privacy@gmail.com](mailto:inibixa.privacy@gmail.com).

## In short

INIBIXA Mail is an email program for Windows. It works on your PC and talks directly to the mail services you connect. It has no servers of its own, shows no ads and collects no statistics. The author does not receive your mail, your passwords or your addresses, and cannot read them.

## What stays on your PC

| Data | Where | How it is protected |
|---|---|---|
| Messages, drafts, addresses, signatures, settings | The app's archive | Encrypted |
| Attachments, downloaded or waiting to be sent | The app's folder | Encrypted, one by one |
| Account passwords, sign-in consents, data key | Windows Credential Manager | By Windows, tied to your user account |
| Safety copies of accounts, drafts and outgoing mail | The app's folder | Encrypted |
| Technical error log | The app's folder | Not encrypted, with no message text, addresses or passwords. It is never sent |

Encryption protects you if someone takes the disk or uses another user account on the PC. It does not protect you from someone using your own Windows account, or from malicious software you run.

These are not covered by the encryption:

- an **attachment you open** with another program: it stays in a temporary folder until the app is closed;
- anything you **save, print or copy**;
- **notifications**: by default they only say that there is new mail. If you choose to show sender and subject, they are passed to Windows, which can show them even on the lock screen and keep them in the notification center. The message text is never included. You can change this, or turn notifications off, in Settings › Notifications. The choice applies to new notifications: those already received are cleared from the notification center;
- the working files of the **Windows web engine** (WebView2), which shows messages in private mode.

## Who the app talks to

- **The mail services you connect** (Apple, Google, Microsoft or another): to receive, send and sort your mail, always over an encrypted connection. They receive what they would receive from any email program, including your network address. While you write, the draft is also saved in the Drafts folder of your account, before you send it.
- **Microsoft's sign-in page**, if you connect an Outlook, Hotmail or Live account: you sign in there, in your browser, where the address you typed is already filled in. The app never sees your password: it receives the account's address and a permission to read and send your mail, and keeps it in Windows Credential Manager. You can withdraw it at any time on your [Microsoft account page](https://microsoft.com/consent).
- **The domain of your address**, when you add an account from a service the app does not already know: to find the right servers it asks the DNS service used by your PC about the part after the @ sign and tries to connect to that domain, over encrypted connections. This search does not send your full address or your password.
- **The sites that host the images in a message**, only if you choose to show them. They are blocked by default, because they tell the sender when and from where you opened the message.
- **The sites of the links you open**: they open in your browser, which follows its own rules.
- **Microsoft**: the app is downloaded and updated from the Microsoft Store. INIBIXA Mail is free: it asks for no payment and checks no license.

Windows, WebView2 and the Microsoft Store belong to Microsoft and may collect data on their own account, under their own policies. INIBIXA Mail asks Windows not to report its crashes, and turns off address checking and error file uploads in the web engine.

If you close the window, the app can stay active next to the clock and keep receiving mail. You can turn this off in Settings › Notifications. Starting with Windows is off until you choose it.

## What the author receives

From the app, nothing. From the Microsoft Store, the author receives aggregated data about downloads, usage and reviews. Microsoft may also show the author technical error reports collected by Windows, if they are enabled on your PC: the app asks Windows not to create them.

If you write to the author for help, your address and what you send are used only to answer you. The conversation is deleted within 12 months of the last reply, or sooner if you ask. Writing is your choice, but without an address the author cannot answer. Do not send passwords or other people's messages.

The author's mailbox is hosted by Google (Gmail), which processes those messages to provide the service and may do so outside the European Union, under its [policy](https://policies.google.com/privacy) and with the [safeguards for data transfers](https://policies.google.com/privacy/frameworks) it describes. The author does not pass your data to anyone else, and makes no automated decisions or profiles.

Legal basis: answering people who use or want to use the app (Article 6(1)(b) of Regulation (EU) 2016/679) and, in other cases, the legitimate interest in answering those who write and in fixing reported defects (Article 6(1)(f)). You can ask for access, correction, deletion, restriction and portability, and you can object, by writing to the contact above. You can also complain to your data protection authority; in Italy it is the [Garante per la protezione dei dati personali](https://www.garanteprivacy.it).

For the mail you read and write, the services that host it process data under their own policies.

## How to see your data

You read everything in the app: mail, drafts, signatures and settings. Your mail is also on your mail service's website. The files on disk are encrypted and cannot be read outside the app.

## How to delete everything

- **One account**: Settings › Accounts › Disconnect. This removes its mail, attachments and password from this PC. Nothing changes on the server.
- **Everything**: Settings › Reading and privacy › Delete all data. Do this **before** uninstalling: Windows removes the app's files, but not the entries in Credential Manager.
- **One message forever**: deleting it from the trash also removes it from the server, and so from all your devices.
- **The authorization**: delete the app password on your Apple or Google account page, or the permission on your Microsoft account page. The app cannot do this for you.

On an SSD, no program can guarantee that deleted data cannot be recovered with special tools.

## Children

INIBIXA Mail is not aimed at children and does not ask for age.

## Changes

If a new version changes what is written here, this page is updated before that version is released, with the date.
