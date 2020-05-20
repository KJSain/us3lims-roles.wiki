#Basic usage Overview: 

The example playbook for a full lims server is illustrated by [example-playbook.yml](https://github.com/KJSain/us3lims-roles/blob/master/example-playbook.yml). This should work out of the box to create a LIMs server and will be expanded to create an ultrascan in a box server eventually. If it's ready for certbot simply remove the self-signed variable. 

This playbook does not just deploy/create the LIMs server it will also keep it up to date. When a playbook is re-run immediately after the first run, there should be no changes made by the playbook due to ansible's idempotent philosophy. 