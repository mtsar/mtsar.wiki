The API of Mechanical Tsar is designed in the RESTful style. Since that it is oftenly changed, it is reasonable to consider the `http://<server>:<port>/application.wadl` description as the only trustworthy source.

Method | Action | Description
-------|--------|------------
GET|`/version`|Get the Mechanical Tsar version.
GET|`/processes`|List the active processes.
GET|`/processes/{process}`|Get the process description.
GET|`/processes/{process}/workers`|List the process' workers.
POST|`/processes/{process}/workers`|Create a worker.
GET|`/processes/{process}/workers/{worker}`|Get the worker.
GET|`/processes/{process}/workers/tagged/{tag}`|Get a worker by the tag.
GET|`/processes/{process}/workers/{worker}/task`|Allocate a task to the worker.
DELETE|`/processes/{process}/workers`|Delete workers.
GET|`/processes/{process}/tasks`|List the process' tasks.
POST|`/processes/{process}/tasks`|Create a task.
GET|`/processes/{process}/tasks/{task}`|Get the task.
GET|`/processes/{process}/tasks/{task}/answers`|List the task answers.
POST|`/processes/{process}/tasks/{task}/answers`|Submit an answer to the task.
DELETE|`/processes/{process}/tasks`|Delete tasks.
GET|`/processes/{process}/answers`|List the process' answers.
GET|`/processes/{process}/answers/{answer}`|Get the answer.
DELETE|`/processes/{process}/answers`|Delete answers.

## Batch task uploading

It is possible to upload task batches using `multipart/form-data` by doing POST `/processes/{process}/tasks` with `file` parameter specifying the CSV file. The format is `external_id`, `type`, `description`, `answers`, `datetime`.

`$ curl -F file=@tasks.csv http://{endpoint}/processes/{process}/tasks`