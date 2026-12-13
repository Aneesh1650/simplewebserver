# EX01 Developing a Simple Webserver
## Date:13/12/2026

## AIM:
To develop a simple webserver to serve html pages and display the list of protocols in TCP/IP Protocol Suite.

## DESIGN STEPS:
### Step 1: 
HTML content creation.

### Step 2:
Design of webserver workflow.

### Step 3:
Implementation using Python code.

### Step 4:
Import the necessary modules.

### Step 5:
Define a custom request handler.

### Step 6:
Start an HTTP server on a specific port.

### Step 7:
Run the Python script to serve web pages.

### Step 8:
Serve the HTML pages.

### Step 9:
Start the server script and check for errors.

### Step 10:
Open a browser and navigate to http://127.0.0.1:8000 (or the assigned port).

## PROGRAM:

```python
from http.server import HTTPServer, BaseHTTPRequestHandler

content = """
<!DOCTYPE html>
<html>
<head>
    <title>TCP/IP Protocol Suite</title>
    <style>
        body { font-family: Arial; text-align: center; }
        table { margin: auto; border-collapse: collapse; width: 70%; }
        th, td { border: 1px solid black; padding: 10px; }
        th { background-color: #1b365d; color: white; }
    </style>
</head>
<body>
    <h1>List of Protocols in TCP/IP Protocol Suite</h1>
    <p><b>Name:</b> ANEESH R</p>
    <p><b>Register Number:</b> 26019673</p>
    <table>
        <tr>
            <th>TCP/IP Layer</th>
            <th>Protocols</th>
        </tr>
        <tr>
            <td><b>Application Layer</b></td>
            <td>HTTP, HTTPS, FTP, TFTP, SMTP, POP3, IMAP, DNS, DHCP, Telnet, SSH, SNMP</td>
        </tr>
        <tr>
            <td><b>Transport Layer</b></td>
            <td>TCP, UDP, SCTP</td>
        </tr>
        <tr>
            <td><b>Internet Layer</b></td>
            <td>IP (IPv4, IPv6), ICMP, IGMP, ARP, RARP</td>
        </tr>
        <tr>
            <td><b>Network Access (Link) Layer</b></td>
            <td>Ethernet (IEEE 802.3), Wi-Fi (IEEE 802.11), PPP, Frame Relay, MAC</td>
        </tr>
    </table>
</body>
</html>
"""

class MyHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        print("request received")
        self.send_response(200)
        self.send_header('content-type', 'text/html; charset=utf-8')
        self.end_headers()
        self.wfile.write(content.encode())

server_address = ('', 8000)
httpd = HTTPServer(server_address, MyHandler)
print("my webserver is running...")
httpd.serve_forever()
```

## OUTPUT:
<img width="2688" height="1512" alt="FWAD exp 1" src="https://github.com/user-attachments/assets/2165e7a2-7655-4101-9205-724460a411a1" />


## RESULT:
The program for implementing simple webserver is executed successfully.
