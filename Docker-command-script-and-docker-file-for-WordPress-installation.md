**WordPress with Docker:**

1. Docker file: [Download docker file on localhost (Mac OS X)](https://gist.github.com/anhtrambt/1423d8f76dcd3aeda61e3cd1488ea708)

2. Run some command lines:

`docker-compose up [-d]`
or `docker-compose -f your-docker-file.yml up [-d]`

Strong recommend `up` instead `up -d`, it shows what is running, and you can debug from log lines.

What will happen after running this command? 
- Download the latest WordPress version ad __wp-html__ directory
- Initiation MySQL as __mysql__ directory

![](https://www.dropbox.com/s/s9hff1c210fup4h/demo-directory.png?dl=0)

__Folder structure with docker compose__

![](https://www.dropbox.com/s/jwuw1vnqoulzzwg/first-install-WP.png?dl=0)

__First installation your WordPress site__