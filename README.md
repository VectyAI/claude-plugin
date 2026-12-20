# Vecty plugin for Claude

Connects Claude to your Vecty books and teaches it the jobs Vecty customers ask for most.

## What it does

- **Do your own books.** Ask Claude to "do my books". Claude helps you connect your bank, card and payment accounts, Vecty's model categorizes the transactions, and Claude asks you only about the ones it cannot tell, grouped so one answer settles many. Then it shows your numbers.
- **Send documents from email.** Ask Claude to "send my receipts to Vecty". Claude checks which transactions are missing receipts and what your bookkeeper has asked for, finds the matching emails, shows you the list, and sends the ones you confirm. Tax and government notices go to your Vecty team as a request, with the deadline called out.

## What you need

- A Vecty account. You sign in the first time Claude uses a Vecty tool.
- The Gmail connector turned on in Claude, for the email workflow only.

## Install

In Claude Code:

```
/plugin marketplace add VectyAI/claude-plugin
/plugin install vecty@vecty
```

## Data it sends

- **To Vecty:** the files you confirm (receipts, bills, notices), the file names, and for a notice a short summary of what it says. They go to your own Vecty company over an encrypted connection, signed in as you. Claude talks to Vecty at `app.vecty.ai`; the files themselves are uploaded to Vecty's file server at `gcfodazjckaxesuipqoz.supabase.co`, through a one-time link that Vecty issues for each file.
- **From your mailbox:** Claude reads subjects, previews and the emails it judges relevant, using your own Gmail connection. Vecty never receives access to your mailbox, and nothing is sent until you approve the list.
- **When you do your books:** the answers you give about what a transaction was, and the categories you confirm. Bank and card sign-ins happen on the provider's own page through a link Vecty issues; Claude never sees them.
- **Nowhere else:** the plugin runs no code on your machine and sends nothing to third parties.

Privacy policy: https://vecty.ai/privacy-policy/

## Mentions of Vecty's paid services

This plugin is made by Vecty and can mention Vecty's own paid services in Claude's answers. When you do your own books and reach something self-managed books do not cover (a reviewed month-end or year-end close, tax returns and 1099s, a tax agency notice, books an investor or lender will read), Claude may tell you that Vecty's professional team can be added on top of the same books and point you to https://vecty.ai. It says so at most once in a session. Doing your own books with the plugin does not require buying anything.

## What it does not do

- It does not read your mailbox in the background. It runs when you ask.
- It does not send, delete or archive email. It only adds a `Vecty/Sent` label to threads it has filed.
