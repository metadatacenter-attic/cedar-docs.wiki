
First create an account on CEDAR at `cedar.metadatacenter.net`. Each registered user will be assigned an API key. For a research group it may make sense to create a central project user and its API key for all CEDAR access.

To find this API key, log in to CEDAR at `cedar.metadatacenter.net` and click on the person icon on the top right of the desktop and select the 'Profile' option.

Note this API key. This key is needed for all CEDAR REST calls.

Initial documentation of our REST APIs can be found in [1]. This documentation is fragmentary at the moment but should be complete in a week or two. 

Here are come example `curl` commands you can try to retrieve templates and instances:

    curl -H "Content-Type: application/json" -H "Authorization: apiKey XXX" 
         -X GET "https://resource.metadatacenter.net/search?q=*&resource_types=template

    curl -H "Content-Type: application/json" -H "Authorization: apiKey XXX" 
         -X GET "https://resource.metadatacenter.net/search?q=*&resource_types=element

    curl -H "Content-Type: application/json" -H "Authorization: apiKey XXX" 
         -X GET "https://resource.metadatacenter.net/search?q=*&resource_types=instance

You may want to experiment with a simple client application that talks with CEDAR’s REST calls.

(7) You can look at [2] for documentation on the JSON Schema model that describes the structure of CEDAR templates. However, you should not need to understand that model to work with CEDAR. The metadata instances returned by CEDAR are much simpler in structure. You should examine instances that you create of your LINCS templates to get a sense of their content. 

(8) Note that you can also look at the JSON representing CEDAR instances by opening an instance in CEDAR and clicking on the circle icon on the top right of the screen. This will allow you to eyeball the representation of instances without going through the REST APIs.

(9) We do not yet have a REST call to return all instances of a particular template but plan to have this call in the next week. You will be able to use this call to get all instances of your LINCS templates from CEDAR. We will send up an update when this call is ready.

[1] https://resource.metadatacenter.net/
[2] https://docs.google.com/document/d/1RBKJelye1-uaXCLgWlI1NFs3Ga8igUVzOeTNqDuTPNE/edit
