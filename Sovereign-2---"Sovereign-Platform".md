The aim of this page is discus the goals of a mooted "Sovereign 2".

# Problems With Sovereign 1

* Requires a too much experience in Linux system administration to set-up and maintain. E.g. You need to know DKIM, DMARC, Postgresql, MySQL, Apache etc etc
* Requires too much time to set-up.
* Requires too much time to maintain.
* Does not work on Ubuntu.
* Cannot scale by design.
* Does not work with cloud (without set-up)?
* Needs manual configuration (OwnCloud is insecure by default).
* Configuration is not consistent.
* Hard to choose what components to install.
* Components are not isolated. 

# Goals Of Sovereign 2

* Reduce coupling and complexity by using Docker as the common unit of packaging deployment.
* Use environment variables for configuration.

# How?

Create a platform to run Docker packaged applications. The platform is a single server that has UFW, LetsEncrypt and Nginx installed on it. It runs multiple components each within a single container.