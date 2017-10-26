Updating Let's Encrypt is not trivial and their `cert-auto` is not as `auto` as one would desire. The certificates last some finite period of time so one day, they will need to be updated. Here are the steps that will save you from destroying all you hold dear.

The first incorporation of Let's Encrypt certificates was performed in [Issue-17][2], which the follow steps are based on.

1. Download the `cert-auto` script to the host from [certbot installation page][1]. Put it in the home directory. It might even be there for you, already.
2. Let's start with the staging environment of Let's Encrypt to make sure we don't mess up prod. There is also a max failure rate for prod Let's Encrypt, so this is an all-around good approach. To download the certs (remember to specify your email - the WAISN list email gets bounced):
```
sudo ./certbot-auto \
   --manual \
   --staging \
   -m YOUR_EMAIL_HERE \
   -d rapidsms-alert-sys-env.h8iff8nwke.us-west-2.elasticbeanstalk.com \
   certonly 
```

[1]: https://certbot.eff.org/#pip-apache
[2]: https://github.com/ColectivaLegal/SmsAlertSystem/issues/17
