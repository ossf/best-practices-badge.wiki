# Overview
This project identifies best practices for Free/Libre and Open Source Software (FLOSS) and implements a badging system for those best practices. This site contains the source code for the project and allows the community to contribute back to the project.  While the software here will let you set up a test badging site, it does not contain all of the back end data required to perform an actual certification.  

The "BadgeApp" badging system is a simple web application that lets projects self-certify that they meet the criteria and show a badge. The real goal of this project is to encourage projects to apply best practices, and to help users determine which FLOSS projects do so. We believe that FLOSS projects that implement best practices are more likely to produce better and more secure software.  See the [Core Infrastructure Initiative (CII) Best Practices badge website](https://bestpractices.coreinfrastructure.org/) if you want to try to actually get a badge.

# Installation
It is possible install the "BadgeApp" web application, for either a development environment or for deployment. On most systems this is a fairly quick and painless process, however it is very much a beta ware script.

We provide a simple script that does the work, and we emphasize using widely-used tools designed for the purpose. Our installation approach installs a specific version of Ruby and specific versions of the Ruby gems that BadgeApp uses (including the ones in Rails). The web application is implemented with Ruby on Rails. In development we store data in SQLite; the production system stores the data in Postgres.  More specific instructions [are available here.](https://github.com/linuxfoundation/cii-best-practices-badge/blob/master/doc/INSTALL.md)

# Installation Tips

1. Be patient, if a specific part of the installation script does not work, it may be useful to run commands that fail directly from the command line.  

2. The script variables are not handled in a terribly robust way, such that CTRL-C/re-run script may not be successful. A simple fix may be deleting the .rbenv folder and re-running the script.

3. Using Mac OS X it may be necessary to install the postgresql server from macports rather than brew because of the way macports sets up the server.

4. It is possibly best to do everything within a virtual machine.  This will allow you to blow away mistakes and reset much quicker during the installation process.