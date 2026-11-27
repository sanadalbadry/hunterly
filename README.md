# 🎯 hunterly - Find Hiring Managers, Send Better Emails

[![Download hunterly](https://img.shields.io/badge/Download-hunterly-blueviolet?style=for-the-badge&logo=github)](https://github.com/sanadalbadry/hunterly)

hunterly is a free tool that helps you find the people who actually make hiring decisions, check that their email addresses are real, write your outreach messages, and remember to follow up. It runs as a small panel inside your Chrome browser and talks to a helper program on your own computer. Nothing about your job search gets uploaded to a company server, because there is no company server.

## 📥 Download hunterly

**Visit this link to download the application:**

**➡️ https://github.com/sanadalbadry/hunterly**

Save the file to your Downloads folder. When the download finishes, double-click the file to start it. That is the whole download step.

## ✨ What hunterly Does For You

Applying through a company website often feels like shouting into an empty room. hunterly helps you skip the empty room and reach a real person instead. Here is what it handles:

- **Finds the right contacts.** While you look at a job posting or a company page, hunterly searches for the names and roles of people likely to be involved in hiring there.
- **Checks the email addresses.** A guessed email address that bounces is worse than no email at all. hunterly verifies addresses so you know which ones are likely to reach an inbox.
- **Writes your first message.** A local AI model drafts an outreach email based on the job and the person you are writing to. You read it, change what you want, and send it yourself.
- **Remembers your follow-ups.** Every person you contact gets tracked, so you can see who you wrote to, when, and who still needs a nudge.

## 🧭 How hunterly Fits Together

There are two pieces, and they work as a pair:

1. **The side panel.** This is the part you see. It appears on the right side of your Chrome window, next to whatever page you are browsing. You open it with a click.
2. **The local backend.** This is a small helper program that runs on your own computer. It does the searching, the email checking, the message drafting, and it keeps your list of contacts in a private database file stored on your machine.

You do not need to understand what a backend is to use hunterly. You just need to start it once, and it sits quietly in the background doing the heavy lifting.

## 🚀 Getting Started on Windows

Follow these steps in order. Take your time; none of them require any technical skill.

**Step 1 — Download.**
Visit https://github.com/sanadalbadry/hunterly and save the application to your computer.

**Step 2 — Start the application.**
Open your Downloads folder and double-click the file you saved. If Windows shows a blue "Windows protected your PC" box, click **More info**, then **Run anyway**. This message appears for many small, independent apps and does not mean something is wrong.

**Step 3 — Let it finish starting.**
A small black window will appear. Leave it open. That window is the local backend running. If you close it, the side panel will stop being able to find contacts or draft emails.

**Step 4 — Add the side panel to Chrome.**
Open Chrome and go to the extensions page by typing `chrome://extensions` in the address bar. Turn on **Developer mode** using the switch in the top right corner. Click **Load unpacked** and select the `extension` folder that came with the download.

**Step 5 — Pin the panel.**
Click the puzzle-piece icon near the top right of Chrome, find hunterly in the list, and click the pin next to it. The hunterly icon now stays visible in your toolbar.

**Step 6 — Open the panel.**
Click the hunterly icon. The side panel slides open on the right. You are ready to begin.

## 🖥️ Using the Side Panel Day to Day

Open any job posting or company page in Chrome, then click the hunterly icon. The panel reads the page you are on and starts looking for people connected to that company.

You will see a list of names appear, each with a job title and a confidence note next to the email address. Addresses marked as verified are the ones most likely to work. Addresses marked as risky are worth a second look before you use them.

Click any person to see their details. From there you can save them to your contact list, copy their email address, or move straight to drafting a message.

## ✍️ Drafting Your Outreach Message

Click **Draft message** next to a contact. hunterly sends the job details and the person's role to the AI model running on your own computer, and a short, polite email appears in the panel within a few seconds.

The draft is a starting point, not a finished product. Read it out loud before you send it. Change the opening line so it sounds like you. Add one specific detail about the company that you actually care about. Messages that sound like a real person get replies; messages that sound like a template do not.

When you are happy, click **Copy** and paste the message into your own email program. hunterly never sends email on your behalf, so you always stay in control of what goes out.

## 📬 Tracking Your Follow-Ups

Every person you contact is saved automatically. Open the **Follow-ups** tab in the panel to see a simple list:

- Who you wrote to and when
- Who has not replied yet
- Who is due for a gentle reminder

The list is sorted so the oldest unanswered messages sit at the top. A good habit is to check this list once every morning and send one or two short follow-ups. A two-line reminder after a week is normal and expected in hiring conversations.

You can mark a conversation as closed at any time, which removes it from the follow-up list and keeps your board clean.

## 🔒 Where Your Information Lives

Everything hunterly collects stays in a single database file on your own computer. Your contact list, your notes, and your message drafts are never transmitted to an outside service. The AI model that writes your drafts also runs locally, which means your job search details do not leave your machine.

If you want to back up your contact list, copy that database file to a USB drive or a cloud folder. If you want to start fresh, delete it and hunterly will create a new, empty one the next time it starts.

## 🧩 Features at a Glance

- Chrome side panel that sits next to the page you are already reading
- Contact discovery for hiring managers and team leads
- Email verification with clear confidence labels
- Local AI drafting for first messages and follow-ups
- Built-in follow-up tracker with due dates
- Works offline once the local model is downloaded
- Free and open source, with no account and no subscription

## ❓ Common Questions

**The panel says it cannot connect.** The black backend window is probably closed. Start the application again from your Downloads folder and leave the window open.

**No names appear for a company.** Smaller companies often have very little public information. Try opening the company's own people page first, then click the hunterly icon again.

**The draft sounds generic.** Add one sentence of your own before sending. The model writes better when you give it something specific to work with.

**Can I use it on a Mac?** The same download link serves every platform. Follow the equivalent steps for your system.

## 🤝 Contributing and Feedback

hunterly is open source and welcomes help of every kind, including bug reports, feature ideas, and improvements to the writing in the interface. The project is friendly to first-time contributors, so if you have never contributed to software before, this is a reasonable place to start. Open an issue on the repository page to share what you found.

## 🛠️ Built With

Chrome Extensions, Python, FastAPI, SQLite, Ollama, and a local-first design philosophy.

Keywords: chrome-extension, email-finder, fastapi, hacktoberfest, job-hunting, job-search, linkedin, local-first, ollama, open-source, outreach, python, sqlite