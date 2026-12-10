<img width="1366" height="736" alt="Screenshot 2026-12-10 093648" src="https://github.com/user-attachments/assets/b0fe61dd-0288-429d-943e-4277448e276d" /># Multi-step process with no access control on one step

## Lab Description
This lab has `Admin panel` with flawed multi-step process for changing a user's role. We need to log in to the `administrator` account by credentials `administrator:admin` and famalierize ourselves with the multi-step process of upgrading any user's privileges. Our goal is to exploit the flawed access control logic in this multi-step process as `wiener` with the credentials `wiener:peter` and promote ourselves to `administrator privileges`.

---

## My First Move & What Worked

When I first came accross this lab, I thought it will have the same logic as the previous lab in the multi-step process. So, I log in to `administraor` account with the credentials `adminstrator:admin` and straight gone for `Admin panel` then I set up my `Burp Suite` in the background to capture the HTTP request of my browser and I click `Upgrade User` by selecting `carlos (NORMAL)` option then website asks me `Are you Sure?` and I clicked `Yes`. I then, straight check the `HTTP history` and reviewed the recent request from the website.

I found that there are three main requests: Two `POST /admin-roles` which passess the paramters for my request and One `GET /admin` after those to 2 requests to return to `Admin panel`.

I decided to review both `/admin-roles` request in which I found one has `username=carlos&action=upgrade` parameter:

```
POST /admin-roles HTTP/2
Host: 0a8b00c503ca85e7804e761000330023.web-security-academy.net
Cookie: session=cIuTclrU82RAvknB5lRoM9gTloZsQulH

username=carlos&action=upgrade

```

And the other request has `action=upgrade&confirmed=true&username=carlos` parameter:

```
POST /admin-roles HTTP/2
Host: 0a8b00c503ca85e7804e761000330023.web-security-academy.net
Cookie: session=cIuTclrU82RAvknB5lRoM9gTloZsQulH

action=upgrade&confirmed=true&username=carlos

```

So, I sent both requests to `Repeater` and then log in to `wiener` account  with `wiener:peter` credentials. I then reviewed my login request in `HTTP history` captured my session cookie and swapped it with both the administrator session cookie in the requests I sent to repeater and changed the name to `wiener` in both the paramters.

In the first request I was hit by a "`401 Unauthorised`" response:

```
HTTP/2 401 Unauthorized
Content-Type: application/json; charset=utf-8
X-Frame-Options: SAMEORIGIN
Content-Length: 14

"Unauthorized"

```
but one the second request I had the "`302 Found`" response like this one:

```
HTTP/2 302 Found
Location: /admin
X-Frame-Options: SAMEORIGIN
Content-Length: 0

```
This tells me that there is only access control implemented in the initial step of the the process of upgrading user privileges. the developer here thought that no one can reach the confirmation page without encountering the previous access control check.

---

## The Entire Pipeline & Solution

1. log in to the `administrator` account with the credentials `administrator:admin`.
<img width="1366" height="736" alt="Screenshot 2026-12-10 093239" src="https://github.com/user-attachments/assets/1a5d972a-b8d2-4f5a-a6ad-cef41677facb" />

2. Open `Burp Suite` and set it up to capture the requests your current browser is making.
3. Comeback to the lab and click `Admin panel` then select `carlos (NORMAL)` and click `Upgrade user` button.
<img width="1366" height="736" alt="Screenshot 2026-12-10 093312" src="https://github.com/user-attachments/assets/58bef71c-a1ca-4688-a4ce-6f0fbf3add95" />

4. You will come across a confirmation page with the message  `Are you Sure?`. Click on `Yes`.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/619167a1-cb74-453f-b4fb-faab4364b760" />

5. Now, Open `Burp Suire` and in `Proxy` -> `HTTP history`.
6. Find and review the recent request from your browser.
7. You will see 2 `/admin-roles` requests. Find the most recent one which has `action=upgrade&confirmed=true&username=carlos`.
8. Send this request to `Repeater`.
<img width="1366" height="736" alt="Screenshot 2026-12-10 093923" src="https://github.com/user-attachments/assets/d150060c-e4b9-4b3d-999e-8189faac8bee" />

9. Now, Log in to your account named `wiener` with the credentials `wiener:peter`.
<img width="1366" height="736" alt="Screenshot 2026-12-10 093223" src="https://github.com/user-attachments/assets/2005bf36-6a69-4918-84ee-8eb92a0bf921" />

10. Review you recent login request with the request line path `/my-acccount?id=wiener` in burp suite and copy your `Session` cookie.
<img width="1366" height="736" alt="Screenshot 2026-12-10 093648" src="https://github.com/user-attachments/assets/aaf28bab-6595-40b8-b2ce-bfc58aef2f79" />

11. Go to the repeater and swap the existing `administrator` session cookie with your cookie and hit `Send`.
<img width="1366" height="736" alt="Screenshot 2026-12-10 093705" src="https://github.com/user-attachments/assets/8185bcb2-1226-42f6-bcca-a4cb309f6f69" />

12. You will recieve a `302 Found` response and your lab is Completed.
<img width="1366" height="736" alt="Screenshot 2026-12-10 093854" src="https://github.com/user-attachments/assets/02febc5e-7abf-4873-bbec-6089c1310e32" />

---

## The Vulnerability
The main vulnerability here is that the developer had implemented `Access Control` in only the first `/admin-roles` request when user click ther `Upgrade user` or `Downgrade user` button, which redirects to the confirmation page. So, when user click any button, the server checks for the authorisation of current authenticated user and response accordingly. 

But the Confirmation page after that don't have any type of access control implemented because every user making a `Upgrade` request will first go throght ther whole process step-by-step from start to end, but here he forgots that anyone can jump to 2nd step directly without making first request through intecepting proxies like `Burp Suite`. And if the server doesn't check for any authorisation on this step and doesn't check whether the requeting user had gone through 1st step or not. It will executes the requests and upgrade user's privileges.

---

## What Defenders Should have
1. Implement `Access Control middleware` across all endpoints (both read and write) and steps of a sensitive request.
2. Verify both, the user's `administrator` role and that the pending actions exists in their active session state before committing the change to database.
3. When the previous step is initiated by authorized admin, generate cryptographically a single use random state CSRF token stored on the admin's server-side session.

---
