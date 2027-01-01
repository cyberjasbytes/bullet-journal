# 2027 Bullet Journal

I wanted to see a whole year of little things at a glance. How often did I get matcha? Which months did I work out the most? What did I take photos of along the way?

I put this on GitHub in a hurry because I wanted to use it on January 1. I deployed mine as a **private ChatGPT Site**. You can use the same design and pick your own trackers.

> **A quick privacy note**
> I use mine for everyday things like tracking matcha and workouts. **There’s no client-side encryption** in this template. Keeping your journal private limits who can open it, but the hosting service can still read the entries and photos you save. Downloaded backups are unencrypted too. Only log what you’re comfortable storing with your provider.

![A sample January page with pastel date circles, a matcha sticker and a pink bow](preview.svg)

## Start here

1. On a computer, [download the blank journal](https://github.com/cyberjasbytes/bullet-journal/releases/latest/download/bullet-journal-2027.html). Save **bullet-journal-2027.html** to Downloads and leave it closed. You’ll attach it as source code. You don’t need to install anything.
2. Pick **one** option below. Use a personal account you can also sign into on your phone. Work or school administrators may have access to managed accounts.
3. Wait until you have a private, saved copy in your account. Then [set it up and test it](#test-your-copy) before adding anything personal.

| Choose one | What to check first |
| --- | --- |
| [ChatGPT Sites](#chatgpt-sites) | This is what I used. You need access to Sites. |
| [Claude Artifacts](#claude-artifacts) | You need a new Artifact with personal storage. Try the phone test before committing to this option. |
| [Grok Bot Apps](#grok-bot-apps) | You need a paid plan with Cloud Agents in Grok Build. |

I haven’t personally tested the Claude or Grok setups. Features can vary by plan. If for some reason these don’t work, please ask your AI to help. There’s a [troubleshooting prompt](#if-you-get-stuck) below.

**Already seeing the name screen in the downloaded file?** Close it and follow one of the options below. That file saves only in the browser where you opened it. Hosting the file unchanged won’t sync anything. Earlier browser entries won’t transfer automatically.

## ChatGPT Sites

1. Open [ChatGPT](https://chatgpt.com/) and start a new chat. Choose **Work** if you see separate tabs.
2. Click **+** and attach **bullet-journal-2027.html**. Wait for its name to appear, then send the prompt below.
3. Open the deployed Site link. In **Share**, confirm only you have access. If you get a preview or a second HTML file, ask ChatGPT to finish deploying the private Site. [OpenAI’s Sites guide](https://help.openai.com/en/articles/20001339-creating-and-using-chatgpt-sites)

```text
@Sites Build and deploy my own private 2027 bullet journal website from the
attached HTML file. Use its actual code. Keep the layout, fonts, colors,
trackers, calendar views, stickers, photo memories and vision board.
Start with an empty journal. Keep the mobile layout and the name and tracker
setup screen. Let me personalize it on the deployed Site.

Keep the Site private to my account. Use ChatGPT sign-in and enforce owner
access on the server for every record, file and image request. Do not make
the Site public, invite anyone or allow anonymous access.

The template saves in the browser. Replace that behavior with persistent
server storage. Use the Site database for my name, tracker choices, entries,
settings, goals and page layouts. Use private Site file storage for photos,
custom stickers and uploaded images. Connect all create, read, edit and
delete actions to that storage. Keep private content out of the source
code, public assets and logs.

On each visit, load my saved journal first. Only show setup if the server
confirms I have no journal yet. If loading fails, offer Retry. Never replace
existing data with an empty journal. Confirm saves only after the server
accepts them and prevent an older tab from overwriting a newer change.

Keep the journal’s Back up and Restore controls working with the hosted
data, including photos. Require confirmation before replacing my data.

Test with harmless sample data. Verify that entries and photos survive
a refresh, load in a second signed-in session, and are inaccessible when
signed out. Remove only the test data you created. Leave my journal blank.

Deploy privately. Give me the private Site URL, explain where entries and
photos are saved, and tell me which checks passed and which I should do
myself. If private access or durable storage is unavailable, stop and tell
me what is missing. Do not deliver a browser-only copy as the finished Site.
```

Continue to [Test your copy](#test-your-copy).

## Claude Artifacts

1. Open [Claude](https://claude.ai/) on the web or desktop. Start a new chat, attach the blank HTML file and send the prompt below. If the file type is rejected, attach a copy with the extension changed from `.html` to `.txt`.
2. Open the new Artifact in your account. Keep it private. If Claude says you need to publish for storage to work, stop and ask for a new Artifact with personal storage.
3. Reopen that same Artifact from Claude. Don’t start another copy. [Claude’s storage guide](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them) lists the supported plans, a default limit of 100 MB or 25,000 records, and restrictions on image uploads. Photos can use that space quickly.

```text
Build a new private Claude Artifact from the attached blank HTML source.
Use the existing code, design, fonts, mobile layout, tracker fields, calendar
views, stickers, vision board, photo memories and one-time setup screen.

Replace browser-only saves with persistent personal Artifact storage.
Keep everything private to me. Never publish or use shared storage.
Save my profile, tracker choices, settings, entries, goals and layouts.
Use private persistent storage for photos and custom stickers. If you
cannot store images privately or support this on my plan, stop and explain.

Load saved data before showing setup. Only show setup on a confirmed first
visit. On a load error, offer Retry. Confirm changes only after saving and
prevent stale edits from overwriting newer ones. Preserve edit, delete,
Back up and Restore including photos. Ask before replacing saved data.

Use harmless test data to check saving and reopening. Remove only your test
data. Tell me how to reopen this same Artifact and what I need to verify on
my phone. Keep my journal data out of chat, source code and external services.
```

Continue to [Test your copy](#test-your-copy).

## Grok Bot Apps

1. Open [Grok](https://grok.com/) and start a chat with Grok Bot. Attach the blank HTML file and send the prompt below. If the Bot can’t read the file, ask how to import just the blank source into Grok Build.
2. Open the preview in the tray. Keep it empty. Confirm the app will require your sign-in and restrict access to you before choosing **Publish**. If checks fail, have the Bot fix them first.
3. In **Apps → your app → Access → Who can access**, choose **People you invite** and leave the invite list empty. Verify only you have access. Save the live app link. [Grok Bot Apps guide](https://docs.grok.com/grok-bot/apps)

```text
Use a Grok Build Cloud Agent to build a private hosted app from the attached
blank HTML source. Use its actual code. Preserve the fonts, mobile design,
tracker fields, calendar views, stickers, photos, goals and one-time setup.

Require Grok Build sign-in and restrict every page, record and upload to me
on the server. No public or team access. Replace browser-only persistence
with the app’s Postgres database for my profile, trackers, settings, entries,
goals and layouts. Store photos and custom stickers privately, with an
ownership check on every read and write. Keep personal data out of source,
logs and public assets. If private storage or access is unavailable, stop.

Load saved data first. Show setup only if no saved journal exists. Offer
Retry on errors. Confirm saves after they succeed and prevent stale writes.
Keep edit, delete, Back up and Restore working with photos. Ask before
restoring. Test with harmless data, remove only your test records and tell
me what passed. Show me the preview and how to publish for my account only.
```

## Test your copy

1. **Check access first.** Open the private link in a signed-out window. You should get a sign-in prompt or access denied. If the journal opens, stop and fix access.
2. **Personalize it once.** In your signed-in copy, enter a nickname, keep Matcha selected and choose **Open my journal**. Go to **Contents → Food & drink → Matcha**. Pick a date, select **Iced latte**, attach a harmless photo and choose **Save entry**. Refresh and check both are still there.
3. **Check your phone.** Sign in with the same account and open the same link or Artifact. Your entry and photo should appear without repeating setup. Edit the test entry on your phone. Refresh on your computer and look for that edit.
4. **Delete the test entry** and check both devices. Bookmark the private link or keep using the same saved Artifact. If setup unexpectedly reappears, stop and ask for help before saving over anything.

## Where your journal lives

GitHub holds the blank template. Each person creates a separate copy in their own account. I don’t get your entries through this template. Ask your AI to confirm which storage it actually connected and how it protects uploaded files.

- **ChatGPT Sites** uses a Site database for entries and settings and private Site file storage for uploads when configured as above.
- **Claude** keeps records in the Artifact’s personal storage. Verify that image uploads persist in your account.
- **Grok Build** uses the app’s Postgres database. Have the Bot identify the private storage it used for photos before you add any.

Keep the journal private and turn on multi-factor authentication. Share the blank template with friends. Editors may be able to read stored data or change how the app handles it. Keep medical records, payment card details, passwords and travel documents out of the journal. [OpenAI’s rules for Sites](https://help.openai.com/en/articles/20001337-understanding-responsibilities-for-your-chatgpt-sites)

Use **Contents → Settings & backup → Back up** periodically. Treat the exported JSON as an unencrypted copy of your entries and photos. Save it in an encrypted location. **Restore** replaces the destination journal. Rolling back Site code won’t recover deleted records or photos.

## If you get stuck

Paste this into the chat that built your journal. Describe the failed step without sending your actual journal, backup or personal photos.

```text
Help me finish setting up my private journal. I got stuck at [step].
I expected [what should happen] and saw [what happened]. Check my plan,
access settings and storage. Fix the existing copy without deleting or
overwriting my data or making it public. Tell me exactly what to click next.
```

## Make it yours

| I want to… | Where to go |
| --- | --- |
| Change my name, add a page or hide one | **Contents → Name & pages**. Hidden pages keep their past entries in **All entries**. |
| Rename a section or tracker | **Contents → Rename sections** |
| Change a page color or add stickers | Open the tracker and select **Edit tracker** or **Decorate**. |
| See how often something happened | Open one tracker and switch between **Month**, **Quarter** and **Year**. **All entries** combines your trackers. |
| Keep a photo diary | Attach photos as you log. Look back in the monthly photo pocket or open **Contents → Photo memories** for the year. |
| Celebrate a goal | Add a picture and goal to **Vision board**. When it happens, choose **Mark accomplished** to record the milestone. |

Built-in trackers have their own fields. A new page you type in starts with a calendar and notes.
