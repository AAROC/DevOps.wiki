# Notes on various playbooks.

We have prepared several roles for Ansible playbooks to configure various services. Most of the playbooks are for grid services at a site (which is how we got into this game), however some are totally separate from grid or cloud services and are more generic services such as websites, ldap servers, CA servers, etc.

Each role should be self-documenting in the "meta" section, however most also have some context which is not explicitly written. Various notes and assumptions will be included therefore in this wiki.

  * [IdP-LDAP playbook](idp-ldap-playbook)
  * [Science Gateway Deployment](liferay-csgf-playbook)
  * [User Interface](ui-playbook)
