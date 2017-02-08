# 2017-02-08: hotfix 1.0.5a. It was impossible to delete a container, due to a sql error.
Files changed: modules/classes/storage.class.php and modules/gestion/container.php

# 2017-01-26: rights management for projects
In some cases, users don't have the rights to manage samples rattached to a project: ldap groups or inherited groups were bad recognized

Release 1.0.5 will correct this issue. If you want to apply it today, replace this files from branch hotfix-1.0.5:
* framework/droits/droits.class.php
* modules/classes/project.class.php
