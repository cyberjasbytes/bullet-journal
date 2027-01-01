# 2027 Bullet Journal

I built this journal to see a year of little things at a glance. You can start with the same design, choose what you want to track and make it your own.

**Set up your own private ChatGPT Site first.** You’ll enter your name and pick your trackers on your private Site. After that, bookmark its link and use it on both your phone and computer.

![A sample January page with pastel date circles, a matcha sticker and a pink bow](preview.svg)

## Start here

You’ll need a computer for setup and a personal ChatGPT account with [access to Sites](https://help.openai.com/en/articles/20001339-creating-and-using-chatgpt-sites). Use the same account on your phone. In a work or school workspace, administrators may have access.

### 1. Get the blank template

[Download bullet-journal-2027.html](https://github.com/cyberjasbytes/bullet-journal/releases/latest/download/bullet-journal-2027.html). Save it to Downloads and leave it closed. This file is an attachment for the next step. You can skip the GitHub code, ZIP files and any installation.

If you already opened the file and saw the name screen, close that tab. Anything you entered there stays in that browser and won’t transfer automatically.

### 2. Attach it to a new ChatGPT chat

1. Open [ChatGPT](https://chatgpt.com/) on your computer and start a new chat. If ChatGPT shows separate tabs, choose **Work**.
2. Click **+**, choose the file upload option and select **bullet-journal-2027.html** from Downloads. Attach only the blank template. Leave out your personal photos, entries and backups.
3. Wait until you see the filename in the chat. Copy the entire prompt below, paste it into that same chat and send it.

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

### 3. Open your private link

1. Wait for ChatGPT to return the **deployed Site URL**. If you only get a preview, stay in that chat and ask ChatGPT to finish the private deployment using the instructions above.
2. Check **Share** and confirm the Site is private, with no added viewers or editors. Check that ChatGPT reports a connected database and private file storage. A URL by itself doesn’t confirm that syncing works.
3. Open the Site URL. Enter your name or nickname, select your trackers and choose **Open my journal**. For a quick test, keep Matcha selected. You can change the selection later.

### 4. Test the journal before using it

- **On your computer**, go to **Contents → Food & drink → Matcha**. Pick a date, select **Iced latte**, add a harmless sample photo and choose **Save entry**.
- **On your phone**, open the same Site URL and sign in to the same account. Your entry and photo should appear without repeating setup. Edit the entry on the phone, save and refresh the computer page. Check that the edit appears.
- **In a signed-out private window**, open the URL. You should be asked to sign in or denied access. No journal entries or photos should appear.

If a check fails, pause and tell ChatGPT which step failed in the original chat. Ask it to fix that same Site. If everything works, delete the test entry and **bookmark the Site URL on both devices**. Use that bookmark each time you journal.

## Where your journal lives

Each person sets up a separate Site in their own account. After the storage checks pass, the Site database holds your entries and settings. Private file storage holds your uploads. GitHub contains the blank template. The person who made the template does not receive your entries or get access to your Site through this setup.

- **Privacy.** Keep your Site private. Share this repository with friends so they can make their own copies. Keep sensitive information, including protected health information and payment card details, out of the Site. See [OpenAI’s Sites guidelines](https://help.openai.com/en/articles/20001339-creating-and-using-chatgpt-sites).
- **Backups.** Use **Contents → Settings & backup → Back up** periodically. Keep the exported JSON somewhere private. It can include your entries and photos and may be unencrypted. Restoring a backup replaces the destination journal. A Site code rollback won’t restore your records or photos.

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
