# 🤖 Ansible Beginner Playbooks

A collection of beginner-friendly Ansible playbooks built while learning the fundamentals. Each playbook demonstrates a specific module or concept in Ansible.

---

## 📁 Repository Structure

```
├── banana.yml
├── command.yml
├── copy.yml
├── copy_file.yml
├── file.yml
├── fruits.yml
├── package.yml
├── perm.yml
├── replace.yml
├── lineinfile.yml
├── service.yml
├── archive.yml
├── roles.yml
├── inventory
└── inventory_table
```

---

## 📋 Playbooks

### `banana.yml` — Conditionals (`when`)
Demonstrates how to use conditional logic in Ansible tasks using the `when` clause.

- **Module used:** `command`
- **Concept:** A variable `fruit` is set to `"banana"`. Two tasks run an `echo` command — only the one whose condition matches the variable value will execute.
- **Key takeaway:** The `when` clause lets you control whether a task runs based on a variable or expression.

---

### `command.yml` — Running Shell Commands
Shows how to execute a shell command on the target host using the `command` module.

- **Module used:** `command`
- **Concept:** Reads the contents of `/etc/resolv.conf` on localhost.
- **Key takeaway:** The `command` module runs a command directly without going through a shell, making it simple and safe for basic commands.

---

### `copy.yml` — Copying Files to Nodes
Demonstrates copying a file from one location to another on remote hosts.

- **Module used:** `copy`
- **Concept:** Copies `index.html` to `/opt/blog` on all hosts. Uses `remote_src: yes` to indicate the source file is already on the remote machine (not the control node).
- **Key takeaway:** The `copy` module handles file transfers. `remote_src: yes` means the source file lives on the managed node itself.

---

### `copy_file.yml` — Copy with Ownership, Permissions & Conditionals
Copies different files to different nodes based on the hostname, and sets ownership and permissions on each.

- **Module used:** `copy`
- **Concept:**
  - Copies `blog.txt` to `node01` with owner/group `bob` and permissions `0640`.
  - Copies `story.txt` to `node02` with owner/group `sam` and permissions `0400`.
  - Uses `when: inventory_hostname == "nodeXX"` to target specific hosts.
- **Key takeaway:** Combine `copy` with `when` and `inventory_hostname` to apply different tasks to different hosts in a single play.

---

### `file.yml` — Creating Files with Content
Shows how to create a file and write content into it directly from the playbook.

- **Module used:** `copy`
- **Concept:** Creates `/opt/file.txt` on `node01` with a custom string as its content, using the `content` parameter instead of `src`.
- **Key takeaway:** The `copy` module's `content` parameter lets you write text directly into a file without needing a source file.

---

### `fruits.yml` — Variables and Lists
Demonstrates how to define a list variable and use it in a playbook.

- **Module used:** `command`
- **Concept:** Defines a `fruits` list variable containing Apple, Banana, Grapes, and Orange, then echoes "Apple".
- **Key takeaway:** Ansible supports list-type variables under `vars`. This playbook is a starting point for learning loops with lists.

---

### `package.yml` — Installing Packages with Yum
Demonstrates how to install a system package using the `yum` module.

- **Module used:** `yum`
- **Concept:** Installs `vim-enhanced` on localhost using `state: present`.
- **Key takeaway:** The `yum` module manages packages on RPM-based systems (RHEL, CentOS, Fedora). `state: present` ensures the package is installed; `state: absent` removes it.

---

### `perm.yml` — File Permissions and Ownership
Shows how to create files and assign ownership/group permissions using the `file` module, with tasks spread across two different hosts.

- **Module used:** `file`
- **Concept:**
  - On `node01`: Creates `/opt/news/blog.txt` and assigns it to the group `sam`. Uses `tags: skip` to allow this task to be skipped when running with `--skip-tags`.
  - On `node02`: Creates `/opt/news/story.txt` and sets the owner to `sam`.
- **Key takeaway:** The `file` module manages file state (`touch`, `directory`, `absent`, etc.) and lets you set `owner`, `group`, and `mode`.

---

### `replace.yml` — Find and Replace in Files
Demonstrates how to find a string in a file and replace it with another string.

- **Module used:** `replace`
- **Concept:**
  - On `node01`: Replaces `"Kodekloud"` with `"Ansible"` in `/opt/music/blog.txt`.
  - On `node02`: Replaces `"Ansible"` with `"Kodekloud"` in `/opt/music/story.txt`.
- **Key takeaway:** The `replace` module uses regular expressions (`regexp`) to find and replace text in files — similar to `sed` in Linux.

---

### `lineinfile.yml` — Insert a Line into a File
Shows how to ensure a specific line exists in a file, inserting it if it doesn't.

- **Module used:** `lineinfile`
- **Concept:** Inserts `"Welcome to KodeKloud Labs!"` at the beginning of `/var/www/html/index.html` using `insertbefore: BOF` (Beginning Of File). `state: present` ensures the line exists.
- **Key takeaway:** The `lineinfile` module is ideal for managing individual lines in config files without rewriting the entire file.

---

### `service.yml` — Installing and Starting a Service
Demonstrates how to install a package and immediately start its service in the same playbook.

- **Modules used:** `yum`, `service`
- **Concept:** Installs the `vsftpd` FTP package and starts its service on all hosts.
- **Key takeaway:** Chaining a package install with a service start is a very common Ansible pattern for setting up servers.

---

### `archive.yml` — Creating a Compressed Archive
Shows how to compress a directory into a `.tar.gz` archive file.

- **Module used:** `archive`
- **Concept:** Compresses the entire `/usr/src/ecommerce/` directory into `/opt/ecommerce/demo.tar.gz` on all hosts.
- **Key takeaway:** The `archive` module creates compressed files (`.gz`, `.bz2`, `.zip`, etc.) from files or directories on the managed node.

---

### `roles.yml` — Using Ansible Roles
Demonstrates how to apply a role to a host instead of writing tasks directly in the playbook.

- **Concept:** Applies the `roles/package` role to `node01`. The role installs and starts **Nginx** using the `ansible.builtin.package` and `ansible.builtin.service` modules.
- **Key takeaway:** Roles are a way to organise playbooks into reusable, structured components. Each role has its own `tasks/`, `handlers/`, `vars/`, and `files/` directories.

---

## 🗂️ Inventory Files

### `inventory`
A simple inventory file grouping two nodes under `[web_nodes]`.

- Defines `node01` and `node02` with SSH credentials.
- Uses `ansible_user` and `ansible_ssh_pass` for authentication.

### `inventory_table`
A more detailed inventory showing multiple groups and connection types.

- **Web servers** (`web_node1–3`): Connect via **WinRM** (Windows Remote Management).
- **DB servers** (`sql_db1–2`): Connect via **SSH**.
- **Groups:** Nodes are organised into `[db_nodes]`, `[web_nodes]`, `[boston_nodes]`, and `[dallas_nodes]`.
- **Nested group:** `[us_nodes:children]` combines `boston_nodes` and `dallas_nodes` into a parent group.

---

## 🧩 Modules Summary

| Module | Playbook(s) | What it does |
|---|---|---|
| `command` | `banana.yml`, `command.yml`, `fruits.yml` | Runs a command on the target host |
| `copy` | `copy.yml`, `copy_file.yml`, `file.yml` | Copies files or writes content to files |
| `file` | `perm.yml` | Creates/deletes files and sets permissions |
| `replace` | `replace.yml` | Finds and replaces text in a file |
| `yum` | `package.yml`, `service.yml` | Installs/removes packages on RPM-based systems |
| `lineinfile` | `lineinfile.yml` | Adds or ensures a line exists in a file |
| `service` | `service.yml` | Starts, stops, or restarts system services |
| `archive` | `archive.yml` | Creates compressed archive files |
| `package` | `roles.yml` | Generic package manager (distro-agnostic) |

---

## 🚀 Getting Started

**Run a playbook:**
```bash
ansible-playbook -i inventory <playbook>.yml
```

**Run with privilege escalation:**
```bash
ansible-playbook -i inventory copy.yml --become
```

**Skip tagged tasks:**
```bash
ansible-playbook -i inventory perm.yml --skip-tags skip
```

**Disable host key checking:**
```bash
ANSIBLE_HOST_KEY_CHECKING=False ansible-playbook -i inventory roles.yml
```

**Dry run (no changes applied):**
```bash
ansible-playbook -i inventory play.yml --check --diff
```

**Syntax check only:**
```bash
ansible-playbook -i inventory play.yml --syntax-check
```

---

## 🔧 Useful Ansible Commands

### Inventory
```bash
# List all hosts and groups in your inventory
ansible-inventory -i inventory --list

# Ping all hosts
ansible all -i inventory -m ping
```

### Ad-Hoc Commands
```bash
# Run a command on all hosts
ansible all -i inventory -m command -a "uptime"

# Copy a file
ansible all -i inventory -m copy -a "src=/tmp/file.txt dest=/opt/file.txt"

# Install a package
ansible all -i inventory -m yum -a "name=nginx state=present" --become

# Start a service
ansible all -i inventory -m service -a "name=nginx state=started" --become
```

### Roles
```bash
# Install a role from Ansible Galaxy
ansible-galaxy install geerlingguy.nodejs -p /home/bob/playbooks/roles

# Create a new role scaffold
ansible-galaxy init role_name
```

### Config & Docs
```bash
# List all available modules
ansible-doc -l

# View config options
ansible-config list
ansible-config view
ansible-config dump
```

---

## 📚 Course Reference
These playbooks were built as part of an **Ansible Beginner** course on [KodeKloud](https://kodekloud.com).
