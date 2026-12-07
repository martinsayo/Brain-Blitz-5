# 🧠 Brain Blitz 5 Updates

Welcome to the official update configuration repository for **Brain Blitz 5**, a quiz game built by Xcupidevs.

## 📢 Purpose

This repository hosts public configuration information used by Brain Blitz 5 to check for game updates and display announcements from the developer.

## 🔄 Update System

The app reads `config.json` each time it opens:

- **latestVersionCode** – newest version available. Players on an older version see an update prompt.
- **minVersionCode** – lowest version allowed. Players below this must update to keep playing.
- **downloadLink** – where players download the latest version.
- **updateMessage** – message shown in the update prompt.

## 📣 Announcements

- **announcement** – message shown to players.
- **announcementId** – changed for every new announcement so each one shows only once.

## ⚠️ Note

Please do not edit or copy this configuration. It is managed by the developer only.
