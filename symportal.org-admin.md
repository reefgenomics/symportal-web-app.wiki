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

## Data display strategies
Data for The Portal is largely displayed using a combination of [D3.js](https://d3js.org/) and vanilla js operating on a canvas object. We were having problems with [jank](https://developers.google.com/web/fundamentals/performance/rendering/?hl=en) when working only with D3.js via svg objects due to the number of svg nodes we were creating and trying to transition with. Here are a few articles discussing the problem and also some of the viable work arounds:

https://engineering.mongodb.com/post/digging-into-d3-internals-to-eliminate-jank-over-large-data-sets

https://engineering.mongodb.com/post/d3-round-two-how-to-blend-html5-canvas-with-svg-to-speed-up-rendering/

https://bocoup.com/blog/d3js-and-canvas

## github setup
### local dev
On my local machine where most of this repo's code will be developed I have created a file:

> `sp_flask_launcher.py`
> ``` python
> from sp_app import app
> ```

On my system I have set `FLASK_APP=sp_flask_launcher.py`
When in the symportal.org directory (base git dir) the development server can be run using:
```
$ flask run
```

The webpage can the be tested at `localhost:5000`

### production
I have this git repo cloned on the linode server and on my test AWS server. I have the Gunicorn setup pointing directly at the sp_app module that is part of the repo. As such, when a change is made to the repo origin/master, this can be merged into the remote server's version (`git fetch` `git merge origin/master`), the Gunicorn reread and restart commands should also be made and then the changes should be seen at symportal.org or on the test AWS server.

#### Changes to the database
Before making changes to the database, the SymPortal.org database should be locked (suspend symportal.org if necessary), the db transferred down to local where changes can be made before passing back up to sp.org. It is important that the SP datadabase is locked so that no changes to user pass word hashes are allowed while the database is being upgraded locally. Database migrations are committed to the repo.

### Flask primer
This is an excellent primer for flask:
https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-i-hello-world