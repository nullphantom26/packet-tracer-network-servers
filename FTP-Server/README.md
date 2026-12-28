[← Network servers](../README.md) · [Previous practical · HTTP and HTTPS](../HTTP-HTTPS-Server/) · [Sample file](phantom.txt)

# FTP server · One file, two permission levels

**Why does the same account receive both a successful login and a permission error?** Upload a text file from PC0, download it on PC1 and try to write it back. Compare the server replies with the permissions assigned to each account.

## Build the LAN

### 01 · Connect the devices

![Server-PT and two PCs connected to a 2950-24 switch](images/01-topology.webp)

**Connections → Copper Straight-Through.** In a new Packet Tracer project, connect FastEthernet0 on each device to Switch0. Use **Desktop → IP Configuration → Static** with this example plan.

| Device | Switch port | IPv4 address |
|---|---|---|
| FTP SERVER | Fa0/1 | 192.168.10.2 |
| PC0 | Fa0/2 | 192.168.10.10 |
| PC1 | Fa0/3 | 192.168.10.11 |

Use mask `255.255.255.0` on all devices. Leave gateway and DNS blank for this single-LAN exercise. The FTP server uses the address that belonged to DNS in the previous project. Start with a separate file to avoid duplicate addresses.

### 02 · Enable FTP

![FTP service enabled with two accounts and passwords hidden](images/02-ftp-service.webp)

**FTP SERVER → Services → FTP → On.** Use two different disposable lab passwords. The screenshots hide the password fields. The next two steps recreate the accounts in the table.

### 03 · Configure the administrator

![Admin has Write, Read, Delete, Rename and List selected](images/03-admin.webp)

**User Setup → admin.** Enter a password, select all five permissions and click **Add**. For an existing account, select its row and use **Save**. Confirm the permission code is `RWDNL`.

### 04 · Configure a read-only student

![Student has only Read and List selected](images/04-student.webp)

**User Setup → student.** Select only **Read** and **List**, then add or save the account. Confirm `RL`. The student can list and retrieve files. Write, Delete and Rename remain unchecked.

## Transfer a file

### 05 · Sign in from PC0

![PC0 receives the FTP welcome message and logs in as admin](images/05-login.webp)

**PC0 → Desktop → Command Prompt**

```text
ftp 192.168.10.2
```

Enter `admin` and its lab password when prompted. The server greets the client with 220, asks for a password with 331 and confirms login with 230.

### 06 · List the remote directory

![Remote directory listing from the FTP server](images/06-directory.webp)

**At the FTP prompt on PC0**

```text
dir
```

This lists the server’s files. Keep the session open while creating the local file.

### 07 · Create the file on PC0

![PC0 Text Editor showing the three lines of phantom.txt](images/07-text-file.webp)

**PC0 → Desktop → Text Editor → File → Save As.** Copy the [sample text](phantom.txt) below and save it as `phantom.txt` on the simulated PC.

```text
NullPhantom FTP Server
File Transfer Practical
Created by Ayush Jakhmola
```

### 08 · Upload as admin

![PC0 completes the upload and requests a new directory listing](images/08-upload.webp)

**PC0 → Command Prompt → FTP prompt**

```text
put phantom.txt
dir
```

Look for the transfer completion message and find the filename in the listing. If the session closed, sign in as admin again first.

### 09 · Download as student

![PC1 signs in as student and retrieves phantom.txt](images/09-download.webp)

**PC1 → Desktop → Command Prompt**

```text
ftp 192.168.10.2
```

Sign in as `student`. At the FTP prompt run:

```text
get phantom.txt
```

The capture shows a 72-byte download, matching the upload. Keep the same session open for the write test.

### 10 · Test the write restriction

![Student receives FTP reply 550 after attempting to upload the downloaded file](images/10-permission-denied.webp)

**At the FTP prompt on PC1**

```text
put phantom.txt
```

The server returns **550 — permission denied**. The successful download shows that authentication worked. The student account lacks Write permission, so this refusal is the expected result.

### 11 · Verify the local copy

![PC1 exits FTP and lists the downloaded file in its local directory](images/11-local-copy.webp)

**On PC1**, type the second command after the local prompt returns.

```text
quit
dir
```

Compare this listing with step 06. After the 221 response, the FTP session is closed and `dir` lists PC1’s own files. Open the downloaded file in Text Editor and compare all three lines with step 07.

## Inspect the connection

### 12 · Identify the FTP control channel

![Switch0 forwards a TCP acknowledgement from PC1 port 1027 to FTP server port 21](images/12-control-port.webp)

**Simulation → Edit Filters → TCP and FTP.** Start a fresh session on PC1 with `ftp 192.168.10.2`. Use **Capture/Forward** and open **Switch0 → Outbound PDU Details → TCP**.

The captured ACK travels from `192.168.10.11:1027` to `192.168.10.2:21`. The client port can vary. Port 21 carries the FTP control conversation. Passive FTP uses a separate data connection for the file contents. This screenshot identifies the control channel only.

### 13 · Repeat the download

![A new student session on PC1 successfully retrieves the file again](images/13-retest.webp)

**Return to Realtime**, finish signing in as `student` and run:

```text
get phantom.txt
quit
```

The second download confirms that the rejected write did not prevent later reads. Save the project as `FTP-Server.pkt`.

| Check | Captured result |
|---|---|
| Admin upload | Completed |
| Student download | Completed |
| Student upload | Denied with 550 |
| Local file after logout | Present on PC1 |
| Student download after reconnecting | Completed |

**Troubleshooting.** If login fails, check the service and account first. If login succeeds but a transfer fails, check the filename, the directory on the sending device and the permission needed for that direction.
