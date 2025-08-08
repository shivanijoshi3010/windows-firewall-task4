# Task 4: Setup and Use a Firewall on Windows

## Objective
Block and allow traffic using Windows Defender Firewall.

## Steps
1. Open Windows Firewall (`wf.msc`).
2. Go to **Inbound Rules** → **New Rule**.
3. Select **Port**, TCP, enter `23`, choose **Block the connection**.
4. Test with `telnet localhost 23` (should fail).
5. Delete the rule to restore settings.

## Screenshots
- **Rule Created** ![firewall_rule_created](firewall_rule_created.png)
- **Telnet Block Test** ![telnet_block_test](telnet_block_test.png)
- **Rule Removed** ![firewall_rule_removed](firewall_rule_removed.png)

## Summary
A firewall filters traffic based on rules. Blocking port 23 stops Telnet connections, improving security.

