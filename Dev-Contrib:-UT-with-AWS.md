Unit Tests execution requires an Openstack endpoint platform ; Tips with Amazon EC2.

## Openstack platform creation

1. On Amazon AWS, create a *Ubuntu ~t2.large* instance.
1. Install Openstack [DevStack](https://docs.openstack.org/devstack/latest/) on it, using **pike** version (the last with keystone identity v2) ; add `-b stable/pike` at end of `git clone` command)
1. Update *Security group* of instance to authorize port HTTP 80

Check if all is OK by retrieve a token through API using *demo* user (*theAwsInstanceUrl* & *theAdminPassword* to update): 

```
curl --request POST --include --header "Content-Type: application/json" \
     --data '{"auth":{"identity":{"methods":["password"],"password":{"user":{"name":"demo","domain":{"name":"default"},"password":"theAdminPassword"}}},"scope":{"project":{"name":"demo","domain":{"name":"default"}}}}}' \
     https://theAwsInstanceUrl/identity/v3/auth/tokens

--> HTTP/1.1 201 Created
```
## Openstack platform configuration

TODO: Floating ip creation.