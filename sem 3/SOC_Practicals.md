# Security Operations Center Practicals

## Index

| Practical | Topics |
| --- | --- |
| 1 | [Encrypted ZIP](#1a-encrypted-zip) · [OpenSSL encryption](#1b-openssl-encryption) · [SHA-256](#1c-sha-256-verification) |
| 2 | [Telnet and SSH](#2a-telnet-and-ssh-in-wireshark) · [Windows investigation](#2b-windows-host-investigation) · [Static file analysis](#2c-static-analysis-of-a-suspicious-file) |
| 3 | [Snort and firewall rules](#3a-snort-and-firewall-rules) · [PCAP file recovery](#3b-recover-a-file-from-a-pcap) · [DNS analysis](#3c-dns-analysis) |
| 4 | [HTTP and HTTPS](#4a-http-and-https-in-wireshark) · [Windows internals](#4b-windows-processes-threads-handles-and-registry) |
| 5 | [MySQL traffic review](#5-mysql-packet-capture-review) |
| 6 | [Linux syslog server](#6-configure-a-linux-syslog-server) |
| 7 | [Linux syslog client](#7-forward-and-verify-linux-syslog-messages) |
| 8 | [Splunk on Linux](#8-install-and-run-splunk-on-linux) |

Use training captures or traffic from your own isolated lab. Save the result requested at the end of each exercise. In GitHub’s rendered view, use the copy icon at the top right of a code block.

## 1. Encryption and integrity

### 1A. Encrypted ZIP

Create a text file, encrypt it with a password, and restore it. Requires the zip and unzip utilities on Linux.

```bash
printf '%s\n' 'This is a sample file.' > message.txt
zip -e lab.zip message.txt
mkdir -p restored
unzip -o lab.zip -d restored
cmp message.txt restored/message.txt && echo 'Files match'
```

Enter the passphrase when zip and unzip prompt for it. **Check.** Files match. A weak passphrase makes an archive vulnerable to offline guessing. Treat this as a compatibility exercise because the traditional ZIP encryption used by zip -e is weak.

### 1B. OpenSSL encryption

Practice key generation, passphrase-based encryption and decryption with OpenSSL. The sample uses AES and PBKDF2 in place of the journal’s legacy 3DES example. The random file acts as the lab passphrase and should stay private. This exercise demonstrates confidentiality. Use the next exercise to compare file digests. [OpenSSL enc documentation](https://docs.openssl.org/master/man1/openssl-enc/)

```bash
umask 077
printf '%s\n' 'Sample for the OpenSSL lab.' > plaintext.txt
openssl rand -hex 32 > lab.pass
openssl enc -aes-256-cbc -salt -pbkdf2 -in plaintext.txt -out ciphertext.bin -pass file:lab.pass
openssl enc -d -aes-256-cbc -pbkdf2 -in ciphertext.bin -out recovered.txt -pass file:lab.pass
cmp plaintext.txt recovered.txt && echo 'Decryption verified'
```

**Check.** Decryption verified appears after the comparison.

### 1C. SHA-256 verification

Compare the digests of two files that differ by one character. Save a reference digest and verify the original file against it.

```bash
printf '%s\n' 'version A' > original.txt
printf '%s\n' 'version B' > changed.txt
openssl dgst -sha256 original.txt changed.txt
sha256sum original.txt > original.sha256
sha256sum -c original.sha256
```

**Check.** The two digests differ and verification prints original.txt: OK.

## 2. Network and file investigations

### 2A. Telnet and SSH in Wireshark

1. Open an instructor-provided Telnet capture containing dummy traffic and an SSH capture. If collecting SSH traffic yourself, start Wireshark on the active interface, connect to your lab SSH server, run a harmless command, and stop and save the capture. Use tcp.port == 22 as a fallback filter when SSH is not automatically decoded.
2. Apply telnet or tcp.port == 23 to the Telnet capture. Select an application packet and choose **Analyze → Follow → TCP Stream**. Locate a harmless sample command or response.
3. Apply ssh to the SSH capture. Look for the visible protocol banner and key exchange, then compare the encrypted session packets with the readable Telnet payload.

**Check.** Record one readable Telnet payload and the point after which the SSH session payload is encrypted. [Wireshark Follow Stream guide](https://www.wireshark.org/docs/wsug_html_chunked/ChAdvFollowStreamSection.html)

### 2B. Windows host investigation

1. Open a training incident PCAP. To establish a baseline, capture ordinary traffic from your lab Windows VM on its active Ethernet or Wi-Fi interface and save the capture separately.
2. Open **Statistics → Conversations** and review endpoints, packet counts and volume. To narrow the view, use ip.addr with the lab host address, or filter for dns and http.request individually.
3. Inspect packet timestamps, destinations, DNS queries and request details. Compare with the baseline and record why any connection or traffic pattern looks unusual.
4. Use **File → Export Specified Packets** to save relevant packets for your notes.

**Check.** Record the timestamp, source, destination and packet number of one finding. An unusual connection alone is insufficient evidence of compromise.

### 2C. Static analysis of a suspicious file

Use a designated training file in a Linux VM. Collect the file type, hash, printable strings and hex header without executing it.

```bash
file ./training-sample.bin
sha256sum ./training-sample.bin
strings -n 8 ./training-sample.bin | head -n 40
od -Ax -tx1z -N 128 ./training-sample.bin
```

Record the SHA-256 as the file identifier. If permitted, search for the hash in a reputation service and record the result. Compare any readable text or header bytes with the file type.

**Check.** Produce a short triage record containing the hash, identified file type and one observation from the strings or hex view.

## 3. Detection and packet analysis

### 3A. Snort and firewall rules

Use Snort 3 and a training capture containing IPv4 ICMP echo traffic. Install Snort using the instructions for your distribution, then run snort -V to confirm version 3. Set the Bash variables below to your configuration file and capture path. [Snort 3 alert logging](https://docs.snort.org/start/alert_logging)

Save this local rule as local.rules.

```text
alert icmp any any -> any any (msg:"LAB ICMP echo request"; itype:8; sid:1000001; rev:1;)
```

Validate the configuration, then inspect the saved capture.

```bash
SNORT_CONF=/usr/local/etc/snort/snort.lua
PCAP=./lab-icmp.pcap
snort -V
snort -T -c "$SNORT_CONF" -R local.rules
snort -q -c "$SNORT_CONF" -R local.rules -r "$PCAP" -A alert_fast
```

For live monitoring in the lab, choose the interface with ip -br link and replace -r "$PCAP" with -i INTERFACE. Run with the capture privileges required by your installation. Use the packet details in the capture to compare traffic before and after applying a firewall rule.

To see packet details without running the detection rule, run the packet dumper against the same capture. The second command writes a PCAP log for later review. [Snort 3 configuration and logging](https://github.com/snort3/snort3/blob/master/lua/snort.lua)

```bash
snort -q -r "$PCAP" -L dump -d -e
mkdir -p snort-logs
snort -q -r "$PCAP" -L pcap -l snort-logs
```

If UFW is already active, add a temporary inbound rule for a web service running on your lab host. Use the test client’s IP. TCP port 8000 must already be listening on the target and reachable from the client for this comparison. Check the connection from the client before and after applying the rule.

```bash
LAB_CLIENT_IP=192.168.56.20
sudo ufw status numbered
sudo ufw insert 1 deny from "$LAB_CLIENT_IP" to any port 8000 proto tcp
sudo ufw status numbered
```

After the check, remove the same rule.

```bash
sudo ufw delete deny from "$LAB_CLIENT_IP" to any port 8000 proto tcp
sudo ufw status numbered
```

On a host managed directly with iptables, use the equivalent rule in place of the UFW steps. Run the insert and delete blocks separately so you can test the rule between them.

```bash
LAB_CLIENT_IP=192.168.56.20
sudo iptables -I INPUT 1 -s "$LAB_CLIENT_IP" -p tcp --dport 8000 -j DROP
sudo iptables -L INPUT -n -v
```

```bash
sudo iptables -D INPUT -s "$LAB_CLIENT_IP" -p tcp --dport 8000 -j DROP
```

**Check.** Record Snort’s ICMP alert with SID 1000001 and the difference in client connectivity before and after the firewall rule.

### 3B. Recover a file from a PCAP

1. Open an instructor-provided PCAP with a complete HTTP download and filter on http.
2. Choose **File → Export Objects → HTTP**. Select the relevant object and save it with a lab filename. If you cannot find it, confirm the capture includes the full transfer and that Wireshark recognized it as HTTP.
3. Inspect the saved object as data. If you know the reference hash, compare it with the calculated hash.

```bash
file ./recovered.bin
sha256sum ./recovered.bin
strings -n 8 ./recovered.bin | head -n 20
```

**Check.** Record the object name from Wireshark, its size and its SHA-256. [Wireshark exporting data](https://www.wireshark.org/docs/wsug_html_chunked/ChIOExportSection.html)

### 3C. DNS analysis

1. Start Wireshark on the active interface and apply the dns display filter.
2. Generate a lookup from the same lab machine.

```bash
nslookup example.com
```

3. Stop the capture. Match the query and response using the transaction ID. Record the query name, record type, response code and returned answer, if present.
4. Try these filters one at a time.

```text
dns.qry.name == "example.com"
```

```text
dns.flags.response == 1
```

5. Check **Statistics → Conversations** and review the volume, destinations and query patterns. Save relevant packets with **File → Export Specified Packets**. If there are no matching packets, check the selected interface and whether your resolver is local or uses encrypted DNS.

**Check.** Identify a query-response pair and record its response code.

## 4. Web traffic and Windows internals

### 4A. HTTP and HTTPS in Wireshark

1. Start capturing on the interface facing your lab web server, or open a training capture that contains both protocols.
2. Request a harmless page over HTTP and HTTPS. Apply http.request and inspect the HTTP method, path and Host header. To inspect the content, select the relevant HTTP packet and choose **Analyze → Follow → TCP Stream**.
3. Apply tls to inspect the HTTPS handshake and encrypted records. If your browser uses HTTP/3, inspect quic traffic or use a TCP-based HTTPS client for the comparison.
4. Export a few relevant packets using **File → Export Specified Packets**.

**Check.** List what you could read in the HTTP request and what remained visible around the HTTPS connection, such as endpoints and packet timing. [Wireshark Follow Stream guide](https://www.wireshark.org/docs/wsug_html_chunked/ChAdvFollowStreamSection.html)

### 4B. Windows processes, threads, handles and registry

1. Open **Task Manager → Details**. Record a process name, PID and CPU or memory usage.
2. Open **Sysinternals Process Explorer**. Select the same process and use **Properties → Threads** to inspect a thread. Select **View → Show Lower Pane**, then **View → Lower Pane View → Handles**.
3. To compare the command-line view, open an elevated terminal if required by the utility. Replace 1234 with the observed PID.

```powershell
.\handle.exe -p 1234
```

4. Open regedit and inspect HKEY_CURRENT_USER\Software and HKEY_LOCAL_MACHINE\SOFTWARE. Then inspect HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Session Manager and record one value name and type. Keep the exercise read-only.

**Check.** Record the PID, one thread or handle, and one registry value. [Sysinternals Process Explorer](https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer) · [Handle](https://learn.microsoft.com/en-us/sysinternals/downloads/handle)

## 5. MySQL packet capture review

1. Open a MySQL training capture in Wireshark. Filter on mysql or tcp.port == 3306. Confirm the server address and identify the connection setup.
2. Compare an unencrypted training connection with one that uses TLS. Record whether query text is readable and whether a TLS handshake follows MySQL’s initial negotiation. What is visible during authentication depends on the authentication plugin and connection settings.
3. Document any exposure. For mitigation, enable require_secure_transport on the server, use VERIFY_IDENTITY with a trusted CA on MySQL clients, restrict network access and rotate credentials if exposure is suspected.

**Check.** Record the packets supporting your encryption finding and one mitigation. [MySQL encrypted connections](https://dev.mysql.com/doc/refman/8.4/en/using-encrypted-connections.html)

## 6. Configure a Linux syslog server

Use two Ubuntu or Kali VMs on an isolated network. Use one as the receiver and the other as the client. Record each VM’s address with ip -br address. The examples use 192.168.56.10 for the server and 192.168.56.20 for the client. Substitute your addresses. Confirm that the VMs can reach each other.

### Install and configure the receiver

On the server, install rsyslog and open a new configuration file. Check /etc/rsyslog.conf includes /etc/rsyslog.d/*.conf. If the imtcp module or TCP listener already exists, reuse the existing definition and bind it to the remote ruleset below.

```bash
sudo apt update
sudo apt install -y rsyslog
sudo nano /etc/rsyslog.d/20-remote.conf
```

Paste this configuration to place incoming messages in a dedicated file.

```text
module(load="imtcp")

ruleset(name="remote_logs") {
    action(type="omfile" file="/var/log/remote-syslog.log")
}

input(type="imtcp" port="514" ruleset="remote_logs")
```

Save the file. Validate the configuration before restarting, then check TCP port 514.

```bash
sudo rsyslogd -N1 &&
    sudo systemctl enable rsyslog &&
    sudo systemctl restart rsyslog &&
    sudo systemctl status --no-pager rsyslog
sudo ss -ltn '( sport = :514 )'
```

If an active UFW firewall blocks the port, allow the client’s address only.

```bash
CLIENT_IP=192.168.56.20
sudo ufw allow from "$CLIENT_IP" to any port 514 proto tcp
```

**Check.** The service is active and TCP 514 is listening. Continue to Practical 7 to confirm receipt. The remote log file will appear after the first message arrives. Use TLS for traffic across untrusted networks. [rsyslog remote server guide](https://docs.rsyslog.com/doc/getting_started/beginner_tutorials/06-remote-server.html) · [TCP input reference](https://docs.rsyslog.com/doc/configuration/modules/imtcp.html)

### Optional UDP listener and log rotation

To compare transports in the isolated lab, add these lines to the receiver configuration. Validate and restart rsyslog as above. Check UDP 514 with sudo ss -lun and, if a firewall is active, allow UDP 514 from the client address only.

```text
module(load="imudp")
input(type="imudp" port="514" ruleset="remote_logs")
```

On the client, set protocol to udp and remove the queue.type line for the UDP trial. Validate and restart the client before repeating the test. Use one forwarding configuration at a time to avoid duplicate messages. [rsyslog TCP and UDP forwarding](https://docs.rsyslog.com/doc/getting_started/forwarding_logs.html)

If keeping the receiver in use, install logrotate if needed and save this example as /etc/logrotate.d/remote-syslog.

```text
/var/log/remote-syslog.log {
    weekly
    rotate 4
    compress
    delaycompress
    missingok
    notifempty
    postrotate
        /usr/bin/systemctl kill --kill-who=main -s HUP rsyslog.service
    endscript
}
```

Preview the configuration with sudo logrotate -d /etc/logrotate.d/remote-syslog.

## 7. Forward and verify Linux syslog messages

### Configure the client

On the second VM, install rsyslog and create the forwarding configuration. Replace the sample IP in the configuration with the server IP from Practical 6.

```bash
sudo apt update
sudo apt install -y rsyslog
sudo nano /etc/rsyslog.d/60-forward.conf
```

```text
action(type="omfwd"
       target="192.168.56.10"
       port="514"
       protocol="tcp"
       queue.type="linkedList")
```

Validate and restart the client service. Send a uniquely identifiable message through the client’s local logging service.

```bash
sudo rsyslogd -N1 &&
    sudo systemctl enable rsyslog &&
    sudo systemctl restart rsyslog &&
    logger -t soc-lab "forwarding-check from $(hostname) at $(date -Is)"
```

### Verify on the server

```bash
sudo grep -F 'forwarding-check' /var/log/remote-syslog.log
```

**Check.** The new line contains the client’s hostname and test message. If it does not appear, check service logs with sudo journalctl -u rsyslog -n 30 on both VMs, confirm the destination IP and port, and review the receiver’s firewall. A message submitted through the client’s local logger tests the forwarding configuration end to end. [rsyslog forwarding guide](https://docs.rsyslog.com/doc/getting_started/forwarding_logs.html)

## 8. Install and run Splunk on Linux

### Install and start as a service user

Download the Splunk Enterprise Linux tarball that matches the VM’s architecture. Verify its checksum if the download page provides one. In the block below, set ARCHIVE to the exact downloaded file path. For a fresh lab installation, confirm /opt/splunk is available before extracting. [Splunk Linux installation guide](https://help.splunk.com/en/splunk-enterprise/get-started/install-and-upgrade/10.6/install-splunk-enterprise-on-linux-or-macos/install-on-linux)

```bash
ARCHIVE="$HOME/Downloads/REPLACE_WITH_DOWNLOADED_FILENAME.tgz"
if ! id splunk >/dev/null 2>&1; then
    sudo useradd --system --home-dir /opt/splunk --shell /usr/sbin/nologin splunk
fi
test -f "$ARCHIVE" && test ! -e /opt/splunk &&
    sudo tar -xzf "$ARCHIVE" -C /opt &&
    sudo chown -R splunk:splunk /opt/splunk &&
    sudo -u splunk -H /opt/splunk/bin/splunk start
```

Review the license and create the Splunk administrator account at the prompts. Open http://localhost:8000 in the VM browser and sign in. Check the service from the terminal. [Splunk non-root service user](https://help.splunk.com/en/splunk-enterprise/get-started/install-and-upgrade/9.1/install-splunk-enterprise-on-linux-or-macos/run-splunk-enterprise-as-a-different-or-non-root-user)

```bash
sudo -u splunk -H /opt/splunk/bin/splunk status
```

### Import and search a sample CSV

Create the file on the machine running the browser, or use the lab CSV provided by your instructor.

```bash
cat > soc_lab.csv <<'CSV'
event_type,source_ip,destination_ip,protocol
dns_lookup,192.0.2.10,192.0.2.53,UDP
web_request,192.0.2.20,192.0.2.80,TCP
CSV
```

1. In Splunk Web, select **Add Data → Upload** and choose soc_lab.csv.
2. Select the csv source type. Confirm the columns in the preview and proceed to **Input Settings**. Use index main for this example.
3. Review and submit the upload, then click **Start Searching**. Select **All time** if you have an empty result from the time picker, and run the search below. [Splunk file input and preview](https://help.splunk.com/en/splunk-enterprise/get-started/get-data-in/10.6/get-data-from-files-and-directories/monitor-files-and-directories-in-splunk-enterprise-with-splunk-web)

```spl
index=main source="soc_lab.csv" sourcetype=csv
| stats count by event_type
```

**Check.** For one upload of the sample file, the search shows one dns_lookup and one web_request.

### Optional startup at boot

With systemd, stop the manual instance and register the service for the splunk user. The unit name below is the default. [Splunk systemd setup](https://help.splunk.com/en/splunk-enterprise/administer/admin-manual/9.3/start-splunk-enterprise-and-perform-initial-tasks/run-splunk-enterprise-as-a-systemd-service)

```bash
sudo -u splunk -H /opt/splunk/bin/splunk stop &&
    sudo /opt/splunk/bin/splunk enable boot-start -systemd-managed 1 -user splunk &&
    sudo systemctl start Splunkd.service
sudo systemctl status --no-pager Splunkd.service
```
