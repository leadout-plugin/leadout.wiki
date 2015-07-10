## How does LeadOut track each visitor?

LeadOut tracks every visitor that comes to your site using  [browser cookies](http://en.wikipedia.org/wiki/HTTP_cookie). Every time a visitor lands on your WordPress, LeadOut will check for the presence of an existing tracking cookie. If a tracking cookie doesn't exact, LeadOut spins up a unique code for that visitor and will log every page that person visitor moving forward.

LeadOut will track the page view activity of each visitor even before she becomes a contact. For example, if a person visits your website three separate times before filling out a form, LeadOut will still include the previous visits int the contact timeline.

LeadOut cookies are set to never expire. Since LeadOut uses a cookie to track visitors, if a visitor deletes her cookies, LeadOut will think that person is a "new visitor" next time she visits your site, and reassigns her a new tracking code. We do have logic that will merge her contact record with her prior history the next time she fills out a form though. If you're curious about how that works, checking the "Contact merging" section below.

## How does a visitor become a contact?

LeadOut automatically integrates with most contact forms on your site that contain an email address field. The main two exceptions are forms that are submitted using jQuery and forms embedded via an iFrame.

Any time an anonymous visitor fills out a form and an email address is present, LeadOut will identify that visitor as a contact and store the timeline record in your viewable database of contacts inside of your WordPress Dashboard. 

## Anonymous visitor tracking

LeadOut does not allow you to view page view history for anonymous visitors.

## Contact merging

Sometimes a person will visit your website from two different browsers, like a mobile phone and a work computer. Since cookies can't be passed between two different browsers, LeadOut assigns each "visitor" a different tracking code, when in reality it's actually the same person - let's call her Shirley. 

No worries though, we have you covered. Let's say Shirley fills out a form on your website from her phone. LeadOut will identify that anonymous visitor as Shirley, and keep track of her going forward. A week later, Shirley is checking your awesome website while a work, and she fills out a different form with the same email address from her mobile session. At this point, LeadOut realizes it's Shirley again, and will merge all her mobile history with her work history. If Shirley comes back to your site a few days later from her phone, LeadOut will reassign Shirley the same cookie as her work computer, and will track her as one person moving forward.
