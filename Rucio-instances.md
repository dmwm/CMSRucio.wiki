Here we list the various instances and flavors of Rucio servers that exist in CMS. Things are not harmonized yet for since we started this exercise using personal resources. We also are missing the ability to run the authorization servers within kubernetes, which we hope is coming. As we phase out the test servers and make new ones, we expect that the naming will become more consistent.

The scheme for other servers in the setup is always cms-rucio-[server]-[instance] where [server] can be auth, graphite, webui, etc.

|Instance|Openstack cluster|Rucio server|Version|Database|Uses|
|---------|----------|------------|---------|--------|-----|
|Testbed    | NA                      | NA          |NA           | test on int2r |          |
|Development| cmsruciodev2 (CMSRucio) |cms-rucio-dev|1.22.x       | dev on int2r  | Deployment tests |
|Integration| cmsrucioint1 (CMSWeb)   |cmsrucio-int |1.22.6       | int on cmsr   | Integration, CTA testing |
|Production | cmsrucioprod1 (CMSWeb)  |cms-rucio    |1.22.3.nano1 | prod on cmsr  | Production |