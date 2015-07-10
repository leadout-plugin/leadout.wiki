### **How to find your form selectors the geeky way**

You can find a form selector by right clicking on one of the input fields inside the form you want to target in Google Chrome and going to "Inspect Element".

![](images/formcss1.png)

This will show you the HTML source for your page and highlight the specific input. Look up the page for a <form> element.

There should be some attributes on the form that either say "id='my-form-id'" or "class='my-form-class'".

![](images/formcss2.png)

HTML ID attributes are denoted by a "#" symbol, so you would look for "#my-form-id" in the LeadOut Tag Editor.

HTML class attributes are denoted by a "." symbol, so you would look for ".my-form-id" in the LeadOut Tag Editor.

### How to find your form selectors the not-so-geeky way

If you don't want to nerd out and look at HTML source code, you can also install the  [SelectorGadget](https://chrome.google.com/webstore/detail/selectorgadget/mhjhnkcfbdhnjickkkdbjoemdmbfginb/related) Chrome extension.

**Related articles**
Once you know your form selectors, you learn [how to setup a tagged list with MailChimp](How-to-connect-LeadOut-to-MailChimp) using this help document we put together.
