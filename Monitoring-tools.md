## Monitoring services

In order to monitor some of Rucio instances, the following links are available: 

### Kubernetes monitoring by Kibana

* Kubernetes can be monitored in [Kibana](https://meter.cern.ch/public/_plugin/kibana/#/dashboard/temp/AWnHZurTG73ephh9HI1F) (CMS MONIT should add a k8s app that will produce a Grafana page for Rucio cluster as this one [Grafana](https://monit-grafana.cern.ch/d/taQlRuxik/kubernetes-cluster?orgId=1&refresh=30s))



### Rucio graphite monitoring

* ATLAS dashboard can be checked [here](http://rucio-graphite-prod.cern.ch:3000/d/000000003/monitoring-rucio-overview?orgId=1)
* Development clone can be seen on [Grafana](https://monit-grafana.cern.ch/d/000000003/monitoring-rucio-overview?orgId=11)
        (It uses Rucio-graphite-dev datasource which points to http://cms-rucio-graphite-dev.cern.ch)



### Rucio Raw events monitoring

* Raw events monitoring [page](https://monit-kibana.cern.ch/kibana/goto/e5cc1445f97161e0083256dc8af0e9ed)
CMS MONIT needs to add cms_rucio_raw_events to grafana sources



### Rucio WebUI

* [WebUI](https://cms-rucio-webui-dev.cern.ch/)
* More details about the UI can be found on the following paper [Doc](https://iopscience.iop.org/article/10.1088/1742-6596/664/6/062028)



### FTS

* FTS3 [monitoring](https://monit-grafana.cern.ch/d/000000420/fts-transfers-30-days?orgId=20&var-bin=$__auto_interval&var-dst_country=France&var-dst_country=Italy&var-dst_country=USA&var-dst_site=All&var-fts_server=fts3.cern.ch&var-group_by=activity&var-src_country=France&var-src_country=Italy&var-src_country=USA&var-src_site=All&var-vo=cms)
* FTS [dashboard](https://fts3.cern.ch:8449/fts3/ftsmon/#/)
* [More details](https://iopscience.iop.org/article/10.1088/1742-6596/664/6/062051)

Note that *cms-rucio-webui-dev.cern.ch* and *cms-rucio-graphite-dev.cern.ch* are currently behind the CERN firewall so you will need a SOCKS proxy or similar to access them.
