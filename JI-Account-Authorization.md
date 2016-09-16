## Base URL

[http://www.umji.sjtu.edu.cn/student/user/jiaccount](http://www.umji.sjtu.edu.cn/student/user/jiaccount)

## Input

We use HTTP GET method to receive the callback url.

`http://www.umji.sjtu.edu.cn/student/user/jiaccount?url=http%3A%2F%2Fwww.github.com%2F`

(The url above is parsed by PHP function `urlencode`)

You can add your custom http query, for example:

`http://www.umji.sjtu.edu.cn/student/user/jiaccount?url=http%3A%2F%2Fwww.github.com%2F?xx=yy`

The url will be checked by PHP function `filter_var($url, FILTER_VALIDATE_URL)`

## Return

If you pass an illegal url, we will return the message:

`url validation failed!`

If the user login through JAccount successfully, we will return the data through HTTP GET method to the url you provided.

The data format is shown below:

| Key        | Value             |
| ---------- |:-----------------:|
| result     | "success"         | 
| jaccount   | JAccount username | 
| user_id    | SJTU ID           | 
| name       | Chinese name      | 
