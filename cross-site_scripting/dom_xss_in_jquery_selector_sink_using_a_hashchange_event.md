# DOM XSS in jQuery selector sink using a hashchange event

## Lab Description
This lab contains a DOM XSS cross-site scripting vulnerability on the home page. It uses the jQuery selector `$()` function to auto-scroll to a post whose title is passed via the `location.hash` property. Our goal is to deliver an exploit to the victim that triggers the `print()` function via an exploit server by leveraging this functionality.

---

## My Approach
When I first came across this lab, I first inspected the `console` to view the script using this jQuery selector function. After scrolling a few lines, I found a block of code there:

```
$(window).on('hashchange', function(){
  var post = $('section.blog-list h2:contains(' + decodeURIComponent(window.location.hash.slice(1)) + ')');
  if (post) post.get(0).scrollIntoView();
});
```
Here, whenever the website encounters a `hashChange` event, it will execute this function; this function will get the full hash from the URL bar (all after `#`, including `#`) and extract the content after `#` and match it with the `<h2>` headings in `section.blog-list`. If one of them matches, it will scroll to that post.

Now, here I have noticed that it passes the inputted string to `decodeURIComponent` and embeds it directly without any kind of sanitization. Also, it can be a possibility that the jQuery here is also an older version which has the vulnerability that creates an `HTML tag` if an unsanitized input is directly passed to it.

To check this, I have tried inputting `<img src=1 onerror=print()>` in the URL, and it immediately triggers the `print()` function. This confirms to me that there is a vulnerable version of jQuery in this lab. But the lab doesn't get solved by this because we need to deliver this exploit URL to the victim through the exploit server.

So, I opened the exploit server and, in the `Body` section, because the `hashChange` only triggers when there is a change in the URL, I have used `<iframe>` here to make the exploit URL. If I deliver the URL directly, nothing will happen when the victim clicks on it, so I need to use an `<iframe>` to change the URL when the page fully loads.

Because of these conditions, I have made this exploit URL:

```
<iframe src="https://<my-lab-id>.web-security-academy.net/#" onload="this.src += '<img src=1 onerror=print()'" hidden="hidden"></iframe>
```

Here, I have first created an `<iframe` and added the `src` attribute to the main website by including an extra `/#` after that so that when the website fully loads, it will first render an empty hash value (only `#` means `""`). Then I have added an `onload` function which combine the current `this.src` which is loaded first and combines it with our exploit `<img src=1 onerror=print()>` which when try to load the image with invalid syntax one and trigger our `print()` function as an error event.

Also here, I have included `hidden="hidden"` also, but it's optional; you can remove that part if you want. 

---

## Entire Pipeline & Solution


---

## The Vulnerability


---

## What developers can do (Mitigations)


