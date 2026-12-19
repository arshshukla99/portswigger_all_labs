# DOM XSS in jQuery selector sink using a hashchange event

## Lab Description
This lab contains a DOM cross-site scripting vulnerability on the home page. It uses the jQuery selector `$()` function to auto-scroll to a post whose title is passed via the `location.hash` property. Our goal is to deliver an exploit to the victim that triggers the `print()` function via an exploit server by leveraging this functionality.

---

## My Approach
When I first came across this lab, I first inspected the HTML `Elements` of the website to view the vulnerable block of code which is using this jQuery selector function. After scrolling a few lines, I found a block of code there:

```
$(window).on('hashchange', function(){
  var post = $('section.blog-list h2:contains(' + decodeURIComponent(window.location.hash.slice(1)) + ')');
  if (post) post.get(0).scrollIntoView();
});
```
Here, whenever the website encounters a `hashchange` event, it will execute this function; this function will get the full hash from the URL bar (all after `#`, including `#`) and extract the content after `#` and match it with the `<h2>` headings in `section.blog-list`. If one of them matches, it will scroll to that post.

Now, here I have noticed that it passes the inputted string to `decodeURIComponent` and embeds it directly without any kind of sanitization. Also, it can be a possibility that the jQuery here is also an older version which has the vulnerability that creates an `HTML tag` if an unsanitized input is directly passed to it.

To check this, I have tried inputting `#<img src=1 onerror=print()>` in the URL, and it immediately triggers the `print()` function. This confirms to me that there is a vulnerable version of jQuery in this lab. But the lab doesn't get solved by this because we need to deliver this exploit URL to the victim through the exploit server.

So, I opened the exploit server and, in the `Body` section, because `hashchange` only triggers when there is a change in the URL, I have used `<iframe>` here to make the exploit URL. If I deliver the URL directly, nothing will happen when the victim clicks on it, so I need to use an `<iframe>` to change the URL when the page fully loads.

Because of these conditions, I have made this exploit URL:

```
<iframe src="https://<my-lab-id>.web-security-academy.net/#" onload="this.src += '<img src=1 onerror=print()>'" hidden="hidden"></iframe>
```

Here, I have first created an `<iframe>` and added the `src` attribute to the main website by including an extra `/#` after that so that when the website fully loads, it will first render an empty hash value (only `#` means `""`). Then I have added an `onload` function which combine the current `this.src` which is loaded first and combines it with our exploit `<img src=1 onerror=print()>` which when try to load a non-existent image (`1`), which fails triggers `onerror` event handler then `print()` function as an error event.

Also here, I have included `hidden="hidden"` also, but it's optional; you can remove that part if you want. 

---

## Entire Pipeline & Solution
1. Open the lab's website by clicking the `ACCESS THE LAB` button.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/154410b0-da42-415a-b2a4-e1f23c48aa0c" />

2. Click on `Go to exploit Server` and in the body section type this payload:

```
<iframe src="https://<your-lab-id>.web-security-academy.net/#" onload="this.src += '<img src=1 onerror=print()>'"></iframe>
```
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/a0cb0209-d3ef-450d-807f-a525d7c35ccd" />

3. Click on the `Deliver exploit to victim` button below.
4. Your exploit will be sent to the victim, and when he clicks it, the payload will execute and trigger the `print()`.
5. Your lab will be marked complete.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/d37daa81-8173-41fe-b810-cba183c5a22f" />

---

## The Vulnerability
The main vulnerability here is that when the website's URL hash is changed, the `hashchange` event is triggered and executes a function that reads the URL fragment directly (using `location.hash`) and passes it directly to the vulnerable jQuery selector function without any type of sanitization. Here, the source is the `location.hash` property and the sink is the jQuery selector (`$()`) function.

Here, the lab uses the vulnerable version of the jQuery selector, which is able to create a DOM element when it is passed raw strings; because `decodeURIComponent` decodes the URL string and passes the raw string directly into `$()`, our payload works.  

---

## What developers can do (Mitigations)
1. Upgrade jQuery to its current latest version if possible (at least upgrade above 1.12.0/2.2.0).
2. Never pass untrusted data directly into a jQuery selector function; always sanitize and remove the harmful characters using a strict allowlist.
3. If you want to scroll to the post, you can compare the title supplied in the URL with the post's title using safe properties like `.textContent`.

