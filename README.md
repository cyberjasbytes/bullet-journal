# 2027 Bullet Journal

**First, [download the blank journal](https://github.com/cyberjasbytes/bullet-journal/releases/latest/download/bullet-journal-2027.html) on your computer.** You only need the file called `bullet-journal-2027.html`. If the link doesn't start a download, open [Releases](https://github.com/cyberjasbytes/bullet-journal/releases/latest), expand **Assets** and select that file.

**Before you enter your name, choose where you want to keep your journal.** Pick one path. You can skip the other.

| How do you want to use it? | What to do with the download | Where your data lives |
| --- | --- | --- |
| [A. On one computer, including offline](#a-use-it-on-one-computer) | Double-click the file. No ChatGPT setup needed. | In the browser profile on that computer. |
| [B. On a phone and computer with sync](#b-use-it-on-a-phone-and-computer) | Attach the blank file to ChatGPT and set up a private Site first. | In your Site’s database and private file storage once ChatGPT connects them. |

GitHub holds the blank app. It never receives your journal entries from this download. You don’t need to clone the repository, install software or create your own repository.

![A sample January page with pastel date circles, a matcha sticker and a pink bow](preview.svg)

## A. Use it on one computer

1. Move `bullet-journal-2027.html` from **Downloads** into a permanent folder, such as **Documents → Journal**. Keep its name and location the same after setup.
2. Double-click it. If you see code, right-click the file and choose **Open With** and a web browser. Use a regular window in a browser profile you control. Avoid private or incognito windows.
3. On the welcome screen, enter your name or nickname. Choose your trackers. To add your own, type names separated by commas under **Add your own**. Select **Open my journal**.
4. **Try one entry before you rely on it.** For example, leave Matcha selected, open **Contents → Food & drink → Matcha**, choose a date, select **Iced latte** and click **Save entry**.
5. Close the tab. Open the same file again in the same browser profile. You should land on **All entries** for the current month. Check that your name and test entry are there. Bookmark this page for next time.

**Where exactly is it saved?** The HTML file runs the app. Your browser saves your name, tracker choices, entries, goals and settings in its local storage (`localStorage`). Resized entry and goal photos normally go into a separate browser database (`IndexedDB`). If that database is unavailable, the app can store photos with the entries instead. The browser manages both stores. You won’t find your entries inside the HTML file or in a folder beside it.

**If setup appears again**, check the original file path, browser and profile before entering your name again. A new download, a moved file, another browser or cleared browser data can give you a blank journal. [Browser support for local files varies](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage). If you see **Temporary session** or **Storage unavailable**, back up before closing the tab. Anyone who can open the file in your browser profile may be able to view your journal.

### Make a backup you can find

1. Open **Contents → Settings & backup** and scroll to **Backup & restore**.
2. Select **Back up**. Look in your browser’s downloads for a dated file such as `Journal-2027-2027-01-01.json`.
3. That JSON file is your portable backup. Save it somewhere private. It contains your journal and resized photos and is unencrypted. Keep original photos separately. Back up regularly and before moving the HTML file, changing browsers, clearing browser data or installing an update.

**Moving to another computer?** Open a blank copy there. Choose **Restore a backup** on the first screen and select your JSON file. In an existing journal, use **Contents → Settings & backup → Restore**. Restore replaces the destination journal, so back it up first. This is a one-time copy. Later edits on the two computers will be separate.

## B. Use it on a phone and computer

**Start with the blank download. You can leave it unopened.** Each person creates their own private Site. Hosting the HTML unchanged still saves entries in each browser. The steps below ask ChatGPT to change how the app saves and loads data.

**Privacy note.** Keep sensitive information such as protected health information and payment card details out of Sites. Check the [ChatGPT Sites guidelines](https://help.openai.com/en/articles/20001339-creating-and-using-chatgpt-sites) before importing a backup. If it contains sensitive records, keep that journal local.

1. On a computer, sign in to [ChatGPT](https://chatgpt.com/) with the account you want to use on both devices. For a personal journal, use a personal account. Workspace admins may have access to Sites in a managed workspace. Check [Sites availability and instructions](https://help.openai.com/en/articles/20001339-creating-and-using-chatgpt-sites) if you don’t see it.
2. Start a new chat on the web or desktop. If you see a **Work** tab, select it. Use the attachment button to add **`bullet-journal-2027.html`**. Keep your backup, private notes and photos out of the chat.
3. Copy the entire request below into that chat and send it.

```text
@Sites Create a private website for my own 2027 bullet journal using the attached
HTML file as the starting code. Keep the existing design, trackers, calendars,
photo memories, vision board and mobile layout. Start with an empty journal.

Require me to sign in and keep access restricted to my account. Use the Site’s
database for my name, selected trackers, settings, entries, goals and page layouts.
Use private Site file storage for photos, custom stickers and uploaded images.
Check access on the server for every read and write, including image requests.
Do not put my data into public files or rely on browser storage for syncing.

Load my saved journal before showing setup. Ask for my name and trackers only
if no journal exists. If loading fails, show a retry option. Never overwrite
an existing journal with a blank one. Confirm saves only after they succeed
on the server and warn me if another device has made a newer edit.

Keep Back up and Restore compatible with the original JSON format, including
photos. Test creating, editing and deleting a sample entry and photo across
two sessions. Check that signed-out visitors cannot read any of my data.

Deploy privately and give me the Site URL. Tell me where entries and photos
are stored and what you tested. If private storage or sign-in is unavailable,
stop and explain what is missing. Do not share the Site with anyone else.
```

4. Review the result. Confirm ChatGPT connected **both** a database and private file storage. Open **Share** and check that access is private. If ChatGPT only produced a preview, ask it to deploy privately and give you the URL. Keep that URL bookmarked.
5. **Open that URL on your computer.** Enter your name and choose trackers there. Choose **Open my journal**, then save a harmless test entry and a sample photo. Use a picture you wouldn’t mind someone seeing.
6. **Open the same URL on your phone** and sign in to the same account. You should see your journal without repeating setup. Check the test entry and photo. Edit the entry on your phone, save, then refresh the computer page. Confirm the change appears.
7. Open the URL in a signed-out private window. Verify that you cannot see the journal or photos. If setup repeats, changes don’t carry over or someone else can see your data, stop and ask ChatGPT to fix the same Site before using it.

**After setup**, return to the private URL on either device. Double-clicking the downloaded HTML file opens a separate local journal. Keep using the journal’s **Back up** feature for your own copies. Restoring an earlier Site code version does not restore your records or uploaded files.

**Already started locally?** Make a [local backup](#make-a-backup-you-can-find). After testing the private Site, use **Restore** inside that Site to import the JSON. This replaces its test data. Verify a few entries and photos on both devices, keep the original backup and use the Site URL going forward. No automatic transfer happens between the file and the Site.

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

## Optional ways to customize the code

### With ChatGPT

For changes beyond the built-in settings, attach a fresh copy of the downloaded HTML file to a new chat. Leave out your backup. Try a specific request like this one.

> Edit the attached HTML file directly. Keep the design, month, quarter and year views, and backup compatibility. Add a Tennis tracker with court, singles or doubles, and minutes played. Keep everything in one offline HTML file. Return the complete edited file for download. Please leave it unpublished.

Test the result with sample entries before restoring a real backup. Keep the previous version and backup until you have checked that your data and photos are intact.

### With GitHub

To keep your own code changes, select **Use this template → Create a new repository**. Give it a name, choose **Private** and create it. The entire app is in `index.html`. Open it directly in a browser to test your edits. There are no packages to install or build commands to run.
