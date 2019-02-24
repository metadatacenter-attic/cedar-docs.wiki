## Introduction
CEDAR's Value Recommender is a metadata recommendation system that **helps users to fill out metadata templates with the most appropriate values**. The system finds and applies patterns in the previously entered values to generate recommendations for all the recommendation-enabled fields. CEDAR's Value Recommender is integrated in the [CEDAR Workbench](https://cedar.metadatacenter.org) and it can also be invoked programmatically through  [its API](https://valuerecommender.metadatacenter.org/api).

This document describes the steps to enable recommendations for templates and use them to quickly and accurately create new metadata.

## Getting started
Metadata suggestions are disabled by default. When creating your template, you can enable suggestions by following these steps:
1. Log in to the [CEDAR Workbench](https://cedar.metadatacenter.org), navigate to the folder where you want to create your new template, click on the _New+_ button, located on the top left corner of the screen, and select _Template_ to start creating your template.
2. Add a new field to the template and use the _Suggestions_ setting to enable recommendations for it. Note that:
   - The _Suggestions_ tab is only available for fields of type _text_.
   - You must enable suggestions for a minimum of two fields in the template.
   - The Value Recommender will make recommendations only when it can see a pattern worth recommending, which means there must be many repeated values in a field. Thus, fields with controlled vocabularies, or with relatively few likely choices, are the best candidates for recommendations.
3. Save the template and click on the arrow located on the top left corner of the screen to exit the Template Designer.

Once the template has been saved, users can start entering metadata and getting recommendations. At least one saved metadata instance must exist for a template before recommendations are generated. To fill out the metadata for a template with recommendations the user proceeds as for any other template:

4. In the line listing the template, click on the metadata tag (<img src="https://github.com/metadatacenter/cedar-docs/blob/master/figures/value-recommender-guide/metadata.png" alt="Metadata Tag" align="top">). This will generate a form to fill out the metadata. Alternatively, you can select your template and click on the template options menu (displayed as three vertical dots), choosing _Populate_ to start entering metadata for the template.
5. Click on any field that is configured to support recommendations. You will receive a list of value recommendations presented as a drop-down. 
## Example 
Suppose we have an _Experiment_ template with three fields:

- An _experiment_ ID field that stores the identifier of the experiment.
- A _tissue_ field that captures the type of tissue tested in the experiment. 
- A _disease_ field to enter the disease of interest. 

Fig. 1 shows the template in the Template Designer and the _Suggestions_ setting for the field _tissue_. Suppose that the user enabled suggestions for the fields _tissue_ and _disease_.

![Screenshot of CEDAR’s Template Designer that shows an Experiment template with three fields](https://github.com/metadatacenter/cedar-docs/blob/master/figures/value-recommender-guide/fig1.png)
_Fig. 1. Screenshot of CEDAR’s Template Designer that shows an Experiment template with three fields: experiment ID, tissue, and disease. The user has clicked on the _tissue_ field and enabled metadata recommendations for the field using the _Suggestions_ tab._

Fig. 2 shows a screenshot of the Metadata Editor for a template generated from the _Experiment_ template. The user entered the value _skin_ for the field _tissue_ and is about to enter a value for the field _disease_. In this case, the editor shows four suggested values: _skin ulcer_, _atopic dermatitis_, _melanoma_, _psoriasis_. The percentage shown between brackets next to each suggestion represents the strength of the recommendation. The recommendations provided by the system are context-sensitive, meaning that the values predicted for the _disease_ field are generated and ranked based on the value entered for the _tissue_ field. In this case, the four values suggested by the system are useful, since all of them are diseases that affect the skin.

![Screenshot of the Metadata Editor for a template generated from the Experiment template](https://github.com/metadatacenter/cedar-docs/blob/master/figures/value-recommender-guide/fig2.png)
_Fig. 2. Screenshot of the Metadata Editor for the Experiment template. The user entered the value _skin_ for the field _tissue_ and is about to enter a value for the _disease_ field. The recommendations system analyzes the CEDAR metadata repository on real time and suggests four diseases that affect the skin._

CEDAR's Value Recommender can be also invoked via its API. Here is an example of `curl` command to generate the previous suggestions via the API:
```
curl --request POST \
  --url https://valuerecommender.metadatacenter.org/command/recommend \
  --header 'authorization: apiKey <YOUR_CEDAR_API_KEY>' \
  --header 'content-type: application/json' \
  --data '{
  "populatedFields": [
    {
      "fieldPath": "tissue",
      "fieldValueLabel": "skin"
    }
  ],
  "templateId": <TEMPLATE_ID>,
  "targetField": {
    "fieldPath": "disease"
  }
}'
```

## Frequently Asked Questions
### Can I enable suggestions for text fields whose values have been restricted to terms from ontologies?
Yes. CEDAR’s Value Recommender works both for plain text values and ontology terms.
### Can I access the source code?
Yes. The source code of CEDAR’s Value Recommender is open source and [available on GitHub](https://github.com/metadatacenter/cedar-valuerecommender-server).
### How does CEDAR’s Value Recommender work?
The system is based on a well-established data mining method known as association rule mining to generate real-time suggestions based on analyses of previously entered metadata. A paper describing this method in detail will be available soon.
### Will recommendations still work if I modify the template after metadata is collected?
No, they will not. To modify a template with existing metadata, you must create a new template version. The recommendations for the previous template version will be applied to any metadata created from that previous template, and metadata for the new template version will be based on metadata created for that version.
### What are the technologies behind CEDAR’s Value Recommender?
CEDAR's Value Recommender has been implemented in Java. The system uses the [Dropwizard framework](https://www.dropwizard.io) to provide a REST-based API that is used by the Metadata Editor and can also be used directly by third-party applications. The rule extraction process is performed using the Java API of [WEKA data mining software](https://www.cs.waikato.ac.nz/ml/weka). All metadata for a particular template are transformed to WEKA's ARFF (Attribute-Relation File Format). The association rules are extracted using the Apriori algorithm, which is commonly used in association rule mining.
### How should I cite this work?
A paper describing CEDAR’s Value Recommender will be available soon. In the meantime, you can cite our initial version of our recommendation method as follows:

_﻿Martínez-Romero, M., O’Connor, M. J., Shankar, R., Panahiazar, M., Willrett, D., Egyedi, A. L., Gevaert, O., Graybeal, J., Musen, M. A. Fast and accurate metadata authoring using ontology-based recommendations. Proceedings of AMIA 2017 Annual Symposium. 2017. p. 1265–74._