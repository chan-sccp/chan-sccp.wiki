I've described this issue on the FreePBX forum as well: https://community.freepbx.org/t/adding-a-custom-port-to-the-firewall/65084

The `FreePBX` firewall does not allow `SCCP` traffic (port 2000, UDP and TCP) when using the setting `local trusted traffic`. To properly work around this issue, proceed like this:

Go to connectivity → firewall and then click on the right side menu button
![](https://user-images.githubusercontent.com/2285225/75585019-73461b00-5a71-11ea-8be3-fa93d7412bb9.png)
and select: `Services` → `Custom Services` → `Create new service`.
As a description add `SCCP`, use both TCP and UDP and use `2000` for the port range and click save.

![](https://user-images.githubusercontent.com/2285225/75585357-30387780-5a72-11ea-8162-68c2badcfb9d.png)

Now make sure the `local interface` button is selected and press the green save button. After that you could double check on the CLI if your changes worked like this:

```
root@asterix ~ # iptables-save|grep '2000 '
-A fpbxsvc-2d288bf3b86d4bb9 -p tcp -m tcp --dport 2000 -j ACCEPT
-A fpbxsvc-2d288bf3b86d4bb9 -p udp -m udp --dport 2000 -j ACCEPT
```
If you still don't see those new rules you have to use the right menu button again and select `main` → `interfaces` and over there press the `save` button.