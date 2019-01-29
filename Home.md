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


## Commits
Atomic commits should be made with the format:

`[story-type #[pivotal-tracker-id]] Description of task that has been implemented. `

`story-type` - Indicates the context of the branch. Should be one of:

- Feature
- Chore
- Bug

### Example
`[Feature #111504652] Add status code assertion in tests`

### Environment Variables 
```
DATABASE_URL: Connection string for postgres database
DATABASE_USER: The Username to access postgres database
DATABASE_NAME: The database name used by Authors heaven project
DATABASE_PORT:  Port used to connect to postgres database
DATABASE_PASSWORD : Password to connect to postgres database
DATABASE_HOST: postgres database host
```