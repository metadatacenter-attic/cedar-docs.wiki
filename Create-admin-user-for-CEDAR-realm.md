###Introduction###

CEDAR stores provenance information for all resources that it manages. There are some resources, that should be already present in an "empty" system. These include:

* The ```/``` (root) folder of the system
* The ```/Users``` folder of the system

We want theses resources to have provenance information, but we don't want to tie them to real users, so this is why we need a realm-level admin user. This user will own the "bootstrap" resources.

###Create admin user for CEDAR realm###
We created a global Keycloak admin user at one of the previous steps.

We will need a CEDAR realm admin user for administrative purposes. In order to create this, follow the below steps:

Start Keycloak if it is now running:
    
    startkk

* Access it through your browser: http://auth.metadatacenter.orgx or http://auth.metadatacenter.net
* Log in to the Administration Console with the Admin user
* Select CEDAR realm from the left menu
* Click on "Users" in the left menu
* Click "View all users"
* Click "Add user"
* Create a user with the ```cedar-admin``` as username. Fill out the other fields.
* Save the user

Take the value of ```ID``` field. That will be the "Keycloak Cedar realm admin user internal ID" that you will need to put into your ```.bash_profile``` file:

    vi ~/.bash_profile

Replace the value between the quotes on this line

   export CEDAR_ADMIN_USER_UUID="<CEDAR_ADMIN_USER_UUID>"

with the ID of the admin user