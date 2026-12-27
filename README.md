# Görev Havuzu – Task pool with an Eisenhower matrix

Write every task into one pool as soon as it comes to mind, then sort it into the
four boxes of the Eisenhower matrix when you have time.

**Live:** https://bircanbektas.github.io/gorevler/

![The pool and the four boxes of the Eisenhower matrix, with sample tasks](screenshots/matrix.png)

## Features

- **Pool:** type a task and press Enter; an optional due date can be added
- **Eisenhower matrix:** move a task with the 1–4 buttons or by drag and drop
  1. Urgent and important – do it now
  2. Important, not urgent – plan it
  3. Urgent, not important – delegate it
  4. Neither – drop it
- **"What did I finish?"** report for this week, last week, this month and last month
- **Undo** for the last change
- **Backup:** save all tasks to a file and load them back
- **Sign in with Google:** tasks are stored in your own account, only you can see them
- **Installable:** can be added to the phone's home screen (PWA)

## Built with

- HTML, CSS and JavaScript in a single `index.html`, no framework
- Firebase Authentication (Google sign-in) and Cloud Firestore
- Service worker and web app manifest for installing the app
- Hosted on GitHub Pages

The interface is in Turkish.
