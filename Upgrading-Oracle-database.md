Build the latest version of the rucio-upgrade container and push to docker hub 

Get it running in the right cluster with 
`kubectl apply -f int_upgrade.yaml `
Login to the database or otherwise find the latest alembic version $ALEMVER

Log into the running pod 
`kubectl exec -it rucio-upgrade-[hash]-[hash] /bin/bash`
Edit the resulting alembic.ini file to put the correct version_table_schema in

Run the command 
`alembic upgrade $ALEMVER:head  --sql`  
and save and inspect the results

Apply it with SQLPlus or another route after inspection

Remove the deployment from Kubernetes with `kubectl delete deployment rucio-upgrade`



