I need to build an application.

## Context

https://ollie-boyd.github.io/Linkedin-post-timestamp-extractor/extractor.js


## Purpose
To make my time more efficient, knowing when to be on LinkedIn and engage with important posts from from influencers. 

## Vision
A small tool that I can run every now and again, to ensure my presence on LinkedIn is timely and I can be one of the first into the comments. 

## Goals
- an MVP built in flutter in a couple of days

## Problem
As someone who is looking to build an audience on LinkedIn as part of a social media and content marketing strategy, I need to make sure I am one of the first (if not the first) commenters on a subject leader's post. But, it is often down to luck that I am online when that person posts, or be online excessively, because I do not know when the influencers will post as LinkedIn does not include accurate times or metadata to inform the time and date of previous posts. e.g. 2d ago.

## Hypothesis 
If it is the case that people post with a regular schedule, e.g. 3pm every day, and I can find that out, then I can optimise my time online and know when to pay attention to certain accounts. 

## User Stories

- As a person looking to grow an audience on LinkedIn, 
	- I need to know when are the best times of the day (and potentially what day) to be on the platform so that I can get maximum exposure from being the early bird that catches the worm. 
	- I need to see a visual representation of when the influencers in my space have posted to give me an idea of key times to be on LinkedIn.
	- I want to manage a simple list of all of the influencers in my space so the visual representation above is updated with the latest posts.

## Acceptance Criteria

- The project is to be built in Flutter
- All state is to be managed using Provider.
- As a user I need to use the app as a native MacOS app.
- As a user when I open the app, I am given an a one page interface.

### List component 

- As a user....
	- When open the app, I am shown in the top left of the screen, a list with 3 defaults: #TODO 
		- Alice
		- Lara Acosta
		- the bald angry guy
	- When I go to the list there is a text field above the list with an add button to the right of the text field. 
		- the field is named Linkedin User URL
		- the placeholder text is #TODO
		- When I add a URL
			- check the URL for validity and show a message saying "checking"
				- if the URL is valid, make the button active.
				- if the URL is invalid, make the button disabled.
			- Given I have entered the URL and it is valid, when I click "add" the Name of the Linkedin User is added to the list
				- when the name is added, the get posts flow is started
			- given I have added a new person the text field and button returns to deafult state. 
		- Given a name is in the list, next to the name is a remove button
		- when the remove button is clicked, I am prompted to confirm or cancel.
			- when I click confirm, the name is removed from the list. 
### Get Posts Flow

- when I have added a URL(user) or
- when I have open the app as a refresh
	- then the users URL is scraped for all URLs to posts available on LinkedIn.
		- for each post, the datetime element is extracted from the post URL
		- this is entered into the app database as
			- primary key
			- user URL
			- post URL
			- datetime
			- hour interval date
				- given that the datetime has been added to the database
					- then the hour of the day and the date are extracted as an object to be stored
### Frequency Graph

- given all scans have finished, a visual representation of the frequency of posts in each 1hour frequency.
	- this is a grid of squares with day on the Y axis and hour on the X axis
	- for each occurrence of a post in that hourday, 10 is added to the lightness of the square. 

### Set Time Zone

- when I open the settings I can select my timezone from a drop-down menu. 



## Moving Forward

- This build is MacOS only, but will move to other platform later, most likely web and Windows native. 

This doesn't need to be perfect, or deployable, I will be using locally on my machine.

