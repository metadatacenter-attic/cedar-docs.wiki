This page describes the structure of the JSON-based metadata instances returned by CEDAR's REST APIs.

The [CEDAR Model](https://docs.google.com/document/d/1RBKJelye1-uaXCLgWlI1NFs3Ga8igUVzOeTNqDuTPNE) used JSON Schema describes the structure of templates, elements, and fields. In turn, the JSON Schema specification of templates, elements, and fields describes the structure of instances of these three resource types. 

While the JSON Schema specification of these resources is relatively complex, the instances are designed to be as simple as possible to enable easy third party processing. 

At the highest level, template instances, element instances, and field instances are represented as basic JSON objects. Nesting is handles using standard JSON fields. If a nested element or field instance is designed to hold multiple values then a standard JSON array is used.

For example, if we had a template representing a study containing a template field with a study title and a nested template element describing a principal investigator a conforming instance could look as follows:

    {
      "studyTitle": { "@value": "Immune Biomarkers"  },
      "pi": { "fullName": { "@value": "Dr. P.I." } }
    }

As described in the model document, field values are represented as objects and use the JSON-LD `@value` field to store values. JSON-LD is also used to add significant semantic content to instances. For example, if we added semantic content to instances to add type information to the study template instance, the principal investigator element instances, and the study title and principal investigator fields the final instance could look as follows: 

    {
      "@type": "http://semantic-dicom.org/dcm#Study",
      "@id": "https://repo.metadatacenter.org/template_instances/55417",
       "@context": {
         "studyTitle": "https://schema.org/title",
         "pi": "https://mschema.org/property/hasPI"
      },
      "studyTitle": { "@value": "Immune biomarkers study" },
      "pi": {
         "@type": "https://schema.org/Person",
         "@context": {"fullName": "https://schema.org/name" },
         "fullName": { "@value": "Dr. P.I" }
      }
    }

Note that we have added JSON-LD `@context`, `@type`, `@id`, and `@value` fields to provide semantic markup. The `@context` field maps JSON properties to properties in controlled vocabularies; the `@type` field indicates the semantic type of the instance, which in the case above is the Study class in the Radiation Oncology Ontology; the `@id` field gives a unique identifier to the template instance; finally, as mentioned above, the `@value` field is used to store literal values.  
