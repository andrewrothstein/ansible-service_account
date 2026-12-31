andrewrothstein.service_account
=========
![Build Status](https://github.com/andrewrothstein/ansible-service_account/actions/workflows/build.yml/badge.svg)

Creates a user/group and some directories for it.
Optionally installs a TLS key/cert

Installation
------------

From git, without contacting Ansible Galaxy. Add this to your `requirements.yml` and run `ansible-galaxy role install -r requirements.yml`:

```yml
- name: andrewrothstein.service_account
  src: https://github.com/andrewrothstein/ansible-service_account.git
  scm: git
  version: <commit sha>
```

Use the commit of the [release](https://github.com/andrewrothstein/ansible-service_account/tags) you want. A tag name also works, but a tag can be moved and a commit cannot.

From Ansible Galaxy:

```sh
ansible-galaxy role install andrewrothstein.service_account
```

Either way, the roles this one depends on are installed from git at the commits pinned in [meta/requirements.yml](meta/requirements.yml).

Requirements
------------

See [meta/main.yml](meta/main.yml)

Role Variables
--------------

See [defaults/main.yml](defaults/main.yml)

Dependencies
------------

See [meta/main.yml](meta/main.yml)

Example Playbook
----------------

See [test.yml](test.yml)

License
-------

MIT

Author Information
------------------

Andrew Rothstein <andrew.rothstein@gmail.com>
