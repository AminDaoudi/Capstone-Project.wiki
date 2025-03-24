**First:** Define the Phishing Scenario and Target Audience:
-Target Audience: Company Employee's

**Phishing Plan**

-Create the email content, including the "bait" (a link or file)

-Craft a landing page or fake login portal where users will be directed after clicking the link.

-Outline which information we will collect when they click the link.

-Decide on a method to track clicks and gather responses witch can be done through a web server and tools like php.

**Technical Setup for Phishing Execution**

-Mail server - We will be setting up a mail server on Kali Linux. We will be installing and configuring Postfix for sending mail and Dovecot for receiving mail.

-Web server (something like a login page for LinkedIn, or some website similar to what a group of targets are interested: Example, a fake website for video game tournament sign ups.

-Tracking & logging (Maybe use Burpe suite for intercepting traffic to analyze responses during testing. (really good idea))

**Tests for phishing email**

-First test by using our own emails, then test with friends or trusted individuals aware of our project to make sure everything works smoothly

-More tests on logging, tracking and ensuring accurate data collection.