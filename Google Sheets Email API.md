The purpose of the work I need to do is to manage all emails from several landing pages in a way that I can easily update and not be constrained by the decisions of third party tools.

The vision is to store, retrieve, and update all emails in a Google Spreadsheet. 

Note: Automation will be built on top of this, but it beyond the scope of this work.

The goals are:

- I want to be able to deploy a new landing page for an email newsletter in the next few days, where visitors need to be able to sign up through the website. 
- I need to avoid using third party tools.
- I need to be able to update the code to enter data into the spreadsheet easily.
- I want to create my automations as a set of simple scripts on a server (outside the scope of this work)

The problem I face is this:

As some who needs lead magnets, I need to launch Landing Pages quickly and effectively, and my work needs to be focus on value offering to potential customers and clients. But I find myself stuck in the building of pages and mechanics because:
- 3rd party tools cost money, too much for what it does in my opinion
- 3rd party tools involve too much integrating and "doing things their way", which means I have little control over the output the the work I am doing
- it is designed to give me big scalable options when what I need in the beginning of building something is just working (aka an MVP)
Therefore, I feel I lose all of the benefits of knowing how to code, and gain all of the cons of a pre-built, highly-opinionated service.

My hypothesis is that if I build a simple connection into a Google spreadsheet, then I can deploy and build new landing pages quickly and build simple iterations on the automations need to send item out via email, whilst collecting 

The work that needs to be done is this.

A Spreadsheet will be created by myself.

The spreadsheet will have 2 sheets per landing page, one for the signups and one for visits

for example

leadpage.com - visits
leadpage.com - signups

Google Sheets API requests

```
url: leadpage.com
```


adds a new line to the `leadpage.com - visits` with the fields (aka columns)
| datetime | 

```
url: leadpage.com
email: test@example.com
```

adds a new line to the `leadpage.com - signups` with the fields (aka columns)
| datetime | email | contactable (default=true) |

In all cases, if the sheet does not exist, then create it.
