If you are using  [Fast Secure Contact Form](https://wordpress.org/plugins/si-contact-form/) and it's not working with LeadOut, it's probably because the "Enable to prevent double click on submit button" option is toggled on in the form settings. Here's what that setting does in Fast Secure Contact Form:

_"This setting disables the Submit button after click, to prevent double click on button. Also prevents going back and submit the form again. Note: this setting is ignored if the "Are you sure?" popup for the submit button is enabled, or when you have filled in the Submit button input attributes setting with a "onclick" attribute."_

The more geeky explanation is that this option adds an "onclick" Javascript event to the form submission, causing the Fast Secure Contact Form plugin to bypass the existing HTML submission logic and use it's own Javascript code to submit the form. This means LeadOut can't hook into the submission event and misses the form entry.

![](images/fastsecure1.png)


Luckily there's an easy fix for this issue to get LeadOut working properly with your forms. 

### How to disable the double-click-on-submit option in Fast Secure Contact Form

Log into your WordPress Dashboard

Click **Plugins** then click **FS Contact Form**

![](images/fastsecure2.png)

Choose the form you want to edit from the list of options in the **Select a Form** drop down.

![](images/fastsecure3.png)

Click the **Advanced** tab

![](images/fastsecure4.png)

Scroll down to the **Advanced Form Settings** section

Uncheck the  **Enable to prevent double click on submit button** checkbox then click **Save Changes**

![](images/fastsecure5.png)

LeadOut should now be able to do it's thing and will start logging your contact from your Fast Secure Contact Form now.
