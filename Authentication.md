**A master token never expires, and can be used to access all of your Google account. Secure it and treat it like a password.**

Steps to acquire a master token:
1. Install Docker if you do not already have it
2. In your preferred terminal run the following command:

```
$ docker run -it --name ha-google-get-token breph/ha-google-home_get-token /bin/bash

# inside container
root@<id>:/# python3 get_tokens.py`
```

3. From the printed output you should get the master token for the account you entered, it will start with: aas_et/. Copy the whole token without any additional spaces into the master token field when setting up a new service in the integration UI.

_\* The above instructions are provided as a helpful guide. Getting a master token is out of the scope of this project. Any errors should be reported to the owner of the docker image._