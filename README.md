# GRUE  
  
Gmail Reusable User Enum  
  
GRUE collects email addresses and profile pictures for a given domain using Gmail's People API.

Installation:
1. Set up a standard Gmail account if you don't have one already.
2. Run `./install`.
3. Log into Gmail from Chromium.  
&nbsp;&nbsp;&nbsp;With Chromium's default settings, this will allow the script to reauthenticate automatically when Chromium is reopened.  
&nbsp;&nbsp;&nbsp;Since this is a relatively poor security practice, you may want to use a spare Gmail account.  

Usage: grue (options) [list]  
  
Options:  
-d [domain]    -  Append "@[domain]" to list entries.  
-p [directory] -  Download found non-default profile pictures.  
-t [number]    -  Number of threads to use (default: 1).  
  
Details:  
[https://delta-plus.github.io/security/gmail_contact_harvesting.pdf](https://delta-plus.github.io/security/gmail_contact_harvesting.pdf)
