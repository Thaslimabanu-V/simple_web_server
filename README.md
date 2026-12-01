# EX01 Developing a Simple Webserver

# Date:01.12.26
# AIM:
To develop a simple webserver to serve html pages and display the configuration details of laptop.

# DESIGN STEPS:
## Step 1:
HTML content creation.

## Step 2:
Design of webserver workflow.

## Step 3:
Implementation using Python code.

## Step 4:
Serving the HTML pages.

## Step 5:
Testing the webserver.

# PROGRAM:

```
from http.server import HTTPServer, BaseHTTPRequestHandler

content = '''
<html>
<head>
    <title>Vehicle Service Bill</title>
</head>
<body>
    <h2 align="center">Vehicle Service Bill</h2>

    <p>
        <b>Name:</b> THASLIMA BANU V<br>
        <b>Reg No:</b> 26018475
    </p>

    <table border="1" cellpadding="10" cellspacing="0" align="center">
        <tr>
            <th>Name</th>
            <th>Vehicle Number</th>
            <th>Bill No</th>
            <th>Date</th>
            <th>Approx Price</th>
        </tr>
        <tr>
            <td>Customer Name</td>
            <td>TN 32 AL 9889</td>
            <td>101</td>
            <td>23-11-2026</td>
            <td>Rs. 2500</td>
        </tr>
    </table>
</body>
</html>
'''

class Myserver(BaseHTTPRequestHandler):
    def do_GET(self):
        print("Get request received...")
        self.send_response(200)
        self.send_header("Content-Type", "text/html")
        self.end_headers()
        self.wfile.write(content.encode())

print("This is my server")

server_address = ('', 8000)
httpd = HTTPServer(server_address, Myserver)
httpd.serve_forever()
```

# OUTPUT:
![alt text](<Screenshot 2026-12-01 142502.png>)
![alt text](<Screenshot 2026-12-01 142516.png>)


# RESULT:
The program for implementing simple webserver is executed successfully.
