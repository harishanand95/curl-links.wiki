Welcome to the curl-links wiki!

This Curl script exactly mimics the wget command and its special features like the recursive download (-r), accept only feature in its initial development phase.

Why curl instead of wget?

There are some sites that return 404 Not Found, 500 Internal Server Error and still displays a  web page on some browsers.The problem is with system administrator configuration. 
Since wget stops when its status code says any of the above error, the download too stops. Unlike wget,curl is still possible to download the content even in such errors.