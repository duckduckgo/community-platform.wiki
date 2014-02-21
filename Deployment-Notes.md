- https://github.com/jbarrett/community-platform/blob/master/docs/live_to_view.pod
- https://github.com/jbarrett/community-platform/blob/master/docs/backup.pod

TODO: Integrate info below into existing deployment docs, when nearing completion for offline access.

# Community Platform Deployment

## release.sh

In [script/ddgc_release.sh](https://github.com/jbarrett/community-platform/blob/master/script/ddgc_release.sh), supplying the first parameter "view" or "prod" will set the target host to staging or live platform :

```bash
if [ "$1" = "view" ];
then
	DDGC_RELEASE_HOSTNAME="view.dukgo.com"
else 	if [ "$1" = "prod" ];
	then
		DDGC_RELEASE_HOSTNAME="duck.co"
	fi
fi
```

The second parameter is a release tarball name, so to deploy v0.940 to staging it would be invoked like so:

`community-platform $ script/ddgc_release.sh view DDGC-0.940.tar.gz`

The script runs several commands over ssh as the ddgc user. We'll go through each of these now.

```bash
	rm -rf ~/deploy &&
	mkdir ~/deploy
```

~/deploy is the target directory for the installation.

We then copy the release tarball over to this remote directory with scp, and start running commands over ssh again:

```bash
	. /home/ddgc/perl5/perlbrew/etc/bashrc &&
	. /home/ddgc/ddgc_config.sh &&
```

Initialising perlbrew and DDGC config - ddgc_config.sh exports environment variables for the DDGC application, database/email/XMPP etc. credentials. ddgc_config.sh is not and should not be in public revision control, it is created on a per-host basis.

```bash
	cd ~/deploy &&
	tar xz --strip-components=1 -f $2 &&
```

Extract the tarball, omitting the top level directory from path names (DDGC-0.940/ in our example).

```bash
	cpanm -n --installdeps . &&
	duckpan DDGC::Static &&
```

Install dependencies and static site elements.

```bash
	touch ~/ddgc_web_maintenance &&
	echo Stopping current system... && 
	sudo /usr/local/sbin/stop_ddgc.sh && 
```

Create a "maintenance" flag - other processes (e.g. nginx) can check for the existence of this to detect ongoing maintenance.

The stop_ddgc.sh script signals daemontools to stop the ddgc_web_fastcgi.pl process.

```bash
	echo Copying new files in place... && 
	. /home/ddgc/perl5/perlbrew/etc/bashrc &&
	. /home/ddgc/ddgc_config.sh &&
```

Initialising perlbrew again / DDGC config... is this necessary here?


```bash
	mv ~/live ~/backup/$CURRENT_DATE_FILENAME &&
	mv ~/deploy ~/live &&
```

Backup live, move deployed code to live endpoint.

```bash
	rm -rf ~/cache &&
	mkdir ~/cache &&
```

Recreate cache directory.

```bash
	cp -ar ~/live/share/docroot/* ~/docroot/ &&
	cp -ar ~/live/share/docroot_duckpan/* ~/ddgc/duckpan/ &&
```

Relocate static elements - ~/live/share/docroot/ contains DDGC static/error pages, ~/live/share/docroot_duckpan/  contains duckpan.org static/error pages.

```bash
	echo Starting new system... && 
	sudo /usr/local/sbin/start_ddgc.sh &&
```

start_ddgc.sh signals daemontools to start ddgc_web_fastcgi.pl process and removes the ddgc_web_maintenance flag.

```bash
	. /home/ddgc/perl5/perlbrew/etc/bashrc &&
	. /home/ddgc/ddgc_config.sh &&
```

...

```bash
	cd ~/live &&
	script/ddgc_add_duckpan_dist.pl ddgc $2
```

Adds the community-platform dist to duckpan.



### Questions / Recommendations:

When is script/ddgc_db_autoupgrade.pl performed?

Would deploying to a dated directory (e.g. ~/deploy/ddgc-201402181145) and making ~/live a symlink to this allow for atomic upgrade process and backups in one step?

Does the perlbrew/DDGC environment need to be imported multiple times?

Is this script used?

## ddgc_db_autoupgrade.pl

This script generates a [`SQL::Translator::Diff`](https://metacpan.org/pod/SQL::Translator::Diff) between the currently deployed schema and the new one described in `DBIx::Class schema` in `DDGC::DB`.

### Questions / Recommendations:

Should we use schema versioning + `DBIx::Class::DeploymentHandler`?

## ddgc_web_fastcgi.pl

Launched by daemontools like so:

```bash
perl /home/ddgc/live/script/ddgc_web_fastcgi.pl --listen 127.0.0.1:8989 --nproc 5 -p /home/ddgc/web.pid ddgc 2>&1
```

Uses [`Catalyst::ScriptRunner`](https://metacpan.org/pod/Catalyst::ScriptRunner):

```perl
Catalyst::ScriptRunner->run('DDGC::Web', 'FastCGI');
```

...to run [`Catalyst::Script::FastCGI`](https://metacpan.org/pod/Catalyst::Script::FastCGI) with the `DDGC::Web` application loaded.

## nginx configs - duck.co



## nginx configs - duckpan.org

Simply serves the static pages in /home/ddgc/ddgc/duckpan, in summary:

```
        index   index.html;
        location / {
                root                    /home/ddgc/ddgc/duckpan;
        }
```

Set the default index page to index.html (index pages contain the Dashing DuckPAN Duck ASCII : http://duckpan.org/ - smashing!)

```
        error_page      403     /forbidden.html;
```

Serve forbidden.html for any forbidden pages - requests for directory listings and such.

```
        error_page      404     = @404;
        
        location @404 {
                rewrite ^/perldoc/(.*) https://metacpan.org/module/$1 redirect;
                rewrite ^ /notfound.html redirect;
        }
```

Requests for non-existant pages are:

- served notfound.html in normal circumstances or...
- Redirected to metacpan if they are a request for non-existent perl module docs.

### Questions / Recommendations:

Should duckpan.org have a config for HTTPS (even with a self signed cert)?

A misbehaving or misconfigured client requesting HTTPS urls with be redirected to the first site nginx configured with SSL (in this case, duck.co) and be returned a 404.

Is the metacpan redirect useful? Not sure what the use-case is.