Install the Elasticsearch search server, preferably using Homebrew:

    brew install elasticsearch21

Start Elasticsearch on the 'elasticsearch_cedar' cluster:
     
* Option 1 (recommended): Update the elasticsearch.yml file (in '/usr/local/etc/elasticsearch')
    
        cluster.name: elasticsearch_cedar
    
* Option 2:
        
        $ elasticsearch --cluster.name elasticsearch_cedar
    
Install Kibana and Sense and run Kibana:
    
    $ brew install kibana
    $ kibana plugin --install elastic/sense
    $ kibana

Access to Sense using the browser: http://localhost:5601/app/sense.

Use Sense to define a custom analyzer and apply it using a dynamic template. The default tokenizer used by Elasticsearch splits each string into individual words, but that default behavior is not appropriate for our value recommendation functionality. We need that the system recommends full values (e.g. "Longitudinal Study") instead of splitting them into individual words (e.g. "Longitudinal", "Study"). We use the keyword tokenizer to output exactly the same string as it received, without any tokenization. The lowercase filter normalizes the text to lower case. We also use a dynamic template to apply our custom analyzer to all fields.

```
PUT /cedar
{
  "settings":{
     "index":{
        "analysis":{
           "analyzer":{
              "analyzer_keyword":{
                 "tokenizer":"keyword",
                 "filter":"lowercase"
              }
           }
        }
     }
  },
  "mappings": {
    "template_instances": {
      "dynamic_templates": [
        {
          "my_template": {
            "match": "*",
            "match_mapping_type": "string",
            "mapping": {
              "type": "string",
              "analyzer":"analyzer_keyword"
            }
          }
        }
      ]
    }
  }
}
```

In order to index template instances (value recommendation functionality), using the following cluster, index and type:

* Cluster: elasticsearch_cedar
* Index: cedar
* Type: template_instances