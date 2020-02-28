The `FreePBX` firewall does not allow `SCCP` traffic (port 2000/TCP) when using the setting `local trusted traffic`. To properly work around this issue, proceed like this:

1. Go to connectivity → firewall and then click on this right side menu button : ![Freepbx_Firewall_Special_Button](images/Freepbx_Firewall_Special_Button.png) 
2. A new 'Custom Services' Menu should be presented:
![Freepbx_Firewall_Custom_Services](images/Freepbx_Firewall_Custom_Services.png)
3. Select: `Services` → `Custom Services` → `Create new service`.
4. As a description add `SCCP`, use both TCP and UDP and use `2000` for the port range and click save.
5. Now make sure the `local interface` button is selected and press the green save button.
6. To verify you could double check on the CLI if your changes worked, by doing this:
```
root@asterix ~ # iptables-save|grep '2000 '
-A fpbxsvc-2d288bf3b86d4bb9 -p tcp -m tcp --dport 2000 -j ACCEPT
```
It should see at least one line with a matching port number '2000', other details might be slightly different.

If you still don't see those new rules you have to use the right menu button again and select `main` → `interfaces` and over there press the `save` button.

Reference: https://community.freepbx.org/t/adding-a-custom-port-to-the-firewall/65084