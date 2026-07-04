This page covers manual integration tests for the features being implemented by Group 09

# Mentions
## TC1: Mention someone in a toot
**Preconditions:**
- two people are registered and signed in on the same mastodon server

**Steps:**
1. Mention the other person in a toot
 a. P1 navigates to the "New-Toot" page\
 b. P1 writes a new toot and mentions P2 with `@<p2-username>`
 
 Expected behaviour:
 - the Mastodon client displays the "New-Toot" page correctly
 - after sending the toot, a success message is being displayed shortly, indicating that the toot got sent successfully
 - the "New-Toot" page is ready for writing the next toot

2. Verify being mentioned
 a. P2 navigates to the "Home Timeline" page

# Archive mentions
## Archive a post you got mentioned manually


# Reply-template management
## Write a new reply template (happy path)
**Preconditions:**\
- you are registered and signed in on a mastodon server

**Steps:**\
1. 

## Write a new reply template without a title

## Write a new reply template without content

## Write a new reply template with title being too long

## Write a new reply template with content being too long

## Edit a reply template

## Delete a reply template

# Replying to mentions
## Reply to a mention with a custom written answer

## Reply to a mention with a reply template

# Scheduled toots
## Write a new scheduled toot (happy path)

## Write a scheduled toot less than 5 minutes in the future


# Sort and filter of toot timelines

