Below is a diagram of the components that make up the CEDAR server ecosystem, and the relations between them


![Services Architecture](https://github.com/metadatacenter/cedar-docs/blob/develop/diagrams/services-architecture/CEDAR-services-architecture.png)
             Virtual Host                    Entry point            Proxied to
    
       cedar.metadatacenter.org ------------> nginx:80 ----------> localhost:4200
    
    template.metadatacenter.org -------|                   |-----> localhost:9000 ---
                                       |                   |                        |
        repo.metadatacenter.org -------|----> nginx:80 --> |-----> localhost:9001 --|
                                       |                   |           |            |
      schema.metadatacenter.org -------|                   |-----> localhost:9002 --|
                                                                                    |
                                                                                    |
                                                                                 MongoDB
