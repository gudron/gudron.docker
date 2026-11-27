# Docker role

Ansible role for installing and configuring Docker CE from the official
Docker repositories. Originally taken from the Kubespray docker role and
maintained as a standalone role.

## Requirements

- ansible-core >= 2.12
- Supported platforms:
  - Ubuntu jammy, noble
  - Debian bullseye, bookworm, trixie
  - CentOS 7, 8
  - Fedora
  - SLES / openSUSE
  - Alpine (packages from the distribution repository, openrc)
  - ClearLinux (packages from the distribution repository)

## Docker CE versions

The role pins docker-ce and docker-ce-cli packages per distribution:

- default `docker_version` is `'28.3'`;
- available version keys per platform are defined in `vars/<os>.yml`
  (Debian/Ubuntu: 18.09–28.3; RedHat: 18.09–28.3; Fedora: 19.03–28.5);
- `latest` installs the latest docker-ce from the configured repository;
- `stable`/`edge` are aliases of the pinned stable version where defined.

## Role variables

### Main

| Variable | Default | Description |
|---|---|---|
| `docker_version` | `'28.3'` | docker-ce version key (see `docker_versioned_pkg` in `vars/`) |
| `docker_cli_version` | `"{{ docker_version }}"` | docker-ce-cli version key |
| `docker_bin_dir` | `"/usr/bin"` | Directory with the docker binary |
| `docker_repo_key_keyring` | — (commented) | Path to store the apt repository key (e.g. `/etc/apt/trusted.gpg.d/docker.gpg`) |
| `docker_cgroup_driver` | `systemd` | Value of `--exec-opt native.cgroupdriver` |
| `docker_daemon_graph` | `"/var/lib/docker"` | Value of `--data-root` |
| `docker_log_opts` | `"--log-opt max-size=50m --log-opt max-file=5"` | Log options added to `DOCKER_OPTS` (not applied on SUSE) |
| `docker_insecure_registries` | `[]` | List of `--insecure-registry` entries |
| `docker_registry_mirrors` | `[]` | List of `--registry-mirror` entries |
| `docker_plugins` | `[]` | List of docker plugins to install (`docker plugin install`) |
| `docker_orphan_clean_up` | `false` | Enable orphaned container cleanup on docker start |
| `retry_stagger` | `5` | Delay between retries of package/key tasks |
| `proxy_env` | `{}` | Environment passed to the apt key task |
| `is_fedora_coreos` | `false` | Set to `true` on Fedora CoreOS hosts |
| `yum_repo_dir` | `/etc/yum.repos.d` | Directory for yum repository files |
| `containerd_package` | `containerd.io` | containerd package name used for dpkg hold/unhold |
| `host_architecture` | mapping of `ansible_facts['architecture']` | Architecture name used in repo URLs (`x86_64→amd64`, `aarch64→arm64`, `armv7l→arm`) |

### Docker CE repositories

| Variable | Default | Description |
|---|---|---|
| `docker_fedora_repo_base_url` / `docker_fedora_repo_gpgkey` | download.docker.com (fedora) | Fedora repo URL / GPG key |
| `docker_rh_repo_base_url` / `docker_rh_repo_gpgkey` | download.docker.com (rhel) | CentOS/RedHat repo URL / GPG key |
| `docker_ubuntu_repo_base_url` / `docker_ubuntu_repo_gpgkey` / `docker_ubuntu_repo_repokey` | download.docker.com (ubuntu) | Ubuntu repo URL / GPG key URL / key ID |
| `docker_debian_repo_base_url` / `docker_debian_repo_gpgkey` / `docker_debian_repo_repokey` | download.docker.com (debian) | Debian repo URL / GPG key URL / key ID |

### DNS options (used when `resolvconf_mode=docker_dns`)

| Variable | Default | Description |
|---|---|---|
| `dns_mode` | `none` | Can be `coredns`, `coredns_dual`, `manual` or `none` |
| `resolvconf_mode` | `host_resolvconf` | Can be `docker_dns`, `host_resolvconf` or `none` |
| `docker_dns_servers_strict` | `true` | Fail when more than 3 nameservers are configured (instead of trimming to 3) |

### Package removal on upgrade

- `docker_remove_packages_yum` / `docker_remove_packages_apt` — legacy
  docker packages removed before installation;
- `podman_remove_packages_yum` (`['podman']`) — podman packages removed on
  RedHat family to avoid containerd.io conflicts.

## Example playbook

```yaml
- hosts: all
  become: true
  roles:
    - role: gudron.docker
      vars:
        docker_version: '28.3'
```

## License

Apache
