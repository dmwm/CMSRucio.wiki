Here we list the various instances and flavors of Rucio servers that exist in CMS. Things are not harmonized yet for since we started this exercise using personal resources. We also are missing the ability to run the authorization servers within kubernetes, which we hope is coming. As we phase out the test servers and make new ones, we expect that the naming will become more consistent.

|Instance|Openstack cluster|Rucio server|Version|Auth server (project)|Database|Uses|
|---------|----------|------------|----|---------|--------|-----|
|Testbed|cmsruciotestbed1|cms-rucio-testbed|1.18.9|cms-rucio-auth-testbed|test on int2r|Andrea's sync tests|
|Development| cmsruciodev |cms-rucio-dev|1.19.0|cms-rucio-tb-authz:444 (CMSRucio)|dev on int2r, schema 1.19|Andrea's sync tests<br>Katy's CTA development|
|Integration| cmsrucioint1 |cms-rucio-int|1.19.5|cms-rucio-auth-int|prod on cmsr, schema 1.19|Nothing yet|
|Production|NA|NA|NA|prod on cmsr|Production (future)|