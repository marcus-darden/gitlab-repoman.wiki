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

This is a work in progress!

Endpoint [Method]                                            | Description
-------------------------------------------------------------|------------
/                                                            | Homepage/Login
                                                             | 
/{uniqname}                                                  | Course creator's page
                                                             | 
/{uniqname}/edit                                             | Edit course creator
/{uniqname} [POST]                                           | Execute course creator edits
/{uniqname}/course/new (blackout `new`)                      | New course form
/{uniqname}/course [POST]                                    | Execute course creation
                                                             | 
/{uniqname}/course/{course label}                            | Course page
                                                             | 
/{uniqname}/course/{course label}/edit                       | Edit course
/{uniqname}/course/{course label} [POST]                     | Execute course edits
/{uniqname}/course/{course label}/staff                      | Edit course staff
/{uniqname}/course/{course label}/staff [POST]               | Execute course staff edits
/{uniqname}/course/{course label}/roster                     | Edit course roster
/{uniqname}/course/{course label}/roster [POST]              | Execute course roster edits
/{uniqname}/course/{course label}/assignment/new (blackout `new`) | New assignment form
/{uniqname}/course/{course label}/assignment [POST]          | Execute assignment creation
                                                             | 
/{uniqname}/course/{course label}/assignment/{assignment label}                | Assignment page
                                                             | 
/{uniqname}/course/{course label}/assignment/{assignment label}/edit              | Edit assignment
/{uniqname}/course/{course label}/assignment/{assignment label} [POST]       | Execute assignment edits
/{uniqname}/course/{course label}/assignment/{assignment label}/teams        | Edit teams
/{uniqname}/course/{course label}/assignment/{assignment label}/teams [POST] | Execute team edits
