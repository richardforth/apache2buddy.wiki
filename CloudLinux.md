CloudLinux is not supported.

CloudLinux isn't available to me in my cloud for testing. only the following Distro's are supported:

CentOS 6, 7
RHEL 6, 7
Debian 6, 7, 8
Ubuntu 12.04, 14.04, 16.04

EDIT: Previously I removed a line that mentioned "upcoming changes", as I couldnt remember what they were.

I remembered what the "upcoming changes" were now, I did a load of pRs last night from staging and a new feature I have added is

--skip-os-version-check or -O

It may do unpredictable things but it will stop it moaning about things like Fedora and Cloudlinux etc not being supported and exiting prematurely. use it at your own risk.

Hope that helps.