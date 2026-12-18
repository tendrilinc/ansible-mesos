ansible-mesos - Ansible Playbook for Mesos
=============

[![Build Status](https://travis-ci.org/AnsibleShipyard/ansible-mesos.svg?branch=master)](https://travis-ci.org/AnsibleShipyard/ansible-mesos)

## Overview

The ansible-mesos role supports the installation and configuration of a mesos cluster with options for master, slave or a master-slave setup. It supports Ubuntu and RedHat/Centos. 

It also allows the setting of specific slave executors so you can run with native docker support.

## Requirements
  
  - ansible-zookeeper, or a zookeeper server

## Configuration

Combined with [Ansible groups](http://docs.ansible.com/intro_inventory.html#hosts-and-groups) this role makes it easy to specify a multi-node Mesos master for high availability.

* `zookeeper_hostnames` specifies the list of zookeeper nodes used by Mesos for HA. By default this is the current node's short hostname and the default zookeeper port (e.g. `mesos-master01:2181`). It can be constructed in your playbook by combining all nodes in your zookeeper group:

  ``` yaml
  - { role: 'ansible-mesos', zookeeper_hostnames: "{{ groups.zookeeper_hosts | join(':' + zookeeper_client_port + ',')  }}:{{ zookeeper_client_port  }}" }
  ```

  which produces ```zookeeper1:2181,zookeeper2:2181,zookeeper3:2181```. This gets merged into the mesos_zookeeper_masters uri.

* `mesos_zookeeper_credentials` (required) is the ZooKeeper digest credential, `user:password`, that masters and agents use. Keep it in Ansible Vault; the password must not contain `@` or `/`. With it, Mesos creates its znodes readable by everyone but writable only by that identity, so an unauthenticated ZooKeeper client cannot change leader election. The full URL is written only to `mesos_zookeeper_url_file` (default `/etc/mesos-zk`, mode 0400, owned by `mesos_owner`), and Mesos reads it through `--zk=file://...` / `MESOS_MASTER=file://...`, so the credential is not in world-readable config files, unit files or process arguments. The play fails if no credential is set, unless you set `mesos_zookeeper_allow_unauthenticated: true` to accept world-writable znodes; existing playbooks must add one of the two when upgrading. Agents get the same credential on purpose: Mesos agents create `/mesos` if it does not exist yet, and without the credential an agent that starts before the masters would create it with an open ACL. Root on any Mesos host can therefore change leader election; treat agent hosts as trusted for ZooKeeper.

  **Existing clusters:** znodes created before credentials were set keep their open ACL. After the role has restarted all masters with credentials, lock the persistent znodes once with ZooKeeper's `zkCli.sh` (adjust the path if you changed `mesos_zookeeper_masters`):

  ```
  addauth digest <user>:<password>
  setAcl /mesos world:anyone:r,auth::cdrwa
  setAcl /mesos/log_replicas world:anyone:r,auth::cdrwa
  ```

  Then check with `getAcl /mesos` that only `world:anyone` read access remains besides the digest identity.

* `mesos_slave_credential` (required, `{principal: ..., secret: ...}`) and `mesos_framework_credentials` (required on masters, a list of `{principal: ..., secret: ...}`) make masters accept only agents and frameworks that authenticate (`--authenticate`, `--authenticate_slaves`). Keep the secrets in Ansible Vault. Masters read all of them from `mesos_credentials_file` (default `/etc/mesos-credentials`) and agents read their own from `mesos_slave_credential_file` (default `/etc/mesos-credential`). Both files are mode 0400 and owned by `mesos_owner`, so the secrets are not in world-readable config files, unit files or process arguments. Masters also enforce the ACLs in `mesos_acls_file` (default `/etc/mesos-acls`). These ACLs deny by default: only the principals in `mesos_framework_credentials` may register frameworks, and they may run tasks only as the users in `mesos_run_as_users` (default `["nobody"]`). Tearing down frameworks and every other action is denied. Add `root` to `mesos_run_as_users` only if every framework may run commands as root on the agents. Set `mesos_acls` to the full Mesos ACL JSON to grant more. With `--credentials` set, Mesos 0.25 also requires HTTP basic auth on the operator endpoints that it authenticates, such as `/master/teardown`. The play fails if the credentials are not set, unless you set `mesos_allow_unauthenticated: true`, which leaves Mesos without authentication or ACLs. Then anyone who can reach port 5050 can run tasks as root on every agent. Existing playbooks, frameworks and agents must get the credentials when upgrading.

  Network access: Mesos 0.25 cannot authenticate read-only endpoints, and not every operator endpoint (for example the maintenance endpoints and the agent's `/files` sandbox browser). The role manages no firewall. Allow ports `mesos_master_port` (5050) and `mesos_slave_port` (5051) only from the cluster's hosts and your operators.

  Isolation: the role sets no `--isolation`, so tasks run with `posix/cpu,posix/mem` and share the agent's filesystem, PID and network namespaces. Tasks are kept from root only by the run-as user ACL.
 
* `mesos_quorum` specifies the size of the quorum for leader election. If you are running a cluster with multiple masters, you will want to set this value to `n/2 + 1`, where `n` is the number of Mesos masters in the cluster. Defaults to 1.

* `mesos_hostname` is used to identify hosts in the Mesos cluster. It defaults to `{{ ansible_hostname }}`, which is the short hostname of the server. If you have multiple hosts with the same short hostname, you may want to set this to `{{ ansible_fqdn }}` or `{{ ansible_default_ipv4.address }}` to ensure the Mesos hostname is unique.

* `mesosphere_apt_key_fingerprint` (Debian/Ubuntu) is the full fingerprint of the Mesosphere apt signing key. The key is downloaded over HTTPS into `mesosphere_apt_keyring`, and the play fails before the repository is added unless that keyring holds exactly this key. With apt 1.1 or later (Debian 9+, Ubuntu 16.04+) the key is trusted for the Mesosphere repository only (`signed-by`), and a copy previously imported into apt's global keyring is removed. Older apt has no `signed-by`, so there the verified key is linked into `/etc/apt/trusted.gpg.d/` and trusted for every apt source.

  Known limitations:
  - The key is fetched from `https://keyserver.ubuntu.com` with certificate validation. Targets whose Python lacks SNI (older than 2.7.9, e.g. Ubuntu 12.04/14.04) cannot validate that certificate, so the play fails there.
  - With apt 1.1 or later, any other source entry for the same Mesosphere repository (e.g. added by another role) must use the same `signed-by` keyring, or `apt-get update` fails with "Conflicting values set for option Signed-By".

* `mesosphere_yum_key_fingerprint` and `epel_key_fingerprint` (RedHat/CentOS) are the full fingerprints of the Mesosphere and EPEL signing keys (the EPEL one is picked per OS version from `epel_key_fingerprints` in `vars/RedHat.yml`). The keys are downloaded from `https://keyserver.ubuntu.com` and the repository RPMs from `mesosphere_yum_repo` and `epel_repo` into `/var/cache/ansible-mesos`. The play fails before an RPM is installed unless its key file holds exactly the pinned key and the RPM is signed by that key. On every run it then fails before any package is installed unless every repository the RPMs enabled has `gpgcheck=1` and a `gpgkey` that names only local files holding exactly the pinned key. The verified keys are imported into the rpm database, so `mesos` and the other packages from these repositories are checked against them. The keyserver's SNI limitation above applies here too (e.g. CentOS 6).

### Docker Support

Docker is only required on slave nodes and is not installed by default. To use docker with Mesos ensure that docker is installed on slave nodes. You can then set ```mesos_containerizers: "docker,mesos"``` for slave nodes.

Warning: Mesos 0.25 ACLs cannot restrict Docker options. With the Docker containerizer, any framework allowed to run tasks can start privileged containers or mount host paths, which grants root on the agent. Enable it only if every framework principal is trusted with root on the agents.

See the ```vars/main.yml``` file for specific role settings and [the Mesos configuration page for Mesos settings](http://mesos.apache.org/documentation/latest/configuration/).
