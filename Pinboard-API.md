## Site statistic overview

### Request

    http://{pinboardHost.com}/server/{serverName}/{hostName}/overview.json

`{pinboardHost.com}` - your Intaro Pinboard URL-address

`{serverName}` - site whose information you want to receive

`{hostName}` - host whose information you want to receive (default - "all" - information about all hosts on this server)

### Request example
	
    http://pinboard.local/server/www.example.com/all/overview.json
	
### Response example

    {
        "req":[
            {
                "created_at":"2013-05-20 00:40:01",
                "req_time_90":"135",
                "req_time_95":"135",
                "req_time_99":"135",
                "req_time_100":"135",
                "mem_peak_usage_90":"6912",
                "mem_peak_usage_95":"6912",
                "mem_peak_usage_99":"6912",
                "mem_peak_usage_100":"6912"
            },
            {
                "created_at":"2013-05-21 09:05:01",
                "req_time_90":"83",
                "req_time_95":"83",
                "req_time_99":"83",
                "req_time_100":"83",
                "mem_peak_usage_90":"4864",
                "mem_peak_usage_95":"4864",
                "mem_peak_usage_99":"4864",
                "mem_peak_usage_100":"4864"
            }
        ],
        "req_per_sec":[
            {
                "created_at":"2013-05-20 00:40:02",
                "req_per_sec":"0.50"
            },
            {
                "created_at":"2013-05-21 09:05:02",
                "req_per_sec":"0.70"
            }
        ],
        "statuses":{
            "data":[
                {
                    "created_at":"2013-05-19 10:35:02",
                    "error_code":"500",
                    "error_count":"1"
                },
                {
                    "created_at":"2013-05-19 10:40:02",
                    "error_code":"500",
                    "error_count":"1"
                }
            ],
            "codes":{
                "500":"1ced1"
            }
        },
        "success":"true"
    }
	
`req` - data of request time and memory peak usage

`created_at` - time requests to server
   
`req_time_90`, `req_time_95`, `req_time_99`, `req_time_100` - maximum execution time of 90%, 95%, 99%, 100% of the "fastest" requests
   
`mem_peak_usage_90`, `mem_peak_usage_95`, `mem_peak_usage_99`, `mem_peak_usage_100` - memory usage 90%, 95%, 99%, 100% of the "fastest" requests

`req_per_seq` - data of requests per sec
   
`req_per_sec` - count of requests per sec

`statuses` - data of error statuses

`success` - flag request is successful