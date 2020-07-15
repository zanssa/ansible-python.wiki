# Automated Process for SRE-P Joiner and Leavers
Automate the processes for when SREs join or leave the team.

### Table of Contents
* [Automate adding and removing a Zabbix user](https://github.com/zanssa/ansible-sre/wiki#automate-adding-and-removing-a-zabbix-user)
* [Automate adding a GitLab user to / removing from a GitLab Group](https://github.com/zanssa/ansible-sre/wiki#automate-adding-a-gitlab-user-to--removing-from-a-gitlab-group)
* [Automate adding and removing a PagerDuty user](https://github.com/zanssa/ansible-sre/wiki#automate-adding-and-removing-a-pagerduty-user)
* [Automate adding and removing a Jenkins user](https://github.com/zanssa/ansible-sre/wiki#automate-adding-and-removing-a-jenkins-user)


### Automate adding and removing a Zabbix user
### Automate adding a GitLab user to / removing from a GitLab Group
### Automate adding and removing a PagerDuty user

> **pagerduty_user:**
> This is a custom Ansible module built to manage the creation of a user on PagerDuty when state is defined as present, and manage the removal of a user from PagerDuty when state is defined as absent.

> **Requirements**
> The below requirements are needed on the host that executes this module:
> * python >=2.6
> * ‘pdpyras’ Python module = 4.1.1
> * *  for installing PagerDuty python library: “pip install pdpyras”
> * * more information about the library can be found here.
> * PagerDuty API Access.

> Notes:
> * The module is written in python and follows the standard format as explained here.
> * The module can be used by ansible-playbook and it has been tested on that.
> * supports_check_mode is allowed in this module, which will help in reporting whether changes occur or not.


### Automate adding and removing a Jenkins user