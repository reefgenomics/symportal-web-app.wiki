Welcome to the symportal.org wiki!

This wiki is aimed to aid in the admin of the SymPortal.org website. It is not aimed at the enduser.

## Organisation of symportal.org
The symportal webpage runs on a [linode server](welcome.linode.com) which is linked to the [namecheap](namecheap.com) domain and has had the relevant records created to redirect all prefixes i.e. *.symportal.org.

The serving and routing of information largely follows the setup described [here](https://medium.com/ymedialabs-innovation/deploy-flask-app-with-nginx-using-gunicorn-and-supervisor-d7a93aa07c18).
[Nginx](https://www.nginx.com/) is used as a reverse proxy, that is passing traffic onto [Gunicorn](https://gunicorn.org/) that is managed by [Supervisor](http://supervisord.org/index.html). Gunicorn is serving a [Flask](http://flask.palletsprojects.com/en/1.1.x/) administered server backend for routing and integration with backend logic including integration with the SQL database (still to be setup but likely to happen using [SQLAlchemy](https://www.sqlalchemy.org/).

A single server block is setup for Nginx responsible for IPV4 and IPV6 inward traffic to both symportal.org and any prefix i.e. *.symportal.org. This traffic is proxy passed to the port that Gunicorn is listening.
As such when changing any of the webpage content, it is generally a good idea to have Gunicorn reread and then restart using the following commands:
```
$ sudo supervisorctl reread
$ sudo service supervisor restart
```

Supervisors status in conjunction with Gunicorn can be checked with:
```
$ sudo supervisorctl status
```

Similarly if any changes have been made to ports or domains a restart of ngnix may be required:
```
$ sudo nginx -t
$ sudo service nginx restart
```

The config files for both Supervisor and Nginx can be found at:
```
/etc/nginx/conf.d
/etc/supervisor/conf.d
```