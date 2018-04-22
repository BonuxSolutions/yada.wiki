Authorization for all APIs is of type Basic Auth.
Two users are defined with name/password: admin/admin and user/user

Responses of APIs are not yet HATEOAS compliant

* GET: http://localhost:8080/yada/todos/
response status: 200
response body:
`[
    {
        "task": "do some stuff",
        "taskState": "NEW",
        "closeReason": null,
        "taskStart": "2018-04-14 00:30:31",
        "taskEnd": "2018-04-15 00:30:31",
        "links": [
            {
                "rel": "self",
                "href": "http://localhost:8080/yada/1",
                "hreflang": null,
                "media": null,
                "title": null,
                "type": null,
                "deprecation": null
            }
        ]
    }
]`
* GET: http://localhost:8080/yada/todos/{id}
response status: 200
response body:
`[
    {
        "task": "do some stuff",
        "taskState": "NEW",
        "closeReason": null,
        "taskStart": "2018-04-14 00:30:31",
        "taskEnd": "2018-04-15 00:30:31",
        "links": [
            {
                "rel": "self",
                "href": "http://localhost:8080/yada/1",
                "hreflang": null,
                "media": null,
                "title": null,
                "type": null,
                "deprecation": null
            }
        ]
    }
]`
* POST: http://localhost:8080/yada/todos/
response status: 201
request body:
`{
	"task":"do some stuff",
	"taskStart":"2018-04-14 00:30:31",
	"taskEnd":"2018-04-15 00:30:31"
}`
* PUT: http://localhost:8080/yada/todos/{id}
response status: 202
message body:
`{
	"task":"do some stuff",
	"taskState":"CLOSED",
	"closeReason":"DONE",
	"taskStart":"2018-04-14 00:30:31",
	"taskEnd":"2018-04-15 00:30:31"
}`
* DELETE: http://localhost:8080/yada/todos/{id}
response status: 202
