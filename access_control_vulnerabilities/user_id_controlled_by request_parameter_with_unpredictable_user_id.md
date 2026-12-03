# Lab Description
This lab has the same kind of vulnerbality like previous lab `user ID controlled by request parameter`. This lab has the same horizontal privilege escalation vulnerability on the user account page, but this time it identify users with randomised GUID's. To Complete this lab we need to access the user 'carlos' account and access the `API KEY` of him and submit it. 

---
## My First Move
When I came across this lab, I thought that the vulnerability of this lab is the same as the previous lab, so I immediately went to the `my-account` page and logged in using the credentials of `wiener:peter`, and I saw the same `id` parameter there, but this time instead of plain text names, it has some randomised GUID. Then After I had gone for to check if this randomised conpletely or can be guessabel at some extent.

---

## What Failed
As I came across this GUID of the `wiener` account, I was constantly trying to search whether this GUID can be reversed. But I couldn't find a tool that doesn't exist in the first place, and other converters are for the old version, not for the latest v4 version of `GUID`.

---

## What Worked
But then, when I was scrolling the lab's website, I came across a post that is posted by `carlos`. When I opened that post, I found the URL that has an `id` parameter, which is followed by `GUID`. I immediately copied that `GUID` and pasted it on the `my-account` page and then 

---

## Entire Pipeline & Solution
1. You need to log in using `wiener:peter credentials.
2. Find the blog post by user `carlos`.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/92169c82-6adf-4f25-a642-082a80b2a468" />

3. Observe that the URL contains the `GUID` of the user who posted that post.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/23924f2d-398a-469c-b064-9e1b64953689" />

4. Copy carlos's `GUID` and paste it into your profile URL after accessing the `my account` page.
5. You will come across Carlos's account page.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/78d7b1e5-fe0d-47da-bb30-a0528a349c1b" />

6. Copy the `API KEY` listed there and paste it into the `Submit Solution` input box.

---

## How can you defend (Mitigations)
1. Developers should avoid using the `id` parameter and keep the login page stricly for logged in users.
2. If client-side parameters are required, configure the server to reject client side modifications or verify the modification in server-side.

---
