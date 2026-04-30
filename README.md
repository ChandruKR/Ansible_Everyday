# 🤖 Ansible Beginner Playbooks

A collection of beginner-friendly Ansible playbooks built while learning the fundamentals. Each playbook demonstrates a specific module or concept in Ansible.

---

## 📁 Repository Structure

```
├── banana.yml
├── command.yml
├── copy.yml
├── file.yml
├── fruits.yml
├── perm.yml
├── replace.yml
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
| `copy` | `copy.yml`, `file.yml` | Copies files or writes content to files |
| `file` | `perm.yml` | Creates/deletes files and sets permissions |
| `replace` | `replace.yml` | Finds and replaces text in a file |

---

## 🚀 Getting Started

**Run a playbook:**
```bash
ansible-playbook -i inventory <playbook>.yml
```

**Run with privilege escalation (become):**
```bash
ansible-playbook -i inventory copy.yml --become
```

**Skip tagged tasks:**
```bash
ansible-playbook -i inventory perm.yml --skip-tags skip
```

---

## 📚 Course Reference
These playbooks were built as part of an **Ansible Beginner** course on [KodeKloud](https://kodekloud.com).
