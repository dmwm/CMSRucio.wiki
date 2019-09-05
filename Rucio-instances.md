Here we list the various instances and flavors of Rucio servers that exist in CMS. Things are not harmonized yet for since we started this exercise using personal resources. We also are missing the ability to run the authorization servers within kubernetes, which we hope is coming. As we phase out the test servers and make new ones, we expect that the naming will become more consistent.

The scheme for other servers in the setup is always cms-rucio-[server]-[instance] where [server] can be auth, graphite, webui, etc.

|Instance|Openstack cluster|Rucio server|Version|Database|Uses|
|---------|----------|------------|---------|--------|-----|
|Testbed|cmsruciotestbed2|cms-rucio-testbed|1.20.4.post1|test on int2r, schema 1.20 | Fabio RSE import/export|
|Development| cmsruciodev1 |cms-rucio-dev|1.20.2|dev on int2r, schema 1.20|Sync tests<br>CTA development|
|Integration| cmsrucioint1 |cms-rucio-int|1.20.2|prod on cmsr, schema 1.20|Nothing yet|
|Production|NA|NA|NA| NA|Production (future)|