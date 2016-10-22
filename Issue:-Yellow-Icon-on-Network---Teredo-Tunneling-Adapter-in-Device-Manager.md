**Issue:** Teredo Tunneling Adapter does not start

**Solution:**
 1. Go to **Start > Regedit > HKEY_LOCAL_MACHINE > SYSTEM > CurrentControlSet > services > TCPIP6 > Parameters**
 2. Right Click on **DisableComponent > Modify**
 3. Apply **0** to **Value data**
 4. Click **OK**
 5. Restart Computer 

**Teredo Tunneling Adapter:** a transition technology that gives full IPv6 connectivity for IPv6-capable hosts which are on the IPv4 Internet but which have no direct native connection to an IPv6 network.

