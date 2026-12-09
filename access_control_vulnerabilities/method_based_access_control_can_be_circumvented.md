# Method based access control can be circumvented

## Lab Description
In this lab there is an `Admin panel` which has the functionality by which we can `Upgrade` or `Downgrade` any user's privileges. We have the administrator account credentials `administrator:admin` with which we need to familiarise ourselves with the functionality by observing the HTTP request the lab's website is making to `Upgrade` users' privileges. Then, we need to make the same request from our low-privilege account of wiener with the credentials `wiener:peter` to `Upgrade` our privileges to `administrator` by performing a `Vertical Privilege Escalation` attack.

---

## My first move &  What Worked
When I first read the description of the lab, I was a little unsure about how the lab is implementing the access controls as the description says `This lab implements access controls partly based on the HTTP method of requests`; I was unsure about what type of request the lab's website should be making. When I logged in with the `administrator:admin` credentials and visited the `Admin panel`, it had two buttons, one labelled `Upgrade` and the other labelled `Downgrade`, and it also had the option to select the user.

I immediately set up my `Burp Suite` to capture HTTP Requests the lab's website is making, and clicked on the `Upgrade` button after selecting the `carlos(NORMAL)` option. The website reloaded and the option of `carlos(NORMAL)` was changed to `carlos(ADMIN)`, indicating the privileges have been upgraded.

I checked the recent HTTP requests from this lab's website, and I found one request which has the `POST` HTTP method and`/admin-roles/` as the request line path and which has the body `username=carlos&action=upgrade`. So, I concluded that this request is responsible for upgrading the privileges of any user. So, I sent that request to `Repeater`.

Then, I immediately logged in to the `wiener` account with credentials `wiener:peter`. And then, in `Repeater`, I replaced the name of `carlos` with `wiener` in the request body, making it look like this: `username=wiener&action=upgrade`; then I sent that request. But in the response the server says "`Unauthorized`", and no matter how many times I send the request, the response is the same. So, I tried changing the request method type from `POST` to `GET` and again sent that request, and it worked. I have successfully escalated my privileges while logged in to the `wiener` account.

---

## Entire Pipeline & Solution

1. Log in with `administrator:admin` credentials. Open `Admin panel`.
2. Open `Burp Suite` and set it up to capture the request from this lab's website.
3. In the selection option, select `carlos(NORMAL)` and click on `Upgrade`.

<img width="1366" height="736" alt="Screenshot 2026-12-09 110557" src="https://github.com/user-attachments/assets/6225be51-8882-4531-bfac-150ce8a8e5b1" />
<img width="1366" height="736" alt="Screenshot 2026-12-09 110625" src="https://github.com/user-attachments/assets/86963ea8-6e1e-422e-af8d-9fb2437b6435" />

4. Go to the `HTTP Proxy` tab in `Burp Suite` and find the most recent request from the lab's website related to upgrading privileges.
5. Observe the main request line path `/admin-roles` which has the body `username=carlos&action=upgrade`.
<img width="1366" height="736" alt="Screenshot 2026-12-09 110707" src="https://github.com/user-attachments/assets/93cdbfe0-2d37-4e88-a907-46fd97bd1ad9" />

6. These body parameters are not long and can also be supplied with the URL of the lab. 
7. Now, remember those parameters and the request line path or note them somewhere.
8. Log in to the wiener account using `wiener:peter` credentials.
<img width="1366" height="736" alt="Screenshot 2026-12-09 112447" src="https://github.com/user-attachments/assets/9a70c37f-6bc3-4b27-81cb-a0d767063226" />

9. In the URL of the lab's website, remove `my-account?id=wiener` and type the request line path with the parameter you have seen in `STEP 7`. But this time change it to `/admin-roles?username=wiener&action=upgrade`.
<img width="1366" height="736" alt="Screenshot 2026-12-09 112831" src="https://github.com/user-attachments/assets/1e78d932-ff3a-4637-b29d-e5b4016613e8" />

10. You will see `Congratulations, you solved the lab!`.
<img width="1366" height="736" alt="Screenshot 2026-12-09 112843" src="https://github.com/user-attachments/assets/c1946285-948f-410d-904d-97d0001687b0" />

---

## The Vulnerability
The main vulnerability here is:

The backend server is configured to accept `POST` requests for changing user privileges, which is from the administrator, because of which any low-privileged user making the same `POST` request for upgrading the user privileges will be blocked and labelled as `Unauthorized`. 

However, due to this logic, no rule is written for `GET` or any other request methods; the access control middleware skips this `GET` request and treats it as a normal unrestricted endpoint/request, so if any low-privileged user makes a `GET` request in the same request line path attached with the same parameters in the URL as `POST`, the access control middleware accepts the request and application code executes the privilege upgrade request with the supplied parameter.

---

## What Defenders can do
1. Configure the access control middleware to protect against unauthorized requests from all endpoints rather than only `POST`. Use `/admin-roles*` instead of `POST /admin-roles`.
2. Perform an explicit, session-based role check for any of these types of sensitive privilege upgrade/downgrade requests.
3. Maintain an allowlist of the HTTP Methods for this request. So that any of the HTTP methods not in the allowlist gets `Deny-Default`.
4. Also, ensure any of these: web server, reverse proxy or framework doesn't honours HTTP method override headers like `X-Method-Override`, `X-HTTP-Method-Override` or `X-HTTP-Method`.

---
