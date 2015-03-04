# User Interace Deployment

This guide will allow you to deploy a UMD3 User Interface with _perun_ and _CVMFS_ integration. Want something else ? We don't have that yet.

# An important note about users

***Perun and YAIM will mess with your users***

Site administrator, you need to spend a bit of time thinking about how you want to handle this. We don't provide workarounds for every situation (yet).

What we proide is a playbook that will deploy grid middleware on a machine, and configure it to allow VO's of your choosing. It will be a _slave_ to Perun 