The aim of this page is discus the goals of a mooted Docker based "Sovereign 2".

# Problems With Sovereign 1

* Requires a too much experience in Linux system administration to set-up and maintain. E.g. You need to know DKIM, DMARC, Postgresql, MySQL, Apache etc etc
* Requires too much time to set-up.
* Requires too much time to maintain.
* Does not work on Ubuntu (package version problems).
* Needs manual configuration (OwnCloud is insecure by default).
* Configuration is not consistent.
* Hard to choose what components to install.
* Components are not isolated. 

# Goals Of Sovereign 2

* Reduce coupling and complexity by using Docker as the common unit of packaging deployment.
* Use environment variables for configuration.

# How?

Create a platform to run Docker packaged applications. The platform is a single server that has UFW (security), LetsEncrypt  (certs) and Nginx (HTTP/S routing) installed on it. It runs multiple components each within a single container.

# How Does This Address Those Issues?

* Requires a too much experience in Linux system administration to set-up and maintain. 

You only need to understand Docker and Nginx.

* Requires too much time to set-up.

You just start the containers you need.

* Requires too much time to maintain.

If you have a problem with a container, you delete it. 

* Does not work on Ubuntu (package problems).

It will work.

* Needs manual configuration (OwnCloud is insecure by default).

It won't fix this.

* Configuration is not consistent.

Configuration by environment variables.

* Hard to choose what components to install.

Only run the containers you need. 

* Components are not isolated. 

Components are isolated.

# Other Benefits?

* Isolation will improve security.
* We can leverage any pre-built images.
* Images can be CV scanned.
* Components can be tested in isolation.