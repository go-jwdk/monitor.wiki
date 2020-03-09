# Stats API
## Get queue attributes

### Method

`GET`

### URL

`/api/v1/queues`

### Response 

**Example:**
```
{
    "queues": [{
        "name": "foo",
        "raw_name": "jwdk_foo",
        "visibility_timeout": 30,
        "delay_seconds": 3,
        "maximum_message_size": 204800,
        "message_retention_period": 345600,
        "dead_letter_target": "foo_dead_letter",
        "max_receive_count": "2",
    },{
        "name": "foo_dead_letter",
        "raw_name": "jwdk_foo",
        "visibility_timeout": 30,
        "delay_seconds": 0,
        "maximum_message_size": 204800,
        "message_retention_period": 345600,
        "dead_letter_target": "",
        "max_receive_count": "100",
    }]
}
```

## Get jobs

### Method

`GET`

### URL

`/api/v1/queues/:name/jobs`

### Response

**Example:**
```
{
    jobs: [{
        "sec_id": 123,
        "job_id": "774f4995-a2aa-466a-8f98-2214c667ec1c",
        "content": "{ \"foo\": \"bar\" }",
        "deduplication_id": "d450de4f-73dd-4f41-98fb-aa4607e81352",
        "group_id":          "apple",
        "invisible_until":   1581307816,
		"retry_count":       2,
        "enqueue_at":        1581307000,
    },{
        "sec_id": 124,
        "job_id": "33b4322d-c547-4303-983e-9bc1891c9bd2",
        "content": "{ \"hoge\": \"fuga\" }",
        "deduplication_id": "1193e2f9-464b-4d8a-a883-d963cc2cf6e4",
        "group_id":          "apple",
        "invisible_until":   1581307816,
	"retry_count":       2,
        "enqueue_at":        1581307000,
    }]
}
```