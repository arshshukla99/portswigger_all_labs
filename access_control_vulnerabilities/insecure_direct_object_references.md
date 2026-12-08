# Insecure direct object references

## Lab Description
In this lab, the website stores the user's live chat directly into the server's file system and retrieves it using a static URL. Our goal is to retrieve the password of user `carlos` and log in to his account.

---

## My First Move & What Worked
When I first saw the lab and visited the website, I saw a `Live Chat` option beside the `My Account` page, and when I opened that page, it had a chat interface with two options: `Send` and `View Transcript`. So, as I saw in the lab's description, `the lab stores user chat logs directly on the server's file system and retrieves them using static URLs`, I immediately had a thought that "This can be the option that stores chats in the server's file system directly". So, I set up my Burp Suite in the background and clicked on the `View Transcript` option.

When I clicked, one file was downloaded to my system named `2.txt`, but at that time I ignored that name and opened that file but only saw my empty chat. So, I came back to that `Live Chat` page and tried to do some chats there, and then again clicked `View transcript`; again one file was downloaded named `3.txt`, but this time I noticed that each time I click `View Transcript`, the downloaded file is named with a successor number to my last file name, like my last file name was `2.txt` but this time it's a successor number in the prefix of the filename `3.txt`.

As my Burp Suite was running in the background, I opened Burp and saw the HTTP request that my browser had made to download this transcript; there were two main requests: one was to `POST`(send) my chats to store on the server and another was to `GET` the recently stored `.txt` file of my chats. And I saw the path for the `GET` request that my browser made; it was `/download-transcript/2.txt` for my first transcript and `/download-transcript/3.txt` for my second transcript.

Also, I saw that my transcript is starting from `2.txt`, so I thought the sequence should include a `1.txt` also; I sent the `GET` request to download my transcript to the `Repeater` and changed the `2.txt` to `1.txt` and hit `Send`. Then in the response I saw that there are chats that I did not make and in the conversation one user is sharing his password with `Hall Pline` (the other person in the chat). I immediately copied that password, and at that time I somehow knew that the password belongs to none other than `carlos` because to whom it can be, in this PortSwigger Lab ;).

---

## Entire Pipeline & Solution
1. Open the Lab and click on the `Live Chat` option in the Upper Right corner of the page.
2. Open Burp Suite and set it up to capture requests in the background.
3. Do some chats on the `Live Chat` page and click on `View transcript`.
4. A file named `2.txt` or `3.txt` (depending on how many times you've clicked `View transcript`) will be downloaded to your desktop.
<img width="1366" height="736" alt="Screenshot 2026-12-08 111613" src="https://github.com/user-attachments/assets/83d854f9-07d8-4733-8990-3164bfa8977e" />

5. Open Burp Suite and find the `GET` request your browser has made to download the transcript.
<img width="1366" height="736" alt="Screenshot 2026-12-08 111700" src="https://github.com/user-attachments/assets/730142ba-62af-4252-85fa-4ee3e3ea0f71" />

6. Right-click on that request, then `Send to Repeater`.
<img width="1365" height="737" alt="Screenshot 2026-12-08 111716" src="https://github.com/user-attachments/assets/7edbe7e2-3a8e-46a0-b51d-b4d71cf61e9f" />

7. Change the Request line parameter (1st line parameter) from form `/download-transcript/<any-number>.txt` to `download-transcript/1.txt` and `Send`.
8. You will see a live chat in the Response which has the password shared in it.
<img width="1366" height="736" alt="Screenshot 2026-12-08 111752" src="https://github.com/user-attachments/assets/573ca451-2d7b-4be2-b7eb-c62efb25f3db" />

9. Copy the password. Come back to the website and click Login.
10. Type Username:`carlos` and Password:`<the-one-you-copied>`.

---

## The Vulnerability
There are three main vulnerabilities in this lab:
1. The User's chat transcripts are directly stored in plain text in the publicly accessible web directory on the server's file system. This means that the files and their content are stored in plain text format inside the server and also the server's file system shares the same root path as the Website's Webpages; like here, the `/download-transcript/` folder is present in the exact root path where the Website exists.
2. The Server doesn't possess any type of Access Control or Authorisation Check When A User tries to access a file that doesn't belong to them.
3. The files stored here have predictable names like `1.txt`, `2.txt`, etc. Changing with the number incrementing logic.

---

## What Developers can do (Mitigations)
1. Put a proper Authorisation check on every `View transcript` request, like checking whether the user is actually authorised to make that request.
2. The `download-transcript` type folders should be present in the same working web root directory as the main website.
3. Do not store any conversation in `.txt` files; instead, store these chats using structured databases associated with additional information with those chats (like, e.g., MySQL, SQLite, MongoDB, etc.). 
5. Instead of predictable file names, use randomised UUID version 4, which can not be easily predicted.

---
