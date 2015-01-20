# Deploying a Science Gateway 

There is a role to deploy a [Catania Science Gateway](http://sourceforge.net/projects/ctsciencegtwys/) based on [Liferay](http://www.liferay.com). The default scenario foresees that authentication to the gateway will be done with Shibboleth tokens from an identity provider registered in a federation - this means that such an IDP should be already configured and we provide a [playbook](wiki/idp-ldap-playbook) for that too.

While most of the configuration of the liferay application and glassfish server which it runs in is done via templates of XML files, there are some manual steps involved for now, in configuring the Liferay authentication.

# Step-by-step manual configuration of Liferay

Once you have run the `liferay-csgf.yml` playbook, you need to perform an initial login to the Liferay application running at `http://<science-gatway-host>`. Then, follow these steps

  1. Create the first test user : 
