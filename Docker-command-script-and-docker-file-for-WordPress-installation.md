**WordPress with Docker:**

1. Docker file: [Download docker file on localhost (Mac OS X)](https://gist.github.com/anhtrambt/1423d8f76dcd3aeda61e3cd1488ea708)

2. Run some command lines:

`docker-compose up [-d]`
or `docker-compose -f your-docker-file.yml up [-d]`

Strong recommend `up` instead `up -d`, it shows what is running, and you can debug from log screen.

What will happen after running this command? 
- Download the latest WordPress version ad __wp-html__ directory
- Initiation MySQL as __mysql__ directory


![command line](https://github.com/anhtrambt/SKP/blob/217dac96c6c78e29e39a406b4a57c3b2a60b8c13/demo-directory.png?raw=true)

![haha](https://github.com/anhtrambt/SKP/blob/217dac96c6c78e29e39a406b4a57c3b2a60b8c13/first-install-WP.png)

![haha](https://github.com/anhtrambt/SKP/blob/anhtrambt-images/docker-compose-up-d.png)

What will happen if you type `docker-compose up -d`