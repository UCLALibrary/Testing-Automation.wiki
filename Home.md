Welcome to the Testing-Automation wiki!

Kindly look to the box on the right for feature documentation.

# Learning how to use Behat-GUI?
- [Starting](https://github.com/UCLALibrary/Testing-Automation/wiki/Starting)

## Feature Documentation
- [Tests](https://github.com/UCLALibrary/Testing-Automation/wiki/Tests)
- [Reports](https://github.com/UCLALibrary/Testing-Automation/wiki/Reports)


# Python Scripts
- [FriendlyMessages](https://github.com/UCLALibrary/Testing-Automation/wiki/How-to-update-friendly-messages-for-new-errors)
- [Template](https://github.com/UCLALibrary/Testing-Automation/wiki/How-to-create-new-templates-from-feature-files)

# GUI
- Commands
  - [behat:compile](https://github.com/UCLALibrary/Testing-Automation/wiki/behat:compile)
  - [behat:execute](https://github.com/UCLALibrary/Testing-Automation/wiki/behat:execute)
  - [behat:analyze](https://github.com/UCLALibrary/Testing-Automation/wiki/behat:analyze)

# Ansible
- Roles
  - [ansible_uclalib_role_apache](https://github.com/UCLALibrary/ansible_uclalib_role_apache)
  - [bennojoy.mysql](https://github.com/bennojoy/mysql)
  - [ansible_uclalib_role_php](https://github.com/dynamicsystems/ansible_roles/tree/master/ansible_uclalib_role_php)
  - [ansible_uclalib_role_chrome](https://github.com/dynamicsystems/ansible_roles/tree/master/ansible_uclalib_role_chrome)
  - [geerlingguy.java](https://github.com/geerlingguy/ansible-role-java)
  - [ansible_uclalib_role_headless_selenium](https://github.com/dynamicsystems/ansible_roles/tree/master/ansible_uclalib_role_headless_selenium)
  - [arknoll.selenium](https://github.com/arknoll/ansible-role-selenium)
  - [tersmitten.composer](https://github.com/Oefenweb/ansible-composer)
  - [davidkarban.git](https://github.com/davidkarban/ansible-git)
  - [geerlingguy.firewall](https://github.com/geerlingguy/ansible-role-firewall)
  - [ansible_uclalib_role_behat](https://github.com/dynamicsystems/ansible_roles/tree/master/ansible_uclalib_role_behat)

## Installation 
- Get all of the roles linked above
- Setup the hosts for ansible
- Make the `main.yml`
``` ---
- name: setup behat-env
  sudo: true
  hosts: webservers

  vars:
    mysql_port: 3306                 # The port for mysql server to listen
    mysql_bind_address: "0.0.0.0"    # The bind address for mysql server
    mysql_root_db_pass: 123       # The root DB password

    # A list that has all the databases to be
    # created and their replication status:
    mysql_db:
    - name: behat
      replicate: yes

    # A list of the mysql users to be created
    # and their password and privileges:
    mysql_users:
    - name: benz
      pass: foobar
      priv: "*.*:ALL"

    # If the database is replicated the users
    # to be used for replication:
    mysql_repl_user:
    - name: behat
      pass: 123

    # The role of this server in replication:
    mysql_repl_role: master

    # A unique id for the mysql server (used in replication):
    mysql_db_id: 7

    firewall_allowed_tcp_ports:
    - "22"
    - "80"

  roles:
     - { role: ansible_uclalib_role_apache }
     - { role: bennojoy.mysql }
     - { role: ansible_uclalib_role_php }
     - { role: ansible_uclalib_role_chrome }
     - { role: geerlingguy.java}
     - { role: ansible_uclalib_role_headless_selenium }
     - { role: arknoll.selenium }
     - { role: tersmitten.composer }
     - { role: davidkarban.git }
     - { role: geerlingguy.firewall }
     - { role: ansible_uclalib_role_behat }
```
- Run the ansible file against your server
  - `ansible-playbook -i hosts main.yml -u ryan -k -K`
- After ansible is done restart the machine using 
  - `shutdown -r now`
- Go to the domain or ip in the browser, you will see the tests page
- Installation complete.

## Todos
(Jira tickets for these todos are here:  
-  [Test / Tune installation and updating of the Testing Framework](https://jira.library.ucla.edu/browse/WS-813)  
-  [Add features to the Testing Framework GUI](https://jira.library.ucla.edu/browse/WS-815)  
-  [Automatically insert test results into Confluence and/or Jira](https://jira.library.ucla.edu/browse/WS-816)  
  
- Commands
  - behat:analyze
    - [ ] Get all of the plain text and regex to a database.
  - behat:pull
    - [ ] Get a folder of feature files from a github repo and process them into the system
- Web
  - [x] Add a search box to search by name for the tests (`/`) page.
  - [x] Setup jGrowl to use ajax notifications for when the test is finished.
  - [x] Add create categories to the system.
  - [x] In the navbar group the variable and sets into `Templating`
  - [x] Move the `Run by Category` to be connected to `+ Create`
  - [x] Change the color of the `Execute` button for run by category
  - [x] Fix the look of the search bar on the `/tests` page.
  - [x] Fix the scheduler page so that it is easier to use.
  - [x] Add table-bordered to Tests table.
  - [x] Add glyphicon-tasks to run by category
  - [x] Change `execute` to `run test`
  - [x] Change `+ Create` on tests page to `+ Create Test`
  - [x] On Reports/Analysis of Message, put in color code key on right-hand side (red, green, yellow, blue)
  - [x] Clicking the `Behat` button should take us to the `Home` page
- Notifications
  - [ ] Send Emails, Texts
  - [ ] A meeting is needed to iron out which customers want what detail/format, see the [Jira Ticket]
(https://jira.library.ucla.edu/browse/WS-816)
    - [ ] [Confluence](https://docs.atlassian.com/atlassian-confluence/REST/latest-server/)
    - [x] [Jira](https://docs.atlassian.com/jira/REST/6.4.9/)
- Bugs
  - [x] Make it so you cannot assign the same category to the same test multiple time.
  - [x] Fix category delete for tests.
- Github
  - [ ] Add GUI for github.
    - (the source url at github needs to be configurable somehow, ie a config file, documented sql command or gui) (@darrowco... can you explain please.)