Welcome to the curl-links wiki!

This Curl script exactly mimics the wget command and its special features like the recursive download (-r), accept only feature in its initial development phase.

Why curl instead of wget?

There are some sites that return 404 Not Found, 500 Internal Server Error and still provides a  web page on web browsers.The problem has to be solved by the system administrator. 
Since wget stops when its status code says any of the above error, the download too stops.But curl is still possible to download the content when in such errors.