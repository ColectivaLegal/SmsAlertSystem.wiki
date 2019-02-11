## Deploying new Version

See the `README` as part of the project.

## Users unable to sign up

First check the Twilio console for hints. This will provide information like whether the service is returning 400s for example.

If the issue looks to be server side, **ssh** into the box. There are a few log files to check:
* **/var/log/httpd/error_log**: contains error logs from service

## Application directory

The application directory on the Elastic Beanstalk EC2 instance is:
```
/opt/python/current/app
```
