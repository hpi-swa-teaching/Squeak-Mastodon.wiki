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

Expected behaviour
 - The sent toot will be displayed correctly in the timeline

# Archive mentions
## TC2: Archive a post you got mentioned in manually


# Reply-template management
## TC3: Write a new reply template (happy path)
**Preconditions:**
- you are registered and signed in on a mastodon server

**Steps:**
1. Reply-template management page
 a. Navigate to the Reply-Template management page

Expected behaviour:
 - a title and a content field are offered
 - a button exists, offering to add a new reply template

2. Add a new reply-template
 a. Enter a title within bound of 1 and 20 characters
 b. Enter a template content within bound of 1 and 500 characters
 c. Save the template

Expected behaviour:
 - Entering the title and content works as commonly expected, all keyboard clicks are accepted
 - The title and content length are automatically processed at runtime and correctly shown below the according fields
 - After clicking on the button, a success message is being displayed indicating that the template got saved successfully
 - You can find an according text file under `<squeak-root-path>/Contents/Resources/replyTemplates/<username>/`

## TC4: Write a new reply template without a title
**Preconditions**
- you are being registered and signed in on the mastodon instance

**Steps**
1. Reply-template management page
 a. Navigate to the Reply-Template management page

Expected behaviour:
 - a title and a content field are offered
 - a button exists, offering to add a new reply template

2. Add a new reply-template
 a. Enter no title
 b. Enter a template content within bound of 1 and 500 characters
 c. Save the template

Expected behaviour:
 - Entering the content works as commonly expected, all keyboard clicks are accepted
 - The content length is automatically processed at runtime and correctly shown below the according fields
 - After clicking on the button, an error message is being displayed, indicating that a title is required for a reply-template
 - You can find no according text file under `<squeak-root-path>/Contents/Resources/replyTemplates/<username>/`

## TC5: Write a new reply template without content
**Preconditions**
- you are being registered and signed in on the mastodon instance

**Steps**
1. Reply-template management page
 a. Navigate to the Reply-Template management page

Expected behaviour:
 - a title and a content field are offered
 - a button exists, offering to add a new reply template

2. Add a new reply-template
 a. Enter a title within bound of 1 and 20 characters
 b. Enter no template content
 c. Save the template

Expected behaviour:
 - Entering the content works as commonly expected, all keyboard clicks are accepted
 - The title length is automatically processed at runtime and correctly shown below the according fields
 - After clicking on the button, an error message is being displayed, indicating that a content is required for a reply-template
 - You can find no according text file under `<squeak-root-path>/Contents/Resources/replyTemplates/<username>/`

## TC6: Write a new reply template with title being too long
**Preconditions**
- you are being registered and signed in on the mastodon instance

**Steps**
1. Reply-template management page
 a. Navigate to the Reply-Template management page

Expected behaviour:
 - a title and a content field are offered
 - a button exists, offering to add a new reply template

2. Add a new reply-template
 a. Enter a title with more than 20 characters
 b. Enter a template content within bound of 1 and 500 characters
 c. Save the template

Expected behaviour:
 - Entering the title and content works as commonly expected, all keyboard clicks are accepted
 - The title and content length is automatically processed at runtime and correctly shown below the according fields
 - After clicking on the button, an error message is being displayed, indicating that the title is too long
 - You can find no according text file under `<squeak-root-path>/Contents/Resources/replyTemplates/<username>/`

## TC7: Write a new reply template with content being too long
**Preconditions**
- you are being registered and signed in on the mastodon instance

**Steps**
1. Reply-template management page
 a. Navigate to the Reply-Template management page

Expected behaviour:
 - a title and a content field are offered
 - a button exists, offering to add a new reply template

2. Add a new reply-template
 a. Enter a title within bounds of 1 and 20 characters
 b. Enter a template content with more than 500 characters
 c. Save the template

Expected behaviour:
 - Entering the title and content works as commonly expected, all keyboard clicks are accepted
 - The title and content length is automatically processed at runtime and correctly shown below the according fields
 - After clicking on the button, an error message is being displayed, indicating that the content is too long
 - You can find no according text file under `<squeak-root-path>/Contents/Resources/replyTemplates/<username>/`

## TC8: Edit a reply template

## TC9: Delete a reply template

# Replying to mentions
## TC10: Reply to a mention with a custom written answer

## TC11: Reply to a mention with a reply template

# Scheduled toots
## TC12: Write a new scheduled toot (happy path)

## TC13: Write a scheduled toot less than 5 minutes in the future


# Sort and filter of toot timelines

