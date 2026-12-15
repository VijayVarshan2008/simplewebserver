# EX01 Developing a Simple Webserver
## Date: 10/12/2026

## AIM:
To develop a simple webserver to serve html pages and display the Windows Specifications of your Laptop.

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
```html
<!DOCTYPE html>
<html>
<head>
    <title>TCP/IP Protocol Suite</title>
</head>
<body bgcolor="lightyellow">

<center>
    <h2>TCP/IP Protocol Suite</h2>
    <h3>List of Protocols</h3>

    <table border="1" cellpadding="5" cellspacing="0" width="50%">
        <tr bgcolor="lightblue">
            <th>S.No</th>
            <th>Layer</th>
            <th>Protocol</th>
        </tr>

        <tr>
            <td rowspan="7">1</td>
            <td rowspan="7">Application Layer</td>
            <td>HTTP</td>
        </tr>
        <tr><td>HTTPS</td></tr>
        <tr><td>FTP</td></tr>
        <tr><td>SMTP</td></tr>
        <tr><td>DNS</td></tr>
        <tr><td>DHCP</td></tr>
        <tr><td>Telnet</td></tr>

        <tr>
            <td rowspan="2">2</td>
            <td rowspan="2">Transport Layer</td>
            <td>TCP</td>
        </tr>
        <tr><td>UDP</td></tr>

        <tr>
            <td rowspan="4">3</td>
            <td rowspan="4">Internet Layer</td>
            <td>IP</td>
        </tr>
        <tr><td>ICMP</td></tr>
        <tr><td>ARP</td></tr>
        <tr><td>IGMP</td></tr>

        <tr>
            <td rowspan="3">4</td>
            <td rowspan="3">Network Access Layer</td>
            <td>Ethernet</td>
        </tr>
        <tr><td>Wi-Fi</td></tr>
        <tr><td>PPP</td></tr>
    </table>

    <p><b>Created using HTML</b></p>
</center>

</body>
</html>
```


## OUTPUT:
<img width="1917" height="867" alt="image" src="https://github.com/user-attachments/assets/1ad292b5-43ad-419e-ae82-1ac3ab14debf" />



## RESULT:
The program for implementing simple webserver is executed successfully.
