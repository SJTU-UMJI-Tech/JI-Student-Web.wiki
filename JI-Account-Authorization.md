## Base URL

[http://www.umji.sjtu.edu.cn/student/user/jiaccount](http://www.umji.sjtu.edu.cn/student/user/jiaccount)

## Input

We use HTTP GET method to receive the callback url.

`http://www.umji.sjtu.edu.cn/student/user/jiaccount?url=http%3A%2F%2Fwww.github.com%2F`

(The url above is parsed by PHP function `urlencode`)

You can add your custom http query, for example:

`http://www.umji.sjtu.edu.cn/student/user/jiaccount?url=http%3A%2F%2Fwww.github.com%2F?xx=yy`

The url will be checked by PHP function `filter_var($url, FILTER_VALIDATE_URL)`

If you pass an illegal url, we will return the message:

`url validation failed!`

## Return