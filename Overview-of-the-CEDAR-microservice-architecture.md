    Virtual Host                               Entry point          Proxied to
    
    cedar.metadatacenter.org ----------------> nginx:80 ----------> localhost:4200
    
    template.metadatacenter.orgx -------|                   |-----> localhost:9000
                                        |                   |
        repo.metadatacenter.orgx -------|----> nginx:80 --> |-----> localhost:9001
                                        |                   |
      schema.metadatacenter.orgx -------|                   |-----> localhost:9002
