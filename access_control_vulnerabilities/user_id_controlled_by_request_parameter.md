# Lab Description
In this lab, there is a horizontal privilege escalation vulnerability on the user account page; we need to leverage this vulnerability to access Carlos's account page and submit the API key assigned to him.

## My First Move
When I first Accessed the lab as written in the description, I logged in with the given `wiener:peter` credentials and tried to find the parameter that handles what information should be displayed to the logged-in user. As per name of this lab `user id controlled by request parameter`, I thought I should search for some `id` parameter. And then I saw that the `id` is itself in the URL of the website, written as `<parent-url>/my-account?id=wiener`. After that, I tried changing the `id` parameter from `wiener` to `carlos` and hit enter. That worked, and I got access to the account page of Carlos on my first try. 

---

## The Vulnerability & Solution


---

## What Defenders Can Do (Mitigations)


---
