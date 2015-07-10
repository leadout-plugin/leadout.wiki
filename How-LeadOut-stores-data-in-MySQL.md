### Where does LeadOut store my data?

All of your visitor data for LeadOut is stored in the local MySQL databased tied to your WordPress site. When you activate LeadOut, the plugin spins up five tables:

li_leads
li_pageviews
li_submissions
li_tags
li_tag_relationships

### **What does each table do?**

**li_leads**

This table stores the main records for each visitor and contact. A row is created for all anonymous visitors, and when that visitor becomes a contact, we identify the anonymous visitor in that row with an email address. The unique identifier is the _hashkey_ field, which is used to tie the data in the other tables to this contact.

**li_pageviews**

Every page view that each of your visitors sees is stored in this table. The pageviews are tied to li_leads table via the _lead_hashkey_ field, which will match with the _li_leads.hashkey_ field.

**li_submissions**

Stores every form that a contact fills out. The form submissions are tied to li_leads table via the  _lead_hashkey_ field, which will match with the _li_leads.hashkey_ field.

**li_tags**

Stores all your tagged list.

**li_tag_relationships**

Ties a contact from the li_leads table to a tagged list from the li_tags table via a specific form submission. The tag relationship is created by setting li_leads.hashkey = li_tag_relationships.contact_hashkey, li_submissions.form_hashkey = li_tag_relationships.form_hashkey, and li_tags.tag_id = li_tag_relationships.tag_id.

### My tables are missing... what do I do?

In rare circumstances your LeadOut tables will go missing. This is usually caused by either a mistake managing when your managing your MySQL database manually, like accidentally dropping a table, a WordPress database cleanup plugin dropping the LeadOut tables, or a WordPress backup plugging not saving your tables and then you restore from a backup without the LeadOut tables.

You can manually recreate your LeadOut tables if they are missing. Log into your database and just run these MySQL commands:

```
CREATE TABLE li_leads (
  `lead_id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `lead_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `hashkey` varchar(16) DEFAULT NULL,
  `lead_ip` varchar(40) DEFAULT NULL,
  `lead_source` text,
  `lead_email` varchar(255) DEFAULT NULL,
  `lead_first_name` varchar(255) NOT NULL,
  `lead_last_name` varchar(255) NOT NULL,
  `lead_status` set('contact','lead','comment','subscribe','contacted','customer') NOT NULL DEFAULT 'contact',
  `merged_hashkeys` text,
  `lead_deleted` int(1) NOT NULL DEFAULT '0',
  `blog_id` int(11) unsigned NOT NULL,
  `company_data` mediumtext NOT NULL,
  `social_data` mediumtext NOT NULL,
  PRIMARY KEY (`lead_id`),
  KEY `hashkey` (`hashkey`)
) ENGINE=InnoDB  DEFAULT CHARSET=utf8 AUTO_INCREMENT=1;
CREATE TABLE li_pageviews (
  `pageview_id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `pageview_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `lead_hashkey` varchar(16) NOT NULL,
  `pageview_title` varchar(255) NOT NULL,
  `pageview_url` text NOT NULL,
  `pageview_source` text NOT NULL,
  `pageview_session_start` int(1) NOT NULL,
  `pageview_deleted` int(1) NOT NULL DEFAULT '0',
  `blog_id` int(11) unsigned NOT NULL,
  PRIMARY KEY (`pageview_id`),
  KEY `lead_hashkey` (`lead_hashkey`)
) ENGINE=InnoDB  DEFAULT CHARSET=utf8 AUTO_INCREMENT=1;
CREATE TABLE li_submissions (
  `form_id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `form_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `lead_hashkey` varchar(16) NOT NULL,
  `form_page_title` varchar(255) NOT NULL,
  `form_page_url` text NOT NULL,
  `form_fields` text NOT NULL,
  `form_selector_id` mediumtext NOT NULL,
  `form_selector_classes` mediumtext NOT NULL,
  `form_hashkey` varchar(16) NOT NULL,
  `form_deleted` int(1) NOT NULL DEFAULT '0',
  `blog_id` int(11) unsigned NOT NULL,
  PRIMARY KEY (`form_id`),
  KEY `lead_hashkey` (`lead_hashkey`)
) ENGINE=InnoDB  DEFAULT CHARSET=utf8 AUTO_INCREMENT=1;
CREATE TABLE li_tags (
  `tag_id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `tag_text` varchar(255) NOT NULL,
  `tag_slug` varchar(255) NOT NULL,
  `tag_form_selectors` mediumtext NOT NULL,
  `tag_synced_lists` mediumtext NOT NULL,
  `tag_order` int(11) unsigned NOT NULL,
  `blog_id` int(11) unsigned NOT NULL,
  `tag_deleted` int(1) NOT NULL,
  PRIMARY KEY (`tag_id`)
) ENGINE=InnoDB  DEFAULT CHARSET=utf8 AUTO_INCREMENT=1;
CREATE TABLE li_tag_relationships (
  `tag_relationship_id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `tag_id` int(11) unsigned NOT NULL,
  `contact_hashkey` varchar(16) NOT NULL,
  `form_hashkey` varchar(16) NOT NULL,
  `tag_relationship_deleted` int(1) unsigned NOT NULL,
  `blog_id` int(11) unsigned NOT NULL,
  PRIMARY KEY (`tag_relationship_id`)
) ENGINE=InnoDB  DEFAULT CHARSET=utf8 AUTO_INCREMENT=1;
```

**A note for WordPress Multisite users** 

Running the above MySQL queries above will not work for WordPress Multisite installations because each MySQL table is  [prefixed](http://codex.wordpress.org/Class_Reference/wpdb) with the local multisite installation's default database prefix. This means that if you are trying to recreate tables for a WordPress multisite install, you'll need to prepend the "li_" tables for LeadOut with the prefix from the WPDB object.

So your MySQL queries for manually installing the LeadOut tables on a Multisite installation will look something like this...

```
CREATE TABLE wp_5_li_leads ( ...
CREATE TABLE wp_5_li_pageviews ( ...
CREATE TABLE wp_5_li_submissions (
CREATE TABLE wp_5_li_tags ( ...
CREATE TABLE wp_5_li_tag_relationships ( ...
```
