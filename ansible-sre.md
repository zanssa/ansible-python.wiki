# Automated Process for SRE-P Joiner and Leavers
Automate the processes for when SREs join or leave the team.

### Table of Contents
* [Automate adding and removing a Zabbix user](https://github.com/zanssa/ansible-sre/wiki/ansible-sre#automate-adding-and-removing-a-zabbix-user)
    * [Add a user to Zabbix](https://github.com/zanssa/ansible-sre/wiki/ansible-sre#add-a-user-to-zabbix)
    * [Remove a user from Zabbix](https://github.com/zanssa/ansible-sre/wiki/ansible-sre#remove-a-user-from-zabbix)
* [Automate adding a GitLab user to / removing from a GitLab Group](https://github.com/zanssa/ansible-sre/wiki/ansible-sre#automate-adding-a-gitlab-user-to--removing-from-a-gitlab-group)
    * [Add a User to GitLab Group](https://github.com/zanssa/ansible-sre/wiki/ansible-sre#add-a-user-to-gitlab-group)
    * [Remove a User from GitLab Group](https://github.com/zanssa/ansible-sre/wiki/ansible-sre#remove-a-user-from-gitlab-group)
* [Automate adding and removing a PagerDuty user](https://github.com/zanssa/ansible-sre/wiki/ansible-sre#automate-adding-and-removing-a-pagerduty-user) 
   * [Add a User to PagerDuty](https://github.com/zanssa/ansible-sre/wiki/ansible-sre#add-a-user-to-pagerduty)
   * [Remove a User from PagerDuty](https://github.com/zanssa/ansible-sre/wiki/ansible-sre#remove-a-user-from-pagerduty)
* [Automate adding and removing a Jenkins user](https://github.com/zanssa/ansible-sre/wiki/ansible-sre#automate-adding-and-removing-a-jenkins-user)
   * [Add a User to Jenkins](https://github.com/zanssa/ansible-sre/wiki/ansible-sre#add-a-user-to-jenkins)
   * [Remove a User from Jenkins](https://github.com/zanssa/ansible-sre/wiki/ansible-sre#remove-a-user-from-jenkins)
* [Automate assign/unassign permissions to Jenkins user](https://github.com/zanssa/ansible-sre/wiki/ansible-sre#automate-assignunassign-permissions-to-jenkins-user)
   * [Add a Role to Jenkins User](https://github.com/zanssa/ansible-sre/wiki/ansible-sre#add-a-role-to-jenkins-user)
   * [Remove a User Role from a Jenkins User](https://github.com/zanssa/ansible-sre/wiki/ansible-sre#remove-a-user-role-from-a-jenkins-user)

### Automate adding and removing a Zabbix user

**zabbix_user**

This is a custom Ansible module built to manage the creation of a user account on Zabbix when
state is defined as present, update of an existing user account information when state is present with
an option of forcing the update to replace the current configuration or keeping it while configuring the
new changes, and manage the removal of a user account when state is defined as absent.

**Requirements**
The below requirements are needed on the host that executes this module:
  * python >=2.6
  * zabbix-api >= 0.5.4
    for installing Zabbix python library: `pip install zabbix-api`
    more information about the library can be found [here](https://pypi.org/project/zabbix-api/).

**Notes:**
* The module is written in python and follows the standard format as explained here.
* The module can be used by ansible-playbook and it has been tested on that. Due to the development of Zabbix API, this module is fully functional with Zabbix server version 4.4 and higher. In case there is a need of updating a media configuration for a user account on Zabbix
server running a version older than 4, it will fail as there will be a need to call a different function, which is user.updateprofile. More information can be found [here](https://www.zabbix.com/documentation/3.0/manual/api/reference/user/update). However, there should be no issue when using it for creating or deleting a user account.
* In case that the word ‘zabbix’ is used as a value of ‘login_password’ parameter, the word will be replaced by ***** in all module output as a result of using ‘no_log’ option while declaring the parameter in Ansible module. More info can be found in [here](https://docs.ansible.com/ansible/latest/network/user_guide/faq.html#why-is-my-output-sometimes-replaced-with).
* **supports_check_mode** is allowed in this module, which will help in reporting whether changes occur or not.

### Changes to Zabbix Accounts

### Add a user to Zabbix

Zabbix users are managed via Ansible. To add a user, clone the GitHub repository `‘ansible-sre’` to your home directory on the machine where you will be running the playbook.
* On a Terminal, navigate to the directory, * ’ansible-sre’ to make some changes to the variables files before running the main playbook for creating users:

* **Zabbix Login Info Variable File:**
  * Add your Zabbix’s username and password as this data will be used for authenticating with Zabbix server in the file: `roles/zabbix/vars/zabbix_login_info.yml`, make the proper change and make sure you save that.
  * As the file contains sensitive data, you will need to encrypt it using ansible-vault: On a Terminal,
    `ansible-vault encrypt ~/ansible-role/roles/zabbix/vars/zabbix_login_info.yml`
  * You will be prompted to enter a new vault password, which you will be asked for when running ansible playbook to decrypt your data.

* **Zabbix User Creation Data Variable File:**

  * Place the CSV file that contains users’ data you want to create in the following path: `~/ansible-sre/roles/zabbix/files/`
  * You will need to convert the data format to yaml. To do so, modify the values of ‘csv_file’ and ‘yaml file’ in CSV_To_YAML_Files.yml.
    Note: Use the same format of the file name: _toolname_user_creation_data.yml_
  * After saving the changes you made on the file, run the playbook: `ansible-playbook playbooks/CSV_To_YAML_Files.yml`

  This will create a variable file and save it at the proper directory for you, which is 
   `~/ansible-sre/roles/zabbix/vars/CSV_To_YAML_Files.yml`

* **Run the Main Playbook for Creating Users:**

  * In case you are creating users without setting up the media:
    ansible-playbook playbooks/zabbix_user_creation_playbook.yml –ask-vault-pass
  * In case you are creating users with setting up the media:
    ansible-playbook playbooks/zabbix_user_creation_media_playbook.yml –ask-vault-pass


### Remove a user from Zabbix

Zabbix users are managed via Ansible. To remove a user, clone the GitHub repository `‘ansible-sre’` to your home directory on the machine where you will be running the playbook.
* On a Terminal, navigate to the directory ,`’ansible-sre’` to make some changes on the variables files before running the main playbook for removing users:

* **Zabbix Login Info Variable File:**
  * Add your Zabbix’s username and password as this data will be used for authenticating with Zabbix server in the file: 
     `roles/zabbix/vars/zabbix_login_info.yml`, make the proper change and make sure you save that.
  * As the file contains sensitive data, you will need to encrypt it using ansible-vault: On a Terminal,
    `ansible-vault encrypt ~/ansible-role/roles/zabbix/vars/zabbix_login_info.yml`
  * You will be prompted to enter a new vault password, which you will be asked for when running ansible playbook to decrypt your data.

* **Add A list of the Usernames You Want to Remove:**
  * Modify the usernames loop list on the playbook:
     `~/ansible-role/roles/zabbix/tasks/zabbix_user_removal.yml`

* **Run the Main Playbook for removing Users:**

   `ansible-playbook playbooks/zabbix_user_removal_playbook.yml –ask-vault-pass`

***

### Automate adding a GitLab user to / removing from a GitLab Group

**Gitlab_group_members:**

This is a custom Ansible module built to manage the addition of a user on GitLab to a group when state is defined as present, and manage the removal of a user from a GitLab group when state is defined as absent.

**Requirements**

The below requirements are needed on the host that executes this module:
* python >=2.6
* ‘python-gitlab’ Python module <=1.15.0
   for installing Zabbix python library: `pip install python-gitlab`
   
   more information about the library can be found [here](https://python-gitlab.readthedocs.io/en/stable/).
* Administrator rights on the GitLab Server.

**Notes:**
* The module is written in python and follows the standard format as explained .
* The module can be used by ansible-playbook and it has been tested on that.
* **supports_check_mode** is allowed in this module, which will help in reporting whether changes occur or not.

### Changes to GitLab Group Memberships

### Add a User to GitLab Group

GitLab group memberships are managed via Ansible. To add a user to a group, clone the GitHub repository `‘ansible-sre’` to your home directory on the machine where you will be running the playbook.
* On a Terminal, navigate to the directory, `’ansible-sre’` to make some changes to the variables files before running the main playbook for adding users:

* **GitLab Login Info Variable File:**

  * Add your GitLab API’s private token as this data will be used for authenticating with GitLab server in the file: 
    `roles/gitlab/vars/gitlab_login_info.yml`, make the proper change and make sure you save that.
  * As the file contains sensitive data, you will need to encrypt it using ansible-vault: On a Terminal,
     `ansible-vault encrypt ~/ansible-role/roles/gitlab/vars/gitlab_login_info.yml`
  * You will be prompted to enter a new vault password, which you will be asked for when running ansible playbook to decrypt your data.

* **Add A list of the Usernames You Want to Add:**
  * Modify the usernames loop list on the playbook: 
    `~/ansible-role/roles/gitlab/tasks/gitlab_group_members_addition.yml`

* **Run the Main Playbook for adding Users:**
  
  `ansible-playbook playbooks/gitlab_user_addition_playbook.yml –ask-vault-pass`

**Note**: As this playbook is written with the default GitLab group a new SRE will be added to and given the appropriate
access level, you wouldn’t need to use a variable file unless you are working to add users in different groups with different
access levels. _In that case_, you can follow the instructions provided in other processes to create an acceptable variable file.
Make sure you run the playbook, `gitlab_user_addition_general_playbook.yml`.


### Remove a User from GitLab Group

GitLab group memberships are managed via Ansible. To remove a user from a group, clone the GitHub repository ‘ansible-sre’ to your home directory on the machine where you will be running the playbook.
* On a Terminal, navigate to the directory, ’ansible-sre’ to make some changes to the variables files before running the main playbook for removing users:

* **GitLab Login Info Variable File:**
  * Add your GitLab API’s private token as this data will be used for authenticating with GitLab server in the file: 
     `roles/gitlab/vars/gitlab_login_info.yml`, make the proper change and make sure you save that.
  * As the file contains sensitive data, you will need to encrypt it using ansible-vault: On a Terminal,
    `ansible-vault encrypt ~/ansible-role/roles/gitlab/vars/gitlab_login_info.yml`
  * You will be prompted to enter a new vault password, which you will be asked for when running ansible playbook to decrypt your data.
 
* **Add A list of the Usernames You Want to Remove:**
  * Modify the usernames loop list on the playbook:
    `~/ansible-role/roles/gitlab/tasks/gitlab_group_members_removal.yml`

* **Run the Main Playbook for removing Users:**

  `ansible-playbook playbooks/gitlab_group_members_removal_playbook.yml –ask-vault-pass`


***


### Automate adding and removing a PagerDuty user
**pagerduty_user:**
This is a custom Ansible module built to manage the creation of a user on PagerDuty when state is defined as present, and manage the removal of a user from PagerDuty when state is defined as absent.

**Requirements:**

The below requirements are needed on the host that executes this module:
* python >=2.6
* ‘pdpyras’ Python module = 4.1.1
  * for installing PagerDuty python library: `pip install pdpyras`
  * more information about the library can be found [here](https://pagerduty.github.io/pdpyras/).
* PagerDuty API Access.

**Notes:**
* The module is written in python and follows the standard format as explained here.
* The module can be used by ansible-playbook and it has been tested on that.
* supports_check_mode is allowed in this module, which will help in reporting whether changes occur or not.

### Changes to PagerDuty Accounts

### **Add a User to PagerDuty**
* PagerDuty users are managed via Ansible. To create a user account, clone the GitHub repository ‘ansible-sre’ to your home directory on the machine where you will be running the playbook.
* On a Terminal, navigate to the directory, ’ansible-sre’ to make some changes to the variables files before running the main playbook for adding users:
* **PagerDuty Login Info Variable File**:
  *  Add your PagerDuty API’s token as this data will be used for authenticating with PagerDuty in the file: `roles/pagerduty/vars/pagerduty_login_info.yml`, make the proper change and make sure you save that.
  * As the file contains sensitive data, you will need to encrypt it using ansible-vault: On a Terminal,
 `ansible-vault encrypt ~/ansible-role/roles/pagerduty/vars/pagerduty_login_info.yml`
  * You will be prompted to enter a new vault password, which you will be asked for when running ansible playbook to decrypt your data.

* **PagerDuty User Creation Data Variable File**:
  * Place the CSV file that contains users’ data you want to create in the following path: `~/ansible-role/roles/pagerduty/files/`
  * You will need to convert the data format to yaml. To do so, modify the values of ‘csv_file’ and ‘yaml file’ in `CSV_To_YAML_Files.yml`.
  * Note: Use the same format of the file name: _toolname_user_creation_data.yml_
  * After saving the changes you made on the file, run the playbook:` ansible-playbook playbooks/CSV_To_YAML_Files.yml`
  * This will create a variable file and save it in the proper directory for you, which is 
`~/ansible-sre/roles/pagerduty/vars/pagerduty_user_creation_data.yml`

* **Run the Main Playbook for adding Users**:

`ansible-playbook playbooks/pagerduty_user_creation_playbook.yml –ask-vault-pass`

**Note:** As this playbook is written with the default PD role a new SRE will be added to, you wouldn’t need to specify that in the variable file unless you are working to add users with different roles. In that case, you can add that value in the CSV file and it will be included in the variable yml. You will also need to modify the ~/ansible-sre/roles/pagerduty/tasks/pagerduty_user_creation.yml to point to the variable name in the yml file.


### **Remove a User from PagerDuty**
PagerDuty users are managed via Ansible. To remove a user from PD, clone the GitHub repository ‘ansible-sre’ to your home directory on the machine where you will be running the playbook.
* On a Terminal, navigate to the directory, ’ansible-sre’ to make some changes to the variables files before running the main playbook for removing users:
* **PagerDuty Login Info Variable File:**
  * Add your PagerDuty API’s access token as this data will be used for authenticating with PagerDuty API in the file: `roles/pagerduty/vars/pagerduty_login_info.yml`, make the proper change and make sure you save that.
  * As the file contains sensitive data, you will need to encrypt it using ansible-vault: On a Terminal, 
     `ansible-vault encrypt ~/ansible-role/roles/pagerduty/vars/pagerduty_login_info.yml`
  * You will be prompted to enter a new vault password, which you will be asked for when running ansible playbook to decrypt your data.

* **Add A list of the Usernames You Want to Remove:**
  * Modify the usernames loop list on the playbook:
 `~/ansible-role/roles/pagerduty/tasks/pagerduty_user_removal.yml`
 
* **Run the Main Playbook for removing Users:**
  `ansible-playbook playbooks/pagerduty_user_removal_playbook.yml –ask-vault-pass`


***


### Automate adding and removing a Jenkins user

### Changes to Jenkins Accounts

**Prerequisites:**
  * Python >= 2.6
  * Jenkins API Access.

### **Add a User to Jenkins**

Jenkins users are managed via Ansible. To create a user account, clone the GitHub repository `‘ansible-sre’` to your home directory on the machine where you will be running the playbook.
On a Terminal, navigate to the directory, `’ansible-sre’` to make some changes to the variables files before running the main playbook for adding users:

* **Jenkins Login Info Variable File:**
  * Add your Jenkins API’s token as this data will be used for authenticating with Jenkins Server in the file: `roles/jenkins/vars/jenkins_login_info.yml`, make the proper change and make sure you save that.
  * As the file contains sensitive data, you will need to encrypt it using ansible-vault:
 On a Terminal, `ansible-vault encrypt ~/ansible-role/roles/jenkins/vars/jenkins_login_info.yml`
  * You will be prompted to enter a new vault password, which you will be asked for when running ansible playbook to decrypt your data.

* **Jenkins User Creation Data Variable File:**
  * Place the CSV file that contains users’ data you want to create in the following path: `~/ansible-role/roles/jenkins/files/`
  * You will need to convert the data format to yaml. To do so, modify the values of ‘csv_file’ and ‘yaml file’ in CSV_To_YAML_Files.yml
   Note: Use the same format of the file name: _toolname_user_creation_data.yml_
  * After saving the changes you made on the file, run the playbook: 
     `ansible-playbook playbooks/jenkins_user_creation_data.yml`
   This will create a variable file and save it in the proper directory for you, which is
 `~/ansible-sre/roles/jenkins/vars/jenkins_user_creation_data.yml`

* **Run the Main Playbook for adding Users:**

`ansible-playbook playbooks/jenkins_user_creation_playbook.yml –ask-vault-pass`
 

### Remove a User from Jenkins
Jenkins users are managed via Ansible. To remove a user from PD, clone the GitHub repository `‘ansible-sre’` to your home directory on the machine where you will be running the playbook.
* On a Terminal, navigate to the directory, `’ansible-sre’` to make some changes to the variables files before running the main playbook for removing users:

* **Jenkins Login Info Variable File:**
  * Add your Jenkins API’s access token as this data will be used for authenticating with Jenkins API in the file: 
    `roles/jenkins/vars/jenkins_login_info.yml`, make the proper change and make sure you save that.
   * As the file contains sensitive data, you will need to encrypt it using ansible-vault: On a Terminal,
     `ansible-vault encrypt ~/ansible-role/roles/jenkins/vars/jenkins_login_info.yml`
   * You will be prompted to enter a new vault password, which you will be asked for when running ansible playbook to decrypt your data.

* **Add A list of the Usernames You Want to Remove:**
* Modify the usernames loop list on the playbook:
 `~/ansible-role/roles/jenkins/tasks/jenkins_user_removal.yml`

* Run the Main Playbook for removing Users:
`ansible-playbook playbooks/jenkins_user_removal_playbook.yml –ask-vault-pass`




***


### Automate assign/unassign permissions to Jenkins user

**jenkins_user_role:**

This is a custom Ansible module built to manage the assignment of a role to a user on Jenkins when state is defined as present, and manage the removal of a role assignment from a user when state is defined as absent.

**Requirements**

The below requirements are needed on the host that executes this module:
   * python >=2.6
   * Jenkins API Access.
   * Administrative rights to manage Role-based Authorization Strategy Plugin on Jenkins Server.


**Parameters**

| Parameters   | Choices/Default | Comments      |
|    :---:     |     :---:       |      :---      |
| jenkins_user (string / required) |      | Name of the user in Jenkins Server  |
| server_url (string / required)   |      | URL of a Jenkins server |
| login_user (string / required)   |      | A user account with admin privileges to authenticate with Jenkins server |
| access_token (string / required) |      | An API access token to authenticate with Jenkins REST API |
| role_type (string / required)    | Choices: **global role**, item role | The type of the role on Jenkins server |
| role_name (string / required)    |      | Name of the role on Jenkins server |
| State | Choices: present, absent | State of the user. On **present**, it will assign a role to a user if the assignment doesn’t exist. On **absent**, will remove the assignment of a role from a user if it exists |

**Notes:**
* The module is written in python and follows the standard format as explained [here](https://docs.ansible.com/ansible/latest/dev_guide/developing_modules_documenting.html).
* The module can be used by ansible-playbook and it has been tested on that.
* supports_check_mode is allowed in this module, which will help in reporting whether changes occur or not.


### Changes to Jenkins Permission Assignments

**Description:**
This document describes how to manage a user role on Jenkins.

**Prerequisites:**
  * Python >= 2.6
  * Jenkins API Access.
  * Administrative rights to manage Role-based Authorization Strategy Plugin on Jenkins Server.

### Add a Role to Jenkins User

Jenkins user roles are managed via Ansible. To assign a role, clone the GitHub repository ‘`ansible-sre`’ to your home directory on the machine where you will be running the playbook.

On a Terminal, navigate to the directory, `’ansible-sre`’ to make some changes to the variables files before running the main playbook:

* **Jenkins Login Info Variable File:**

   * Add your Jenkins API’s token as this data will be used for authenticating with Jenkins Server in the file: 
    `roles/jenkins/vars/jenkins_login_info.yml`, make the proper change and make sure you save that.

   * As the file contains sensitive data, you will need to encrypt it using ansible-vault: On a Terminal, 
    `ansible-vault encrypt ~/ansible-role/roles/jenkins/vars/jenkins_login_info.yml`

  * You will be prompted to enter a new vault password, which you will be asked for when running ansible playbook to decrypt your data.

* **Jenkins User Role Assignment Data Variable File:**
  * Place the CSV file that contains users’ data you want to create in the following path: `~/ansible-role/roles/jenkins/files/`
  * You will need to convert the data format to yaml. To do so, modify the values of `‘csv_file’` and `‘yaml file’` in `CSV_To_YAML_Files.yml`
    Note: Use the same format of the file name: jenkins_user_role_assignment_data.yml
  * After saving the changes you made on the file, run the playbook: `ansible-playbook playbooks/ CSV_To_YAML_Files.yml`
    This will create a variable file and save it in the proper directory for you, which is 
     `~/ansible-sre/roles/jenkins/vars/jenkins_user_role_assignemnt_data.yml`

* **Run the Main Playbook for adding a User Role:**

`ansible-playbook playbooks/jenkins/Jenkins_assign_user_role _playbook.yml –ask-vault-pass`




### Remove a User Role from a Jenkins User
	
Jenkins user roles are managed via Ansible. To unassign a role, clone the GitHub repository `‘ansible-sre’` to your home directory on the machine where you will be running the playbook.

On a Terminal, navigate to the directory, `’ansible-sre’` to make some changes to the variables files before running the main playbook:

* **Jenkins Login Info Variable File:**
   * Add your Jenkins API’s token as this data will be used for authenticating with Jenkins Server in the file: 
     `roles/jenkins/vars/jenkins_login_info.yml`, make the proper change and make sure you save that.
   * As the file contains sensitive data, you will need to encrypt it using ansible-vault: On a Terminal,
      `ansible-vault encrypt ~/ansible-sre/roles/jenkins/vars/jenkins_login_info.yml`
   * You will be prompted to enter a new vault password, which you will be asked for when running ansible playbook to decrypt your data.


* **Jenkins User Role Removal Data Variable File:**
   * Place the CSV file that contains users’ data you want to create in the following path: `~/ansible-role/roles/jenkins/files/`
   * You will need to convert the data format to yaml. To do so, modify the values of ‘csv_file’ and ‘yaml file’ in `CSV_To_YAML_Files.yml`
     Note: Use the same format of the file name: `jenkins_user_role_removal_data.yml`
   * After saving the changes you made on the file, run the playbook: `ansible-playbook playbooks/ CSV_To_YAML_Files.yml`
     This will create a variable file and save it in the proper directory for you, which is 
     `~/ansiblesre/roles/jenkins/vars/jenkins_user_role_removal_data.yml`

* **Run the Main Playbook for removing a User Role:**
   
  `ansible-playbook playbooks/jenkins/Jenkins_remove_user_role _playbook.yml –ask-vault-pass`

