<div align="center">

![header](https://capsule-render.vercel.app/api?type=waving&color=0:5E4AE3,100:1A1B3A&height=230&section=header&text=Ansible%20%2B%20VyOS%20VLAN%20Automation&fontSize=44&fontColor=ffffff&desc=Inventory%20%7C%20Idempotent%20Playbooks%20%7C%20Verification%20Gate&descSize=18&descAlignY=65)

![Ansible Core](https://img.shields.io/badge/Ansible%20Core-2.20.1-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![VyOS](https://img.shields.io/badge/VyOS-2026.12.07%20rolling-F2A900?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.14.4-3776AB?style=for-the-badge&logo=python&logoColor=white)
![VMware](https://img.shields.io/badge/VMware-Workstation%20Pro%2017-607078?style=for-the-badge&logo=vmware&logoColor=white)
![WSL](https://img.shields.io/badge/Control%20node-WSL%20Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Collection](https://img.shields.io/badge/vyos.vyos-6.0.0-5E4AE3?style=for-the-badge)
![Evidence](https://img.shields.io/badge/Evidence-Before%20%2F%20After%20%2B%20Reboot-F57C00?style=for-the-badge)

**Two VyOS switches configured, checked and proven with Ansible.**
Every change has a before view, an after view and a second run that changes nothing. The VLANs are also tested with a ping across each one.

</div>

---

## 01 · 🧭 Network design
![NETWORK DESIGN](https://img.shields.io/badge/NETWORK_DESIGN-5E4AE3?style=for-the-badge)

Two VyOS virtual machines run in VMware Workstation Pro. Ansible runs in WSL Ubuntu on the same laptop and reaches both switches over SSH. Each switch has two network cards. Card 1 is the management card on the VMware NAT network. Card 2 joins a private LAN segment named `vlan-link`, which works as the cable between the two switches. The VLANs are built on card 2, so management traffic and VLAN traffic never share a card.

```
   WSL Ubuntu (Ansible control node)
            |
            |  SSH with a key         VMware NAT network 192.168.233.0/24
            +-----------------------------+------------------------------+
                                          |                              |
                              eth0 192.168.233.129           eth0 192.168.233.128
                                          |                              |
                                 [ Core-Switch-01 ]             [ Core-Switch-02 ]
                                          |                              |
                                        eth1 ---- LAN segment "vlan-link" ---- eth1
                                              VLAN 10 / 20 / 50 (802.1Q)
```

| Device | Interface | Address | How it is set | Role |
|---|---|---|---|---|
| Core-Switch-01 | eth0, VMware NAT | 192.168.233.129/24 | DHCP | Management and SSH |
| Core-Switch-01 | eth1, LAN segment `vlan-link` | none | - | Parent of the VLAN interfaces |
| Core-Switch-02 | eth0, VMware NAT | 192.168.233.128/24 | DHCP | Management and SSH |
| Core-Switch-02 | eth1, LAN segment `vlan-link` | none | - | Parent of the VLAN interfaces |

| VLAN | Name | Subnet | Core-Switch-01 | Core-Switch-02 |
|---|---|---|---|---|
| 10 | PRD_DATA | 10.10.10.0/24 | 10.10.10.1 | 10.10.10.2 |
| 20 | PRD_VOICE | 10.10.20.0/24 | 10.10.20.1 | 10.10.20.2 |
| 50 | SEC_CAMERAS | 10.10.50.0/24 | 10.10.50.1 | 10.10.50.2 |

VyOS is a router operating system, so a VLAN is built as an 802.1Q sub-interface (`vif`) on an Ethernet interface. The last number of each VLAN address comes from the host variable `device_id`: Core-Switch-01 has `device_id: 1` and Core-Switch-02 has `device_id: 2`.

<p align="center">
<img src="images/01-vmware-lan-segment.png" width="900"><br>
<em>Figure 01 - Core-Switch-01 network adapters: adapter 1 is NAT (management), adapter 2 is the LAN segment <code>vlan-link</code> that links the two switches.</em>
</p>

---

## 02 · 🔐 Reachability and secure login
![REACHABILITY](https://img.shields.io/badge/REACHABILITY_AND_LOGIN-0A66C2?style=for-the-badge)

Ansible lives in WSL, so WSL must reach `192.168.233.0/24`. This works only when WSL uses NAT networking (see section 09).

<p align="center">
<img src="images/02-wsl-ping-switches.png" width="900"><br>
<em>Figure 02 - WSL pings both switches: 3 of 3 replies and 0% packet loss each, TTL 63.</em>
</p>

The first login used the `vyos` password set during `install image`. It was typed in the terminal only and is not stored in any file. After that, Ansible logs in with an SSH key. The key pair is made in WSL, and only the public half goes to the switches. The private key stays in `~/.ssh`, outside this repo.

WSL terminal:

```
ssh-keygen -t ed25519 -f ~/.ssh/ansible_lab -N ""
awk '{print "set system login user vyos authentication public-keys lab-key type " $1; print "set system login user vyos authentication public-keys lab-key key " $2}' ~/.ssh/ansible_lab.pub
```

Then, on each switch (log in with the password once, type `configure`, paste the two printed lines, check them with `compare`):

```
commit
save
exit
exit
```

<p align="center">
<img src="images/03-ssh-key-login.png" width="900"><br>
<em>Figure 03 - Key login to Core-Switch-01: <code>ssh -i ~/.ssh/ansible_lab</code> goes straight to the VyOS prompt with no password question. The lines above it show the public key being added. No private key appears. The banner also shows that this VyOS release is not an LTS version.</em>
</p>

---

## 03 · 🧰 Ansible environment and inventory
![ANSIBLE SETUP](https://img.shields.io/badge/ANSIBLE_SETUP-2E7D32?style=for-the-badge)

<p align="center">
<img src="images/04-ansible-versions.png" width="900"><br>
<em>Figure 04 - <code>ansible [core 2.20.1]</code> with Python 3.14.4, and the collections <code>ansible.netcommon 8.2.0</code> and <code>vyos.vyos 6.0.0</code>.</em>
</p>

`configs/ansible.cfg` is read when Ansible runs from the `configs/` folder:

```ini
[defaults]
inventory = inventory.yaml
private_key_file = ~/.ssh/ansible_lab
host_key_checking = True
deprecation_warnings = False
```

| Setting | What it does |
|---|---|
| `inventory` | Names the file that lists the devices |
| `private_key_file` | The key used to log in, so no password is needed |
| `host_key_checking = True` | Ansible checks each switch fingerprint against `known_hosts` |
| `deprecation_warnings = False` | Hides deprecation notices that come from the collections, not from these files |

`configs/inventory.yaml` lists both switches in one group. It holds no password:

```yaml
all:
  children:
    vyos_switches:
      hosts:
        Core-Switch-01:
          ansible_host: 192.168.233.129
          device_id: 1
        Core-Switch-02:
          ansible_host: 192.168.233.128
          device_id: 2
      vars:
        ansible_user: vyos
        ansible_network_os: vyos.vyos.vyos
        ansible_connection: ansible.netcommon.network_cli
        vlan_interface: eth1
```

`network_cli` means Ansible opens an SSH session and types CLI commands the way a person would. `vlan_interface` is the parent interface for the VLANs, and `device_id` builds the last number of each VLAN address.

<p align="center">
<img src="images/05-facts-both-switches.png" width="900"><br>
<em>Figure 05 - <code>vyos_facts</code> returns SUCCESS for both switches: VyOS 2026.12.07-0017-rolling and the hostnames Core-Switch-01 and Core-Switch-02. The pink lines are deprecation notices from the collections, hidden later with <code>deprecation_warnings = False</code>.</em>
</p>

---

## 04 · 🧱 VLAN deployment
![VLAN DEPLOYMENT](https://img.shields.io/badge/VLAN_DEPLOYMENT-F57C00?style=for-the-badge)

A playbook is a YAML file that lists the jobs Ansible must do. The same file gives the same result on every switch and can be run again and again. First, a read-only playbook, `configs/show_interfaces.yaml`, shows the state of the switches:

```yaml
---
- name: Show interfaces table
  hosts: vyos_switches
  gather_facts: false

  tasks:
    - name: Read interfaces from the switch
      vyos.vyos.vyos_command:
        commands:
          - show interfaces
      register: result

    - name: Print the interface table
      ansible.builtin.debug:
        var: result.stdout_lines[0]
```

<p align="center">
<img src="images/06-before-interfaces.png" width="900"><br>
<em>Figure 06 - Before any change: <code>eth0</code> has 192.168.233.129/24 and 192.168.233.128/24 (MGMT), <code>eth1</code> has no address, and there is no <code>eth1.10</code>, <code>eth1.20</code> or <code>eth1.50</code>.</em>
</p>

`configs/configure_vlans.yaml` has three tasks:

```yaml
---
- name: Deploy VLANs on the VyOS Switches
  hosts: vyos_switches
  gather_facts: false

  tasks:
    - name: Ensure the VLANs exist on the link between the switches
      vyos.vyos.vyos_vlan:
        aggregate:
          - vlan_id: 10
            name: PRD_DATA
            interfaces: ["{{ vlan_interface }}"]
          - vlan_id: 20
            name: PRD_VOICE
            interfaces: ["{{ vlan_interface }}"]
          - vlan_id: 50
            name: SEC_CAMERAS
            interfaces: ["{{ vlan_interface }}"]
        state: present

    - name: Give each VLAN its address
      vyos.vyos.vyos_config:
        lines:
          - "set interfaces ethernet {{ vlan_interface }} vif 10 address '10.10.10.{{ device_id }}/24'"
          - "set interfaces ethernet {{ vlan_interface }} vif 20 address '10.10.20.{{ device_id }}/24'"
          - "set interfaces ethernet {{ vlan_interface }} vif 50 address '10.10.50.{{ device_id }}/24'"

    - name: Save the configuration so it survives a reboot
      vyos.vyos.vyos_config:
        save: true
      changed_when: false
```

| Task | Module | What it does |
|---|---|---|
| Ensure the VLANs exist | `vyos.vyos.vyos_vlan` | Creates `vif 10`, `vif 20` and `vif 50` on `eth1`, with the VLAN names as descriptions |
| Give each VLAN its address | `vyos.vyos.vyos_config` | Sends the `set ... address` lines and sends only the lines that are missing |
| Save the configuration | `vyos.vyos.vyos_config` | Saves the running configuration to the startup configuration |

<p align="center">
<img src="images/07-vlans-created-then-ok.png" width="900"><br>
<em>Figure 07 - The VLAN task on its first run: <code>changed=1</code> on both switches. The second run: <code>ok</code> and <code>changed=0</code>. This screenshot is from the first version of the playbook, which had only the VLAN task.</em>
</p>

<p align="center">
<img src="images/08-after-vlan-addresses.png" width="900"><br>
<em>Figure 08 - After the address task: Core-Switch-01 has 10.10.10.1, 10.10.20.1 and 10.10.50.1, Core-Switch-02 has the same with .2. All six VLAN interfaces are <code>u/u</code> with the descriptions PRD_DATA, PRD_VOICE and SEC_CAMERAS.</em>
</p>

<p align="center">
<img src="images/09-final-run-three-tasks-ok.png" width="900"><br>
<em>Figure 09 - The final playbook run: all three tasks are <code>ok</code> and <code>changed=0</code> on both switches. A run that changes nothing is what an idempotent playbook looks like.</em>
</p>

---

## 05 · 📡 Proof that the VLANs carry traffic
![TRAFFIC PROOF](https://img.shields.io/badge/TRAFFIC_PROOF-00838F?style=for-the-badge)

A VLAN that exists is not yet a VLAN that works. `configs/ping_vlans.yaml` makes each switch ping the other switch on all three VLANs. The other switch's number is `3 - device_id`. VyOS needs `count 3` after the address so the ping stops by itself.

```yaml
---
- name: Prove the VLANs carry traffic between the switches
  hosts: vyos_switches
  gather_facts: false

  tasks:
    - name: Ping the other switch on all three VLANs
      vyos.vyos.vyos_command:
        commands:
          - "ping 10.10.10.{{ 3 - device_id | int }} count 3"
          - "ping 10.10.20.{{ 3 - device_id | int }} count 3"
          - "ping 10.10.50.{{ 3 - device_id | int }} count 3"
      register: ping_results

    - name: Show the loss figure of each ping
      ansible.builtin.debug:
        msg: "{{ ping_results.stdout_lines | map('regex_search', '[0-9]+% packet loss') | list }}"
```

<p align="center">
<img src="images/10-ping-across-vlans.png" width="900"><br>
<em>Figure 10 - Each switch pings the other on VLAN 10, 20 and 50: <code>0% packet loss</code> three times for each switch.</em>
</p>

---

## 06 · 🚦 Verification gate
![VERIFICATION GATE](https://img.shields.io/badge/VERIFICATION_GATE-6A1B9A?style=for-the-badge)

A gate is a check that stops the run when something is wrong, so a bad state cannot pass quietly. The first version of this lab had a gate that failed on healthy interfaces. It searched the whole output for ` D `, and the legend line `Codes: ... D - Down` always contains it. This gate reads only the S/L column of each interface row, and keeps the rows that are not `u/u`.

`configs/verify_interfaces.yaml`:

```yaml
---
- name: Verify that every interface is up/up
  hosts: vyos_switches
  gather_facts: false

  tasks:
    - name: Read interfaces from the switch
      vyos.vyos.vyos_command:
        commands:
          - show interfaces
      register: interface_output

    - name: Collect interfaces that are not up/up
      ansible.builtin.set_fact:
        not_up: "{{ interface_output.stdout_lines[0] | select('search', ' (?!u/u)[uAD]/[uAD]( |$)') | map('trim') | list }}"

    - name: Stop if any interface is not up/up
      ansible.builtin.assert:
        that: not_up | length == 0
        success_msg: "ALL interfaces are up/up on {{ inventory_hostname }}"
        fail_msg: "Not up/up on {{ inventory_hostname }}: {{ not_up | join(' | ') }}"
```

The search pattern has four parts: a space, `(?!u/u)` for "not followed by `u/u`", `[uAD]/[uAD]` for a state and link pair such as `u/D` or `A/D`, and `( |$)` for a space or the end of the line.

<p align="center">
<img src="images/11-gate-healthy.png" width="900"><br>
<em>Figure 11 - Healthy network: the gate passes on both switches (<code>ok=3</code>, <code>failed=0</code>).</em>
</p>

A fault was added on purpose. On the Core-Switch-02 console:

```
configure
set interfaces ethernet eth1 vif 20 disable
commit
exit
```

<p align="center">
<img src="images/12-gate-catches-fault.png" width="900"><br>
<em>Figure 12 - With VLAN 20 disabled on Core-Switch-02 the gate fails with <code>Not up/up on Core-Switch-02: eth1.20 10.10.20.2/24 ... A/D PRD_VOICE</code> and <code>failed=1</code>. Core-Switch-01 still passes.</em>
</p>

The fault was removed with `delete interfaces ethernet eth1 vif 20 disable` and `commit`, and the gate passed on both switches again. This last run is not shown in a figure.

---

## 07 · 💾 Saving and the reboot test
![SAVE AND REBOOT](https://img.shields.io/badge/SAVE_AND_REBOOT-3949AB?style=for-the-badge)

VyOS keeps changes in the running configuration until they are saved, so a reboot would remove the VLANs without a save. The save has its own task with `changed_when: false`. The reason is in section 09: `save: true` inside the address task made that task report `changed` on every run.

Core-Switch-02 was rebooted to prove that the VLANs survive. Figure 13 shows the switch console before the reboot, and Figure 14 shows Ansible reading the switch after it.

<p align="center">
<img src="images/13-before-reboot-console.png" width="900"><br>
<em>Figure 13 - Core-Switch-02 console before the reboot: <code>show interfaces</code> lists <code>eth1.10</code>, <code>eth1.20</code> and <code>eth1.50</code> with 10.10.10.2, 10.10.20.2 and 10.10.50.2, then <code>reboot</code> is confirmed.</em>
</p>

<p align="center">
<img src="images/14-after-reboot-vlans-persist.png" width="900"><br>
<em>Figure 14 - After the reboot, <code>ansible-playbook show_interfaces.yaml --limit Core-Switch-02</code> shows the same three VLAN interfaces with the same addresses, all <code>u/u</code>.</em>
</p>

---

## 08 · ⚠️ Lab limits
![LAB LIMITS](https://img.shields.io/badge/LAB_LIMITS-F9A825?style=for-the-badge&labelColor=F9A825)

These are the limits seen in the lab and what was done about each one.

| Area | What was seen | Evidence | What was done |
|---|---|---|---|
| VyOS release | A rolling release. The banner says it is not an LTS version and not for production | Figure 03 | Used as a lab only |
| SSH library | `ansible-pylibssh` is not installed, so Ansible falls back to Paramiko. `apt-cache search pylibssh` found no Ubuntu package | Figure 05 | Left as is. One pink notice is printed per run |
| Deprecation notices | The collections print deprecation notices | Figure 05 | Hidden with `deprecation_warnings = False`. Figures after Figure 05 are taken with it |
| VLAN addresses | `vyos_vlan` accepted `address` but did not apply it. The cause was not confirmed | Section 09 | Addresses are set with `vyos_config` |
| Save task | `changed_when: false` would also hide a real change made by the save | Figure 09 | Accepted for a lab |
| Fault test | One fault was tested: VLAN 20 admin down (`A/D`). A link-down state (`u/D`) matches the same pattern but was not tested | Figure 12 | Not claimed |
| Reboot test | Only Core-Switch-02 was rebooted | Figures 13 and 14 | Core-Switch-01 was not tested |
| Management addresses | They come from the VMware DHCP service, so they can change | Figure 06 | The inventory is updated by hand if they change |
| Lab key | The SSH key has no passphrase | Section 02 | Fine for a lab. Use a passphrase in production |
| Device type | VyOS is a router operating system. The VLANs are sub-interfaces, not switch ports | Section 01 | No trunk ports or spanning tree are claimed |

---

## 09 · 🛠️ Troubleshooting matrix
![TROUBLESHOOTING](https://img.shields.io/badge/TROUBLESHOOTING-AD1457?style=for-the-badge)

| Symptom | Cause | Fix or check | Figure |
|---|---|---|---|
| VyOS live ISO stops at boot on VirtualBox with `Kernel panic - not syncing: Fatal exception in interrupt` | Not confirmed. Several attempts failed on this laptop and the same ISO boots on VMware | The lab was moved to VMware Workstation Pro | 15 |
| `eth0` shows `u/D` with no address, and `dhclient -v eth0` gets no offer | The VMware DHCP Service on Windows would not stay running: it `started and then stopped` | Virtual Network Editor, Change Settings, Restore Defaults, then restart the laptop. `eth0` then got a DHCP address. The two steps were not tested apart | 16 |
| WSL pings to the switches show 100% loss | WSL was in mirrored network mode. It showed the VMware VMnet8 adapter as DOWN and had no route to `192.168.233.0/24` | In `.wslconfig` set `networkingMode=nat`, run `wsl --shutdown` in Windows Command Prompt, reopen WSL | 17, then 02 |
| `ssh` says `Connection refused` | The SSH service was not enabled on the switch | `set service ssh port 22`, `commit`, `save` | - |
| Key login still asks for a password | The public key lines never reached the switch because the paste was empty | Paste the two `set` lines after `configure`, check them with `compare`, then `commit` and `save` | - |
| `Unsupported parameters ... module: register` | `register` was indented as a module option | `register` lines up with `name` and the module name | - |
| `missing required arguments: interfaces found in aggregate` | The option was typed `interface:` | The option is `interfaces:`. Check names with `ansible-doc vyos.vyos.vyos_vlan` | - |
| `Using last defined value only`, then `conflicting action statements: vyos.vyos.vyos_config, save` | Two `tasks:` keys in one play, and `save` lined up with the module name | One `tasks:` per play. `save` is a module option, so it lines up with `lines` | - |
| The VLANs exist but `show interfaces` shows no address | `vyos_vlan` accepted `address` but did not apply it. The cause was not confirmed | Addresses are set in a `vyos_config` task with `set ... vif N address` lines | 08 |
| The address task says `changed=1` on every run | `save: true` made the task report a change every time. With it commented out, both runs were `ok` and `-v` showed `"commands": []` | Saving has its own task with `changed_when: false` | 18, then 09 |
| The gate stops with `missing ), unterminated subpattern at position 0` | The pattern was typed without the leading space, the `)` after `u/u` and the `/[uAD]` | Use ` (?!u/u)[uAD]/[uAD]( \|$)` | 19 |
| The first version of this lab failed the gate on healthy interfaces | It searched the whole output for ` D `, and the legend line contains it | Check only the S/L column, as in section 06 | 11 |
| A help screen is printed instead of the playbook | `--limt` and `show-interfaces.yaml` were typed | The correct forms are `--limit` and `show_interfaces.yaml` | - |

<p align="center">
<img src="images/15-ts-kernel-panic-virtualbox.png" width="900"><br>
<em>Figure 15 - The VyOS live ISO on VirtualBox ends with <code>Kernel panic - not syncing: Fatal exception in interrupt</code>.</em>
</p>

<p align="center">
<img src="images/16-ts-vmware-dhcp-service.png" width="900"><br>
<em>Figure 16 - Windows Services: <code>The VMware DHCP Service service on Local Computer started and then stopped.</code></em>
</p>

<p align="center">
<img src="images/17-ts-wsl-mirrored-no-reply.png" width="900"><br>
<em>Figure 17 - WSL in mirrored mode: 3 packets sent and 0 received to both switches, and <code>ip route</code> lists only the Wi-Fi network <code>192.168.18.0/24</code>.</em>
</p>

<p align="center">
<img src="images/18-ts-save-always-changed.png" width="900"><br>
<em>Figure 18 - With <code>save: true</code> inside the address task, the second run still says <code>changed</code> on both switches.</em>
</p>

<p align="center">
<img src="images/19-ts-regex-typo.png" width="900"><br>
<em>Figure 19 - The gate fails on both switches because of the typed pattern: <code>missing ), unterminated subpattern at position 0</code>.</em>
</p>

---

## 10 · 📁 Config files
![CONFIGS](https://img.shields.io/badge/CONFIG_FILES-455A64?style=for-the-badge)

```
.
├── README.md
├── .gitignore
├── configs/
│   ├── ansible.cfg
│   ├── inventory.yaml
│   ├── show_interfaces.yaml
│   ├── configure_vlans.yaml
│   ├── ping_vlans.yaml
│   └── verify_interfaces.yaml
└── images/
    ├── 01-vmware-lan-segment.png          ├── 11-gate-healthy.png
    ├── 02-wsl-ping-switches.png           ├── 12-gate-catches-fault.png
    ├── 03-ssh-key-login.png               ├── 13-before-reboot-console.png
    ├── 04-ansible-versions.png            ├── 14-after-reboot-vlans-persist.png
    ├── 05-facts-both-switches.png         ├── 15-ts-kernel-panic-virtualbox.png
    ├── 06-before-interfaces.png           ├── 16-ts-vmware-dhcp-service.png
    ├── 07-vlans-created-then-ok.png       ├── 17-ts-wsl-mirrored-no-reply.png
    ├── 08-after-vlan-addresses.png        ├── 18-ts-save-always-changed.png
    ├── 09-final-run-three-tasks-ok.png    ├── 19-ts-regex-typo.png
    └── 10-ping-across-vlans.png
```

Run every Ansible command from inside `configs/`, because `ansible.cfg` is read from the current folder. This repo holds no passwords or keys. The private key stays in `~/.ssh` outside the project, `inventory.yaml` has no password, and `.gitignore` blocks key files. The files were searched for passwords and keys before publishing.

---

## 11 · 🧪 Re-run the tests
![RE-RUN](https://img.shields.io/badge/RE_RUN_THE_TESTS-4527A0?style=for-the-badge)

Each block says which window to use.

**WSL terminal.** Check the connection, then run the playbooks:

```
cd configs
ansible vyos_switches -m vyos.vyos.vyos_facts
ansible-playbook show_interfaces.yaml
ansible-playbook configure_vlans.yaml
ansible-playbook configure_vlans.yaml
ansible-playbook ping_vlans.yaml
ansible-playbook verify_interfaces.yaml
```

The first run of `configure_vlans.yaml` changes the switches. The second run must say `ok` and `changed=0`.

**Core-Switch-02 console.** Break VLAN 20, then run the gate in WSL. It must fail on Core-Switch-02:

```
configure
set interfaces ethernet eth1 vif 20 disable
commit
exit
```

**Core-Switch-02 console.** Restore VLAN 20, then run the gate in WSL again. It must pass:

```
configure
delete interfaces ethernet eth1 vif 20 disable
commit
exit
```

**Core-Switch-02 console, then WSL.** Reboot test:

```
reboot
```

```
ansible-playbook show_interfaces.yaml --limit Core-Switch-02
```

**WSL terminal, repo root.** Secrets check. It must print nothing:

```
grep -rniE "password|secret|PRIVATE KEY" configs .gitignore
```

---

## 12 · 🎓 Skills shown
![SKILLS](https://img.shields.io/badge/SKILLS_SHOWN-00695C?style=for-the-badge)

| Skill | Where it shows |
|---|---|
| Inventory design with group and host variables | Section 03 |
| Key-based SSH instead of passwords in files | Section 02 |
| Idempotent playbooks, proven by a second run | Sections 04 and 09 |
| Proving a result with a before view, an after view and a test | Sections 04, 05 and 07 |
| A verification gate tested with a deliberate fault | Section 06 |
| Reading Ansible errors and fixing the file | Section 09 |
| Reading limits honestly | Section 08 |

---

<div align="center">

![footer](https://capsule-render.vercel.app/api?type=waving&color=0:1A1B3A,100:5E4AE3&height=140&section=footer&text=Built%20and%20tested%20by%20Mlungisi&fontSize=24&fontColor=ffffff&fontAlignY=65)

</div>
