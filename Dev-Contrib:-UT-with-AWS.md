Unit Tests execution requires an Openstack endpoint platform ; Tips with Amazon EC2.

## Openstack platform creation

1. On Amazon AWS, create a *Ubuntu ~t2.large* instance.
1. Install Openstack [DevStack](https://docs.openstack.org/devstack/latest/) on it, using **pike** version (the last with keystone identity v2) ; add `-b stable/pike` at end of `git clone` command)
1. Update *Security group* of instance to authorize port HTTP **80** (Openstack main endpoint) and **9696** (Openstack network API)

Check if all is OK by retrieve a token through API using *demo* user (*theAwsInstanceUrl* & *theAdminPassword* to update): 

```
curl --request POST --include --header "Content-Type: application/json" \
     --data '{"auth":{"identity":{"methods":["password"],"password":{"user":{"name":"demo","domain":{"name":"default"},"password":"theAdminPassword"}}},"scope":{"project":{"name":"demo","domain":{"name":"default"}}}}}' \
     https://theAwsInstanceUrl/identity/v3/auth/tokens

--> HTTP/1.1 201 Created
```
## Openstack platform configuration

On Openstack dasboard:
1. Create a keypair (ex: **demo**) to use in tests files
2. Allocate some *floating ip* to the project (required for some unit test and good code coverage)

## Tests files content

Create tests files in directory `cloud-openstack-server/src/test/resources` (*theAwsURL* & *theAdminOrDemoPassword* should be updated).

**test.v3.properties**:
```
test.url=https://theAwsURL/identity/v3
test.identity=default:demo:default:demo
test.password=theAdminOrDemoPassword
test.region=RegionOne
```

**test.v3.yml**
```
openstack-test-teamcity-plugin:
  image: cirros-0.3.5-x86_64-disk
  flavor: m1.tiny
  network: private
  security_group: default
  key_pair: demo
  auto_floating_ip: true
```

**test.v2.properties**:
```
test.url=https://theAwsURL/identity/v2.0
test.identity=default:demo:default:demo
test.password=theAdminOrDemoPassword
test.region=RegionOne
```

**test.v2.yml**
```
openstack-test-teamcity-plugin:
  image: cirros-0.3.5-x86_64-disk
  flavor: m1.tiny
  network: private
  security_group: default
  key_pair: demo
```