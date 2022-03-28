# Fix

This was actually documented in issue #329

--cap-add SYS_PTRACE


## Problem

I've recently started working on a CICD Pipeline for apache2buddy using docker images on the build agent, but I'm running into an issue where I get a division by zero error inside the docker container when analyzing memory usage.


## Backstory

I seem to recall fixing this several years ago by adding a certain capability using --cap-add=something. However this something isn't documented anywhere in my notes.  UPDATE I found that I had documented this in issue #329