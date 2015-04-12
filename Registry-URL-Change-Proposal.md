# currently


https://registry.cdlib.org/solr        --> there is some reason this redirects.. to -->

https://registry.cdlib.org/solr/query <-- 403s if incorrect or missing `X-Authentication-Token` header

Solr server runs on VM in UCOP datacenter.

# proposed

https://registry.cdlib.org/solr  <-- some minimal page lives here / docs live here 

https://registry.cdlib.org/solr/prod  <-- The published index

https://registry.cdlib.org/solr/pend  <-- Full scale test harvests

https://registry.cdlib.org/solr/test  <-- Small sample set for tests

Solr runs in elastic beanstalk (maybe not test).


# relationship to calisphere development

calisphere-beta-dev.cdlib.org  -- build nightly
 -> test-index for solr
 -> joel’s bucket

calisphere.cdlib.org -- build weekly
 -> prod-index for solr
 -> frozen bucket