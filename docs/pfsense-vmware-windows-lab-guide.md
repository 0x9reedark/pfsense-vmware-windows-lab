# pfSense VMware Windows Lab: Step-By-Step Procedure

## What This Lab Does

This lab teaches how to place a pfSense firewall between different small networks inside VMware.

Think of pfSense like a security guard at a building:

- The internet is outside the building.
- Your Windows computer is inside the building.
- The DMZ is a separate room for test servers.
- The firewall decides who can go where.
- The logs are the guard's notebook.

This is for your own lab only. Do not test networks, websites, or computers you do not own or do not have permission to test.

## Safety Rules

Before starting, confirm these are true:

| Question | Safe Answer |
|---|---|
| Do I own this lab? | Yes |
| Am I testing only my own VMware machines? | Yes |
| Am I avoiding real companies, public IPs, and other people's systems? | Yes |
| Will I stop if traffic goes somewhere unexpected? | Yes |

Stop immediately if:

- You are not sure a system belongs to you.
- A test reaches a real production network.
- A machine becomes unstable.
- You see sensitive data you did not expect.

## Simple Picture

```text
Internet or VMware NAT
        |
      WAN
        |
    pfSense
     /    \
   LAN    DMZ
    |      |
Windows  Test Server
Client
```

Plain meaning:

- `WAN` is the outside door.
- `LAN` is your trusted inside room.
- `DMZ` is a separate test room.
- pfSense controls movement between them.

## Example Network Plan

Use these example addresses unless you already have a different lab plan.

| Area | Purpose | Example Address |
|---|---|---|
| pfSense WAN | Outside connection | Gets address from VMware |
| pfSense LAN | Trusted Windows network | `192.168.10.1/24` |
| pfSense DMZ | Test server network | `192.168.20.1/24` |
| Windows Admin Client | Your control computer | `192.168.10.10` or DHCP |
| DMZ Test Server | Practice server | `192.168.20.10` or DHCP |

## Step 1: Prepare VMware Networks

Create three VMware networks.

| VMware Network | What It Connects To | Plain Explanation |
|---|---|---|
| NAT or Bridged | pfSense WAN | The outside door |
| Host-only VMnet2 | pfSense LAN | The trusted room |
| Host-only VMnet3 | pfSense DMZ | The test room |

High-level goal:

- WAN can reach outside if needed.
- LAN and DMZ stay inside VMware.
- LAN and DMZ should not talk freely unless pfSense allows it.

Evidence to save:

- Screenshot of VMware network settings.
- Notes showing which VMnet is WAN, LAN, and DMZ.

## Step 2: Create The pfSense Virtual Machine

Create a new VM for pfSense.

Recommended settings:

| Setting | Value |
|---|---|
| Guest OS | FreeBSD 64-bit |
| CPU | 2 vCPU |
| Memory | 2 GB minimum |
| Disk | 20 GB |
| Network Adapter 1 | WAN network |
| Network Adapter 2 | LAN network |
| Network Adapter 3 | DMZ network |

Plain explanation:

- pfSense needs one network card for each area it protects.
- More network cards means more doors the guard can watch.

Evidence to save:

- Screenshot of the pfSense VM hardware settings.

## Step 3: Install pfSense

Start the pfSense VM and install pfSense from the official ISO.

At a high level:

1. Boot from the pfSense ISO.
2. Choose the normal install option.
3. Use the default disk layout unless you have a reason to change it.
4. Reboot after installation.
5. Remove the ISO from the virtual CD/DVD drive.

Plain explanation:

- This puts the firewall operating system onto the virtual hard drive.
- After reboot, pfSense runs by itself without the installer.

Evidence to save:

- Screenshot of pfSense console after the first boot.

## Step 4: Assign pfSense Interfaces

Tell pfSense which network card is WAN, LAN, and DMZ.

Example:

| pfSense Interface | Example Device | Meaning |
|---|---|---|
| WAN | `vmx0` | Outside door |
| LAN | `vmx1` | Trusted room |
| DMZ | `vmx2` | Test room |

Plain explanation:

- If the doors are labeled wrong, traffic goes to the wrong place.
- Take your time on this step.

Evidence to save:

- Screenshot or note showing the final interface assignment.

## Step 5: Set LAN Address

Set the LAN address to:

```text
192.168.10.1/24
```

Plain explanation:

- This is pfSense's address inside the trusted room.
- Your Windows admin client will use this as its gateway.

Evidence to save:

- Screenshot of the LAN IP shown on the pfSense console.

## Step 6: Set Up A Windows Admin Client

Create or use a Windows VM on the LAN VMware network.

The Windows client should receive an address like:

```text
192.168.10.x
```

From Windows, check the network:

```powershell
ipconfig /all
ping 192.168.10.1
```

Plain explanation:

- `ipconfig /all` shows the Windows computer's address.
- `ping` checks if Windows can talk to pfSense.

Expected result:

| Test | Good Result |
|---|---|
| `ipconfig /all` | Windows has a `192.168.10.x` address |
| `ping 192.168.10.1` | pfSense replies |

Stop if:

- Windows gets the wrong network address.
- Windows cannot ping pfSense.

## Step 7: Open The pfSense Web Page

From the Windows admin client, open a browser and go to:

```text
https://192.168.10.1
```

Plain explanation:

- This is the control panel for the firewall.
- Only trusted admin systems should use it.

Recommended action:

- Change the default password.
- Keep management access on LAN only.
- Do not allow pfSense web access from WAN.

Evidence to save:

- Screenshot showing successful login.
- Note confirming the default password was changed.

## Step 8: Configure DHCP

DHCP gives lab machines an address automatically.

LAN DHCP example:

| Setting | Value |
|---|---|
| Interface | LAN |
| Range | `192.168.10.100` to `192.168.10.199` |
| Gateway | `192.168.10.1` |

DMZ DHCP example:

| Setting | Value |
|---|---|
| Interface | DMZ |
| Range | `192.168.20.100` to `192.168.20.199` |
| Gateway | `192.168.20.1` |

Plain explanation:

- DHCP is like handing out name tags.
- Each machine gets its own address so pfSense knows who is talking.

Evidence to save:

- Screenshot of DHCP settings.
- Screenshot of DHCP leases after clients connect.

## Step 9: Create Simple Firewall Rules

Start with a simple rule idea:

- LAN can go out.
- LAN admin can reach approved DMZ services.
- DMZ cannot reach LAN.
- WAN cannot reach pfSense management.

Recommended starting rules:

| Area | Rule | Plain Explanation |
|---|---|---|
| LAN | Allow LAN to internet | Trusted computers can browse and update |
| LAN | Allow admin to needed DMZ ports | Admin can manage test systems |
| DMZ | Allow DMZ to internet for updates | Test servers can patch |
| DMZ | Block DMZ to LAN | Test room cannot enter trusted room |
| WAN | Block inbound access | Outside cannot walk in |

Plain explanation:

- A firewall rule is like a permission slip.
- If there is no safe reason to allow traffic, block it.

Evidence to save:

- Screenshot of LAN firewall rules.
- Screenshot of DMZ firewall rules.
- Screenshot of WAN firewall rules.

## Step 10: Configure NAT

For a simple lab, use automatic outbound NAT.

Plain explanation:

- NAT lets inside machines share the outside connection.
- It is like everyone leaving the building through one front desk.

Expected result:

| Machine | Expected Internet Access |
|---|---|
| LAN Windows client | Yes, if LAN egress is allowed |
| DMZ test server | Yes, if DMZ egress is allowed |
| Outside to LAN | No |
| Outside to DMZ | No, unless you intentionally create a lab-only port forward |

Evidence to save:

- Screenshot of outbound NAT mode.
- Firewall log showing allowed outbound traffic.

## Step 11: Test LAN Access

From the Windows LAN client:

```powershell
ping 192.168.10.1
nslookup pfsense.org
Test-NetConnection 192.168.20.10 -Port 80
```

Plain explanation:

- First test the firewall.
- Then test DNS.
- Then test whether an approved DMZ service is reachable.

Expected result:

| Test | Good Result |
|---|---|
| Ping pfSense LAN | Works |
| DNS lookup | Works |
| Connect to approved DMZ service | Works only if allowed by rule |

Evidence to save:

- Command output.
- Matching pfSense firewall log entries.

## Step 12: Test DMZ Isolation

From the DMZ test server, try to reach the LAN client.

Use safe checks only, such as:

```powershell
ping 192.168.10.10
Test-NetConnection 192.168.10.10 -Port 445
Test-NetConnection 192.168.10.10 -Port 3389
```

Plain explanation:

- This checks whether the test room can enter the trusted room.
- In a safe design, DMZ to LAN should be blocked unless there is a very specific approved reason.

Expected result:

| Test | Good Result |
|---|---|
| DMZ to LAN ping | Blocked unless specifically allowed |
| DMZ to LAN file sharing port | Blocked |
| DMZ to LAN remote desktop port | Blocked |

Stop if:

- DMZ can freely reach LAN.
- You find a broad rule like `DMZ net` to `LAN net` allow any.

Evidence to save:

- Windows command output.
- pfSense block logs.

## Step 13: Check pfSense Logs

Open the firewall logs in pfSense.

Look for:

| Log Type | What It Means |
|---|---|
| Green/allowed traffic | A rule let the traffic pass |
| Red/blocked traffic | A rule stopped the traffic |
| Source address | Who started the connection |
| Destination address | Where it tried to go |
| Port | What service it tried to use |

Plain explanation:

- Logs tell the story of what happened.
- A good lab test has both the command output and the matching firewall log.

Evidence to save:

- Screenshot of allowed LAN traffic.
- Screenshot of blocked DMZ-to-LAN traffic.

## Step 14: Take A Packet Capture

Use pfSense packet capture only inside your lab.

Capture simple evidence:

| Interface | Example Use |
|---|---|
| LAN | Watch Windows client traffic |
| DMZ | Watch test server traffic |
| WAN | Confirm outbound traffic leaves through WAN |

Plain explanation:

- A packet capture is like a traffic camera.
- It helps prove which path the traffic used.

Evidence to save:

- Capture file or screenshot.
- Short note explaining what the capture proves.

## Step 15: Harden The Lab

Apply these basic protections:

| Control | What To Do | Why It Matters |
|---|---|---|
| Password | Change defaults | Stops easy misuse |
| Admin access | LAN only | Keeps management private |
| Updates | Patch pfSense | Fixes known issues |
| Backups | Export config after big changes | Helps recovery |
| Rule comments | Explain every allow rule | Helps future review |
| Logging | Log important blocks | Helps investigation |
| Snapshots | Snapshot clean states | Helps rollback |

Plain explanation:

- Hardening means making the lab harder to break by accident or misuse.
- Good notes matter because firewall rules can become confusing later.

## Step 16: Record Your Results

Use this simple change log.

| Date | Change | Why | Test Result |
|---|---|---|---|
| YYYY-MM-DD | Added DMZ block to LAN | Stop test servers reaching trusted clients | Blocked in firewall logs |

Use this simple finding format.

| Field | Example |
|---|---|
| Finding | DMZ could reach LAN |
| Risk | Test server could attack trusted client |
| Severity | High |
| Evidence | Screenshot of allowed DMZ-to-LAN traffic |
| Fix | Add DMZ-to-LAN block rule above broad allow rules |
| Retest | Confirm DMZ-to-LAN is blocked |
| Owner | Lab owner |

## Final Success Checklist

You are done when:

| Check | Done |
|---|---|
| pfSense has WAN, LAN, and DMZ interfaces |  |
| Windows LAN client can reach pfSense |  |
| pfSense web UI works from LAN |  |
| Default password is changed |  |
| LAN can reach approved services |  |
| DMZ cannot freely reach LAN |  |
| WAN cannot reach pfSense management |  |
| Firewall logs show allowed and blocked traffic |  |
| Evidence screenshots and notes are saved |  |

## Simple Rule To Remember

Allow only what the lab needs. Block everything else. Save evidence so another person can understand what you tested and what happened.
