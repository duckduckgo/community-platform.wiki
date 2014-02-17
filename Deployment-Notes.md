# Community Platform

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

Initialising perlbrew and DDGC config.

```bash
	cd ~/deploy &&
	tar xz --strip-components=1 -f $2 &&
```

Extract the tarball, omitting the top level directory from path names (DDGC-0.940 in our example).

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

Create a "maintenance" flag - other processes can check for the existence of this to detect ongoing maintenance.

```bash
	echo Copying new files in place... && 
	. /home/ddgc/perl5/perlbrew/etc/bashrc &&
	. /home/ddgc/ddgc_config.sh &&
```

Initialising perlbrew again / DDGC config... is this necessary?


```bash
	mv ~/live ~/backup/$CURRENT_DATE_FILENAME &&
	mv ~/deploy ~/live &&
```

```bash
	rm -rf ~/cache &&
	mkdir ~/cache &&
```

```bash
	cp -ar ~/live/share/docroot/* ~/docroot/ &&
	cp -ar ~/live/share/docroot_duckpan/* ~/ddgc/duckpan/ &&
```

```bash
	echo Starting new system... && 
	sudo /usr/local/sbin/start_ddgc.sh &&
	. /home/ddgc/perl5/perlbrew/etc/bashrc &&
	. /home/ddgc/ddgc_config.sh &&
```

```bash
	cd ~/live &&
	script/ddgc_add_duckpan_dist.pl ddgc $2
```

## ddgc_config.sh

## /usr/local/sbin/stop_ddgc.sh


