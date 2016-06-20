The API of Mechanical Tsar is designed in the RESTful style. Since that it is oftenly changed, it is reasonable to consider the `http://<server>:<port>/application.wadl` description as the only trustworthy source.

Method | Action | Description
-------|--------|------------
GET|`/version`|Get the Mechanical Tsar version.
GET|`/stages`|List the active stages.
GET|`/stages/{stage}`|Get the stage description.
GET|`/stages/{stage}/workers`|List the stage workers.
POST|`/stages/{stage}/workers`|Create a worker.
GET|`/stages/{stage}/workers/{worker}`|Get the worker.
GET|`/stages/{stage}/workers/tagged/{tag}`|Get a worker by the tag.
GET|`/stages/{stage}/workers/{worker}/task`|Allocate a task to the worker.
DELETE|`/stages/{stage}/workers`|Delete workers.
GET|`/stages/{stage}/tasks`|List the stage tasks.
POST|`/stages/{stage}/tasks`|Create a task.
GET|`/stages/{stage}/tasks/{task}`|Get the task.
GET|`/stages/{stage}/tasks/{task}/answers`|List the task answers.
POST|`/stages/{stage}/tasks/{task}/answers`|Submit an answer to the task.
DELETE|`/stages/{stage}/tasks`|Delete tasks.
GET|`/stages/{stage}/answers`|List the stage answers.
GET|`/stages/{stage}/answers/{answer}`|Get the answer.
DELETE|`/stages/{stage}/answers`|Delete answers.

## Batch task uploading

It is possible to upload task batches by doing POST `/stages/{stage}/tasks` with the `file` parameter specifying the CSV file passed as the `multipart/form-data` MIME type. The format is `tags`, `type`, `description`, `answers`, `datetime`.

`$ curl -F file=@tasks.csv http://{endpoint}/stages/{stage}/tasks`