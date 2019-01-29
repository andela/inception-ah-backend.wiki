# Group GIT conventions and work flow

## Branch Naming
Branches created should be named using the following format:

`
{story type}-{2-3 word summary}-{pivotal tracker id}
`
`story-type: `Indicates the context of the branch and should be one of:
- ft == Feature
- ch == Chore
- bg == Bug

`Story Summary` -  Short 2-3 words summary about what the branch contains

### Example
`ft-resources-rest-endpoints-111504508`

## PR Naming
The PR title should be named using the following format:

`#[STORY_ID] Story description`

### Example
`#111504508 Build out REST Endpoints for Resources (CRUD)`

## PR Description Template (Markdown)

The description of the PR should contain the following headings and corresponding content in Markdown format.

```#### What does this PR do?
 #### Description of Task to be completed?
 #### How should this be manually tested?
 #### Any background context you want to provide?
 #### What are the relevant pivotal tracker stories?
 #### Screenshots (if appropriate)
 #### Questions:
```
![](https://s3.amazonaws.com/upload.screenshot.co/640ed8ac7f)


## Commits Message
A commit message consists of a header, a body and a footer, separated by a blank line.

Any line of the commit message cannot be longer than 100 characters! This allows the message to be easier to read on github as well as in various git tools.

```
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

### Message Header

The message header is a single line that contains succinct description of the change containing a type, an optional scope and a subject.

#####`<type>` This describes the kind of change that this commit is providing.

- feat (feature)
- fix (bug fix)
- docs (documentation)
- style (formatting, missing semi colons, …)
- refactor
- test (when adding missing tests)
- chore (maintain)

#####`<scope>` Scope can be anything specifying place of the commit change. For example events, kafka, userModel, authorization, authentication, loginPage, etc...

#####`<subject>` This is a very short description of the change.

use imperative, present tense: “change” not “changed” nor “changes”
don't capitalize first letter
no dot (.) at the end

## Message Body

- just as in subject use imperative, present tense: “change” not “changed” nor “changes”
- includes motivation for the change and contrasts with previous behavior

http://365git.tumblr.com/post/3308646748/writing-git-commit-messages

http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html

## Message Footer

Finished, fixed or delivered stories should be listed on a separate line in the footer prefixed with "Finishes", "Fixes" , or "Delivers" keyword like this:

`[(Finishes|Fixes|Delivers) #TRACKER_STORY_ID]`

## Message Example

```
feat(kafka): implement exactly once delivery

- ensure every event published to kafka is delivered exactly once
- implement error handling for failed delivery

[Delivers #130635935]
```
`#[STORY_ID] [Story description]`
### Example
``

### Environment Variables 
```
DATABASE_URL: Connection string for postgres database
DATABASE_USER: The Username to access postgres database
DATABASE_NAME: The database name used by Authors heaven project
DATABASE_PORT:  Port used to connect to postgres database
DATABASE_PASSWORD : Password to connect to postgres database
DATABASE_HOST: postgres database host
```