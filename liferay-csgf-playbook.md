# Deploying a Science Gateway 

There is a role to deploy a [Catania Science Gateway](http://sourceforge.net/projects/ctsciencegtwys/) based on [Liferay](http://www.liferay.com). The default scenario foresees that authentication to the gateway will be done with Shibboleth tokens from an identity provider registered in a federation - this means that such an IDP should be already configured and we provide a [playbook](wiki/idp-ldap-playbook) for that too.

While most of the configuration of the liferay application and glassfish server which it runs in is done via templates of XML files, there are some manual steps involved for now, in configuring the Liferay authentication.

# Step-by-step manual configuration of Liferay

Once you have run the `liferay-csgf.yml` playbook, you need to perform an initial login to the Liferay application running at `http://<science-gatway-host>`. Then, follow these steps

  1. Create the first test user
  1. Log in the first time with this user, and accept the EULA
  1. Restart the Liferay domain
  1. Go to Liferay control panel, the "portal settings area"
  1. Configure LDAP authentication: 
    1. Add ldap server
    1. Add principle cn
    1. Configure user search path and attributes
    1. Check authentication

We now provide more detail on each step

## Create first test user.

When the playbook finishes, you are presented with this message : 
```
TASK: [Inform the user to complete liferay setup] ***************************** 
ok: [sgw.ternet.or.tz] => {
    "msg": "after the playbook completes, you have to access the liferay web page and confirm the configuration. Then you have to manually restart the liferay domain in order to complete the installation"
}
```
At this point, you can go to the liferay instance - `https://your.sgw.host.name` - where you are presented with something like this : 
![](images/Screenshot from 2015-01-20 12:20:19.png)

By clicking on the "Finish Configuration" button, you customise the Liferay application for first use, and are presented with
![](images/LiferayAfterFirstConfig.png)
Click on "Go to portal", and you will be taken to a screen where you can change the default password of the first test user : 
![](images/ChangeTestPassword.png)
As you can see by the context panel above, the user is authenticated. Once you change the password, you are presented with the (empty) home screen:
![](images/FirstLogin.png)