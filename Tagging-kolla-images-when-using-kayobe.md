
in kayobe config:

```
--- a/etc/kayobe/kolla.yml
+++ b/etc/kayobe/kolla.yml
@@ -27,17 +27,17 @@
 # Kolla-ansible installation.
 
 # Type of Kolla-ansible control installation. One of 'binary' or 'source'.
-#kolla_ansible_ctl_install_type:
+kolla_ansible_ctl_install_type: source
 
 # Path to directory for kolla-ansible source code checkout.
 #kolla_ansible_source_path:
 
 # URL of Kolla Ansible source code repository if type is 'source'.
-kolla_ansible_source_url: https://www.github.com/stackhpc/kolla-ansible
+kolla_ansible_source_url: https://www.github.com/jovial/kolla-ansible
 
 # Version (branch, tag, etc.) of Kolla Ansible source code repository if type
 # is 'source'.
-kolla_ansible_source_version: stackhpc/pike 
+kolla_ansible_source_version: ipxe 
```
The change below changes the image that kayobe pulls from the docker repo on the controller:

```
+++ b/etc/kayobe/kolla/globals.yml
@@ -5,3 +5,4 @@ rabbitmq_monitoring_user: "monitoring"
 keystone_token_provider: "fernet"
 
 magnum_tag: 6.0.0.0
+ironic_pxe_tag: wjs-exp
```

The change below changes the tag kolla-build applies to the docker image (these are built on the seed):

```
+++ b/etc/kayobe/kolla/kolla-build.conf
@@ -3,3 +3,4 @@
 # repo server listening on it.
 # TODO(dszumski): Deploy the repo server with Kayobe?
 rpm_setup_config = http://172.17.0.1:4121/Monasca-Extras/monasca-extras.repo
+tag = wjs-exp
```

build new images:

```
kayobe overcloud container image build ironic-pxe --push
```

deploy the new images (you may have to delete docker image on controller to get it to update):

```
kayobe overcloud service deploy --kolla-skip-tags common --kolla-tags ironic
```