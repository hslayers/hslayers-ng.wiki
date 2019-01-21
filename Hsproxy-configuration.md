Hsproxy is a cgi python script, which helps to overcome CORS restrictions in wms and ajax requests.

## Running hsproxy through uwsgi + nginx

Compile uwsg with cgi support as described here https://uwsgi-docs.readthedocs.io/en/latest/CGI.html

`curl http://uwsgi.it/install | bash -s cgi /tmp/uwsgi`

(Doesn't have to be /tmp, but absolute path is necessary)

Create a cgi.ini file for uwsgi configuration with contents:

`[uwsgi]`
`#plugins = cgi`
`socket = /tmp/uwsgi.sock`
`cgi = /cgi-bin=/srv/http/cgi-bin`
`chmod-socket = 664`
`uid = http`
`gid = http`


Download hsproxy.cgi script and put it into /srv/http/cgi-bin:


 