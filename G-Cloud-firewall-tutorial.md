# This is a short tutorial for setting up a firewall rule on G Cloud.
In order to display a web app on the localhost of a G Cloud instance, you need to add a firewall rule. Please follow the steps below to add a rule.

1. In the Google Cloud Platform, go to the search bar and type “firewall rules”.
2. Select Firewall rules, VPC network.

![alt text](https://github.com/DGMcKenney/photos/blob/master/firewallRulesTutorial/firewallRulesSearch.PNG "Firewall Rules search")

3. Click “CREATE FIREWALL RULE” (at the top in blue).

![alt text](https://github.com/DGMcKenney/photos/blob/master/firewallRulesTutorial/createFirewallRule.PNG "CREATE FIREWALL RULE")

4. Fill in the following:
   - **Name**: firewall-3000 [note: you can use the number of whatever localhost domain you need; different MERN application tutorials will use different numbers. If you followed our group’s tutorial 3000 will be correct.]
   - **Description**: [leave blank]
   - **Logs**: Off
   - **Network**: default
   - **Priority**: 1000
   - **Direction of traffic**: Ingress
   - **Action on match**: Allow
   - **Targets**: All instances in the network
   - **Source filter**: IP ranges
   - **Source IP ranges**: 0.0.0.0/0
   - **Second source filter**: None
   - **Protocols and ports**: Specified protocols and ports
   - **tcp**: 3000 [or whatever number you need]
   - **udp**: [leave blank]
   - **Other protocols**: [leave blank]

![alt text](https://github.com/DGMcKenney/photos/blob/master/firewallRulesTutorial/firewallRules1.PNG "Firewall Rules 1")
![alt text](https://github.com/DGMcKenney/photos/blob/master/firewallRulesTutorial/firewallRules2.PNG "Firewall Rules 2")

5. Click “CREATE”.
6. Voila! You’re done. You should be able to see the page by clicking on the “External IP” of your instance. This will display a page with an address similar to “https://35.230.27.52”. You will want to get rid of the “s” and add “:3000” (or whatever localhost domain you need). Then it should look similar to “http://35.230.27.52:3000”.