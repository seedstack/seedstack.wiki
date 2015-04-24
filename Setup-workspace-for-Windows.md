This guide presents how to setup a SeedStack workspace in a Windows environement behind a proxy. So it explains how to get good cygwin defaults, how to create a SSH key and register it in your GitHub account. And finally get the stack working.

## Install Babun
Babun is a pre-configured cygwin which comes with a lot of interesting features. Download it here: http://babun.github.io/.

## Babun proxy configuration
Add a proxy configuration if needed. Edit the ~/.babunrc file and uncomment the line below:

    #export http_proxy=http://<user>:<password>@<url>:<port>
    #export https_proxy=$http_proxy
    #export ftp_proxy=$http_proxy
    #export no_proxy=localhost

## Babun SSH configuration
To use ssh commands, we suggest you to install a SSH key. Follow this [github documentation](https://help.github.com/articles/generating-ssh-keys/)

## Clone the github repository
In a babun command line, clone the repository: 

    git clone git@github.com:seedstack/seedstack.git

## Install the repository

    cd seedstack
    make init

## Fork the repository
Before to start, fork the repository to your github environment:

    make setup-fork
    Enter module name: <seed module>. For example: seed
    Enter fork url: <git seed url>. For example: git@github.com:<username>/<seed git module>

