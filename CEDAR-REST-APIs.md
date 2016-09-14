
This page provides an informal guide to help you quickly get working with CEDAR REST APIs.

First create an account on CEDAR at `cedar.metadatacenter.net`. Each registered user will be assigned an API key. For a research group it may make sense to create a central project user and use the user's API key for all CEDAR access.

To find this API key, log in to CEDAR at `cedar.metadatacenter.net` and click on the person icon on the top right of the desktop and select the 'Profile' option.

Note this API key. This key is needed for all CEDAR REST calls.

Initial documentation of our REST APIs can be found [here](https://resource.metadatacenter.net/
). The overall documentation is fragmentary at the moment but should be complete shortly. However, the core REST search endpoint is fully documented [here](https://resource.metadatacenter.net/#!/search/GET_controllers_SearchController_search).

You can try these endpoints interactively via the Swagger-generated pages, or you can use `curl`.

Here are some example `curl` commands you can try to retrieve templates and instances:

    curl -H "Content-Type: application/json" -H "Authorization: apiKey XXX" 
         -X GET "https://resource.metadatacenter.net/search?q=*&resource_types=template

    curl -H "Content-Type: application/json" -H "Authorization: apiKey XXX" 
         -X GET "https://resource.metadatacenter.net/search?q=*&resource_types=element

    curl -H "Content-Type: application/json" -H "Authorization: apiKey XXX" 
         -X GET "https://resource.metadatacenter.net/search?q=*&resource_types=instance

You can look [here](https://docs.google.com/document/d/1RBKJelye1-uaXCLgWlI1NFs3Ga8igUVzOeTNqDuTPNE) for documentation on the JSON Schema model that describes the structure of CEDAR templates. 

However, you should not need to understand that model to work with CEDAR. The metadata instances returned by CEDAR are much simpler in structure. You can find a description of these instances [here](https://github.com/metadatacenter/cedar-docs/wiki/CEDAR-Template-Instances).

You can examine instances that you create of a test templates to get a sense of their content. 

Note that you can also look at the JSON representing CEDAR instances by opening an instance in the CEDAR tool and clicking on the circle icon on the top right of the screen. This will allow you to eyeball the representation of instances without going through the REST APIs.

If you have questions about these APIs, please subscribe to the [CEDAR Developer Support
mailing list](https://mailman.stanford.edu/mailman/listinfo/cedar-developers).
After subscribing, send messages to `cedar-developers` at `lists.stanford.edu`.