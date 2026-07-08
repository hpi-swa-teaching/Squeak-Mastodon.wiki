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

**Preconditions**
- you are registered and signed in on the Mastodon instance
- at least one toot does exist which mentions you

**Steps**
1. Mentions-Timeline
 a. Navigate to the Mentions-Timeline
 
 Expected behaviour:
 - the toot that mentions you, is being shown correctly
 - at the top of the page you have the chance to reach the Archive-Timeline

2. Archive the toot
 a. Click on the Archive-Button of the mention
 
 Expected behaviour:
 - the toot is being removed from the view
 - when navigating to the Archive-Timeline iwth the button above, you find the toot again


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
**Preconditions**
- a user is already registered and signed in on the mastodon instance
- the user has stored a reply-template

**Steps**
1. View the existing template
 a. Navigate to the Reply-template management page
 b. Click on the "Edit Reply-Template" button

Expected behaviour:
 - After clicking on the button, a dialogue window pops up, showing the title of the existing template (covered in a clickable button)

2. Load the template into the page
 a. Click on the title-button of the existing template
 
Expected behaviour:
 - the title and content of the template is being loaded into the correct fields of the main page

3. Edit the template
 a. Edit the content of the template
 b. Save your changes

Expected behaviour:
 - a success message is being shown, indicating that the template got edited successfully
 - the template is being saved correctly on `<squeak-root-path>/Contents/Resources/replyTemplates/<username>/<template-title>.txt`

## TC9: Delete a reply template

**Preconditions**
- a user is already registered and signed in on the mastodon instance
- the user has stored a reply-template

**Steps**
1. View the existing template
 a. Navigate to the Reply-template management page
 b. Click on the "Delete Reply-Template" button

Expected behaviour:
 - After clicking on the button, a dialogue window pops up, showing the title of the existing template (covered in a clickable button)

2. Load the template into the page
 a. Click on the title-button of the existing template
 
Expected behaviour:
 - a success message is being shown, indicating that the template got deleted successfully
 - the according template file is not being saved anymore on `<squeak-root-path>/Contents/Resources/replyTemplates/<username>/`

# Replying to mentions
## TC10: Reply to a mention with a custom written answer
**Preconditions**
- you are being registered and signed in on the mastodon server
- at least one toot exists, that mentioned you

**Steps**
1. Mentions-Timeline
 a. Navigate to the Mentions-Timeline

Expected behaviour:
 - you find the toot that mentioned you

2. Reply to the toot
 a. Click on the reply button of the mentioning toot
 b. Write an answer on the newly displayed page

Expected behaviour:
 - after clicking on the button you see a new page, offering you to answer the toot
 - after writing the toot and saving that text, you are being informed about the successful reply
 - the reply is correctly being sent

# Scheduled toots
## TC11: Write a new scheduled toot (happy path)
**Preconditions**
- you are registered and signed in on the mastodon instance

**Steps**
1. New-Toot page
 a. Navigate to the New-Toot page of the client
 b. Open the Schedule feature

Expected behaviour
 - the site offers the extension of the page for sending scheduled toots
 - the datepicker is correctly being shown
 - a new button appears offering to schedule a new toot

2. Schedule a toot
 a. Write the toot message
 b. Schedule the toot to a time more than 5 minutes into the future

Expected behaviour:
 - the message is correctly scheduled (to be verified over the home timeline)
 - the page offers the entering of the next message

## TC12: Write a scheduled toot less than 5 minutes in the future
**Preconditions**
- you are registered and signed in on the mastodon instance

**Steps**
1. New-Toot page
 a. Navigate to the New-Toot page of the client
 b. Open the Schedule feature

Expected behaviour
 - the site offers the extension of the page for sending scheduled toots
 - the datepicker is correctly being shown
 - a new button appears offering to schedule a new toot

2. Schedule a toot
 a. Write the toot message
 b. Schedule the toot to a time less equal 5 minutes into the future

Expected behaviour:
 - the message is not sent
 - an error message appears, informing you to select a larger schedule time

## TC13: Reschedule a planned toot
**Preconditions**
- you are registered and signed in on the matsodon instance
- at least one toot is already scheduled

**Steps**
1. Home Timeline
 a. Navigate to the Home Timeline

Expected behaviour:
 - the scheduled toot can be seen there

2. Reschedule the toot
 a. Click on the Reschedule-button
 b. Choose a new valid time in the dialogue window
 c. Save your choice

Expected behaviour:
 - the toot is correctly rescheduled
 - a success message is being shown

## TC14: Reply to a mention with a reply template
- you are being registered and signed in on the mastodon server
- at least one toot exists, that mentioned you
- at least one reply-template exists

**Steps**
1. Mentions-Timeline
 a. Navigate to the Mentions-Timeline

Expected behaviour:
 - you find the toot that mentioned you

2. Reply to the toot
 a. Click on the reply button of the mentioning toot
 b. Select the reply template for the answer of the toot

Expected behaviour:
 - after clicking on the button you see a new page, offering you to answer the toot
 - the reply template gets correctly inserted into the field
 - the reply is correctly being sent


## TC15: Sort the toot timelines
**Preconditions**
- you are registered and signed in on the mastodon instance

**Steps
1. Profile Timeline
 a. Navigate to the Profile Timeline

Expected behaviour:
 - all related toots are shown
 - a page header with the profile information is being displayed

2. Sort the toots
 a. Go through all sort options
 b. Verify for each options, that the toots got sorted correctly

Expected behaviour:
 - as stated in step 2b.

## TC16: Filter the toot timelines
**Preconditions**
- you are registered and signed in on the mastodon instance

**Steps
1. Profile Timeline
 a. Navigate to the Profile Timeline

Expected behaviour:
 - all related toots are shown
 - a page header with the profile information is being displayed

2. Sort the toots
 a. Go through all filter options
 b. Verify for each options, that the toots got sorted correctly

Expected behaviour:
 - as stated in step 2b.
