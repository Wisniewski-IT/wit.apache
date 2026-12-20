# WIT: configure apache and php

https://github.com/gcoop-libre/ansible-role-apache
https://santoshk.dev/posts/2022/automate-https-certificates-with-ansible-roles/

## Requirements

required roles:

- geerlingguy.apache
- geerlingguy.php

### Test requirements for molecule
install molecule and molecule docker:
`sudo pip3 install molecule molecule-docker`

add user to docker group:
`sudo usermod -aG docker $USER`


## Role Variables

### Static site copy

Set `apache_copy` to a source site identifier to create the Apache vhost and copy the source files into the target webroot. The default value is `none`, which disables copying.

- `apache_copy`: Source site identifier. The target is `{{ webroot }}/{{ inventory_hostname }}`.
- `apache_copy_source`: Source host, defaulting to `localhost`. Any other value is accessed over SSH.
- `apache_copy_source_dir`: Optional exact source directory. If empty, the source directory is resolved as `apache_copy_source_webroot/apache_copy`.
- `apache_copy_source_webroot`: Source webroot, defaulting to `webroot`.
- `apache_copy_ssh_user`: Optional SSH user for remote sources.
- `apache_copy_ssh_args`: Optional additional SSH arguments.

The source directory must exist. The target directory must be empty; the role fails before copying when it already contains files or directories. Existing target content is never deleted or overwritten.

Example for a local source:

```yaml
apache_copy: "existing-site.example"
apache_copy_source: "localhost"
apache_copy_source_webroot: "/var/www/vhosts"
```

Example for a remote source:

```yaml
apache_copy: "existing-site.example"
apache_copy_source: "source.example"
apache_copy_source_dir: "/var/www/vhosts/existing-site.example/httpdocs"
apache_copy_ssh_user: "root"
```

## Dependencies

A list of other roles hosted on Galaxy should go here, plus any details in regards to parameters that may need to be set for other roles, or variables that are used from other roles.

## Example Playbook

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

    - hosts: servers
      roles:
         - { role: username.rolename, x: 42 }

## License

BSD

## Author Information

An optional section for the role authors to include contact information, or a website (HTML is not allowed).
