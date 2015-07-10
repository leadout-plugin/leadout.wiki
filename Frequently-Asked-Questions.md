We've compiled a list of most frequently asked questions we've had from our users and listed them below.

*   [How does LeadOut Work?](#how)
*   [How do I integrate LeadOut with my forms?](#form-integration)
*   [Does LeadOut work with my form builder?](#form-compatability)
*   [Why is the popup form not showing up?](#popup)
*   [Can I change the style of the popup form?](#popup-style)
*   [What cookies does LeadOut use?](#cookies)
*   [Where are my contacts stored?](#contact-storage)
*   [What languages is LeadOut Available in?](#languages)
*   [Does LeadOut work with WooCommerce?](#woocommerce)
*   [Does LeadOut work with multisite?](#multisite)
*   [How much does LeadOut cost?](#cost)

<a name="how"></a>

## How does LeadOut work?

1.  When you activate the WordPress plugin, LeadOut will track each anonymous visitor to your site with a cookie.
2.  Once someone fills out any form on your site, LeadOut will identify that person with their email address.
3.  You’ll receive an email with a link to the new contact record with all of their visit history.

<a name="form-integration"></a>

## How do I integrate LeadOut with my form plugin?

LeadOut automatically integrates with your contact and comment forms that contain an email address field on your web site. There’s no setup required.

<a name="form-compatibility"></a>

## Does LeadOut work with my form builder?

As long as your form builder creates static HTML forms not contained in an iFrame, LeadOut should be able to see the form submissions. Below is a list of all the form builders we have tested.

Some common forms problems:

*   Must be enclosed in <form> tags
*   Must not be submitted through AJAX
*   Must not have any javascript events bound to form submission or button click

**Tested + supported:**

*   Contact Form 7
*   JetPack
*   Fast Secure Contact Form
*   Contact Form
*   Gravity Forms
*   Formidable
*   Ninja Forms
*   Contact Form Clean and Simple
*   HubSpot
*   Quform
*   Native WordPress comment forms
*   Most custom forms

**Tested + unsupported:**

*   Wufoo
*   WooCommerce
*   Easy Contact Forms
*   Disqus comments
*   Jetpack comment forms
*   JotForm
*   SumoMe
*   Ninja Popups
*   Forms contained in an iFrame
*   FormCraft

<a name="popup"></a>

## Why is the popup form not showing up?

There’s a few reasons why you might not be seeing the popup. If you close the popup, LeadOut won’t show it to you again. We recommend trying to view your site in a Chrome ‘incognito window’. You can also use the “preview popup” button in your LeadOut settings to view the popup even if you’ve closed it.

If it’s still not working, the page templates you’re using might not be using standard WordPress header and footer includes. LeadOut requires that your templates have both WordPress header and footer includes to work properly. We include code in those files to make the LeadOut tracking and popups work!

<a name="popup-style"></a>

## Can I change the style of the popup form?

Right now, there’s no built in ability to change the style of the popup form. You can apply any CSS styles you want to the plugin to make it look how you want. The container class is “.vex-dialog-form”.

<a name="cookies"></a>

## What cookies does LeadOut use?

LeadOut starts tracking visitors anonymously using 3 First-Party cookies as soon as you activate the plugin. One cookie stores a unique identifier which doesn’t expire, another stores the last visit and expires after an hour, and one stores whether or not someone is subscribed to the site yet, which lasts two weeks. The plugin tracks where each visitor comes from and what pages they viewed. You own 100% of your data and we don’t have access to it.

<a name="contact-storage"></a>

## Where are my contacts stored?

LeadOut creates a new contact in your Contacts Table whenever an email address is detected in your visitor’s form submission. There is no limit to the number of contacts you can store in your Contacts Table.

<a name="languages"></a>

## What languages is LeadOut available in?

LeadOut is only available in English, but feel free to fork LeadOut and add your own languages.

<a name="woocommerce"></a>

## Does LeadOut work with WooCommerce?

Unfortunately, due to the way WooCommerce submits forms, LeadOut is unable to provide tracking for those forms. However, if a visitor submits a supported form on your site, LeadOut will be able to track them on WooCommerce product pages.

<a name="multisite"></a>

## Does LeadOut work with multisite?

You betcha! LeadOut should work just fine on multisite right out-of-the-box without requiring any additional setup.

<a name="cost"></a>

## How much does LeadOut cost?

LeadOut is completely free!
