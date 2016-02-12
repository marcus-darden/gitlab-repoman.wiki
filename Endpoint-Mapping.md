## Goals

* Uniqname *CANNOT* have blackout values
* MMD would prefer no blackout values for course and assignment IDs
* JK would prefer consistent, guessable URLs
* MMD would prefer shortest possible URLs

## MMD's Mapping

Endpoint [Method]                                            | Description
-------------------------------------------------------------|------------
/                                                            | Homepage/Login
                                                             | 
/{uniqname}                                                  | Course creator's page
                                                             | 
/e/{uniqname}                                                | Edit course creator
/e/{uniqname} [POST]                                         | Execute course creator edits
/e/{uniqname}/course/new                                     | New course form
/e/{uniqname}/course/new [POST]                              | Execute course creation
                                                             | 
/{uniqname}/{course label}                                   | Course page
                                                             | 
/{uniqname}/e/{course label}                                 | Edit course
/{uniqname}/e/{course label} [POST]                          | Execute course edits
/{uniqname}/e/{course label}/staff                           | Edit course staff
/{uniqname}/e/{course label}/staff [POST]                    | Execute course staff edits
/{uniqname}/e/{course label}/roster                          | Edit course roster
/{uniqname}/e/{course label}/roster [POST]                   | Execute course roster edits
/{uniqname}/e/{course label}/assignment/new                  | New assignment form
/{uniqname}/e/{course label}/assignment [POST]               | Execute assignment creation
                                                             | 
/{uniqname}/{course label}/{assignment label}                | Assignment page
                                                             | 
/{uniqname}/{course label}/e/{assignment label}              | Edit assignment
/{uniqname}/{course label}/e/{assignment label} [POST]       | Execute assignment edits
/{uniqname}/{course label}/e/{assignment label}/teams        | Edit teams
/{uniqname}/{course label}/e/{assignment label}/teams [POST] | Execute team edits

## JK's Mapping

### Blackouts

* Course Name: `edit` (due to editing the user's profile), `course` (due to course creation)

Both blackouts could go away if the pattern changed to: `/{uniqname}/course/{course label}`

Endpoint [Method]                                            | Description
----------------------------------------------------------------------|------------
/                                                                     | Homepage/Login
                                                                      |
/{uniqname}                                                           | Course creator's page
/{uniqname}/edit (blackout `edit`)                                    | Edit course creator
/{uniqname} [POST]                                                    | Execute course creator edits
                                                                      |
/{uniqname}/course (blackout `course`)                                | New course form
/{uniqname}/course [POST]                                             | Execute course creation
                                                                      |
/{uniqname}/{course label}                                            | Course page
/{uniqname}/{course label}/edit                                       | Edit course
/{uniqname}/{course label} [POST]                                     | Execute course edits
                                                                      |
/{uniqname}/{course label}/staff                                      | Course staff page
/{uniqname}/{course label}/staff/edit                                 | Edit course staff
/{uniqname}/{course label}/staff [POST]                               | Execute course staff edits
                                                                      |
/{uniqname}/{course label}/roster                                     | Course roster page
/{uniqname}/{course label}/roster/edit                                | Edit course roster
/{uniqname}/{course label}/roster [POST]                              | Execute course roster edits
                                                                      |
/{uniqname}/{course label}/assignment                                 | New assignment form (no blackout!)
/{uniqname}/{course label}/assignment [POST]                          | Execute assignment creation
                                                                      |
/{uniqname}/{course label}/assignment/{assignment label}              | Assignment page
/{uniqname}/{course label}/assignment/{assignment label}/edit         | Edit assignment
/{uniqname}/{course label}/assignment/{assignment label} [POST]       | Execute assignment edits
                                                                      |
/{uniqname}/{course label}/assignment/{assignment label}/teams        | Teams page
/{uniqname}/{course label}/assignment/{assignment label}/teams/edit   | Edit teams
/{uniqname}/{course label}/assignment/{assignment label}/teams [POST] | Execute team edits
