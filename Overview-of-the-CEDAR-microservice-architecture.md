Below is a diagram of the components that make up the CEDAR server ecosystem, and the relations between them

             Virtual Host                    Entry point            Proxied to
    
       cedar.metadatacenter.org -------------> nginx:80 ----------> localhost:4200
    
    template.metadatacenter.orgx -------|                   |-----> localhost:9000 ---
                                        |                   |                        |
        repo.metadatacenter.orgx -------|----> nginx:80 --> |-----> localhost:9001 --|
                                        |                   |           |            |
      schema.metadatacenter.orgx -------|                   |-----> localhost:9002 --|
                                                                                     |
                                                                                     |
                                                                                  MongoDB
