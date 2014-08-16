Ideally PipelineDB's clustering engine should be as decoupled from the core product as possible. This will allow us to open source the core in the future if we choose to, while still being able to sell a clustered, highly available enterprise product. Additionally, this architecture will allow us to ship and iterate on the core product faster, as the usage patterns for a single server deployment are nearly identical to those of a clustered deployment.

The clustering engine would only be concerned with reliably ingesting streaming data, which the Pipeline core could then read as long as it exposed an endpoint to write to.

The CQ engine should also be as decoupled from the Postgres core as possible. It's only responsibilities should be: 

1) Continuously execute plans on all nodes

2) Continuously send partial results to coordinator process

3) Merge partial results with materialization tables
 