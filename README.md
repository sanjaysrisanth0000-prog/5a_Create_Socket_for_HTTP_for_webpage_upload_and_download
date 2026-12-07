# 5a_Create_Socket_for_HTTP_for_webpage_upload_and_download
## AIM :
To write a PYTHON program for socket for HTTP for web page upload and download
## Algorithm

1.Start the program.
<BR>
2.Get the frame size from the user
<BR>
3.To create the frame based on the user request.
<BR>
4.To send frames to server from the client side.
<BR>
5.If your frames reach the server it will send ACK signal to client otherwise it will send NACK signal to client.
<BR>
6.Stop the program
<BR>
## Program 
Index.html
```
<!DOCTYPE html>
<html>
<head>
    <title>CN Lab Ex 5a</title>
</head>
<body>
    <h1>Welcome to Computer Networks Lab!</h1>
    <p>HTTP Socket Programming for Webpage Upload and Download.</p>
</body>
</html>
```

Server.py
```
import socket
import os

HOST = '127.0.0.1'
PORT = 8080

server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server_socket.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
server_socket.bind((HOST, PORT))
server_socket.listen(5)

print(f"HTTP Server running on http://{HOST}:{PORT}...")

while True:
    client_conn, client_addr = server_socket.accept()
    request = client_conn.recv(4096).decode('utf-8', errors='ignore')
    
    if not request:
        client_conn.close()
        continue

    headers = request.split('\r\n')
    first_line = headers[0].split()
    method = first_line[0]
    filename = first_line[1].lstrip('/')

    if method == 'GET':
        if filename == '':
            filename = 'index.html'
        if os.path.exists(filename):
            with open(filename, 'r') as f:
                content = f.read()
            response = f"HTTP/1.1 200 OK\r\nContent-Type: text/html\r\nContent-Length: {len(content)}\r\n\r\n{content}"
        else:
            msg = "<h1>404 Not Found</h1>"
            response = f"HTTP/1.1 404 Not Found\r\nContent-Type: text/html\r\nContent-Length: {len(msg)}\r\n\r\n{msg}"
        client_conn.sendall(response.encode('utf-8'))
        print(f"[GET] Served '{filename}' to {client_addr}")

    elif method == 'POST':
        body = request.split('\r\n\r\n', 1)[1]
        save_name = f"uploaded_{filename}" if filename else "uploaded_page.html"
        with open(save_name, 'w') as f:
            f.write(body)
        msg = f"File uploaded successfully as {save_name}"
        response = f"HTTP/1.1 200 OK\r\nContent-Type: text/plain\r\nContent-Length: {len(msg)}\r\n\r\n{msg}"
        client_conn.sendall(response.encode('utf-8'))
        print(f"[POST] Received and saved '{save_name}' from {client_addr}")

    client_conn.close()
```
Client.py
```
import socket

HOST = '127.0.0.1'
PORT = 8080

def download_page(filename):
    client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    client.connect((HOST, PORT))
    
    request = f"GET /{filename} HTTP/1.1\r\nHost: {HOST}\r\nConnection: close\r\n\r\n"
    client.sendall(request.encode('utf-8'))
    
    response = b""
    while True:
        chunk = client.recv(4096)
        if not chunk:
            break
        response += chunk
    client.close()
    
    print("\n--- SERVER RESPONSE (DOWNLOAD) ---")
    print(response.decode('utf-8'))

def upload_page(filename, html_content):
    client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    client.connect((HOST, PORT))
    
    request = (
        f"POST /{filename} HTTP/1.1\r\n"
        f"Host: {HOST}\r\n"
        f"Content-Type: text/html\r\n"
        f"Content-Length: {len(html_content)}\r\n"
        f"Connection: close\r\n\r\n"
        f"{html_content}"
    )
    client.sendall(request.encode('utf-8'))
    
    response = client.recv(4096).decode('utf-8')
    client.close()
    
    print("\n--- SERVER RESPONSE (UPLOAD) ---")
    print(response)

# Menu Execution
print("1. Download Webpage (HTTP GET)")
print("2. Upload Webpage (HTTP POST)")
choice = input("Enter choice (1 or 2): ")

if choice == '1':
    fname = input("Enter webpage filename to download (e.g., index.html): ")
    download_page(fname)
elif choice == '2':
    fname = input("Enter filename to save on server (e.g., test.html): ")
    content = "<html><body><h1>Uploaded Webpage via Python Socket!</h1></body></html>"
    upload_page(fname, content)
else:
    print("Invalid choice.")
```

## OUTPUT
<img width="547" height="386" alt="image" src="https://github.com/user-attachments/assets/aa4dfd85-f926-40f9-9b68-be1c5f251f41" />
<img width="457" height="128" alt="image" src="https://github.com/user-attachments/assets/cc2c688d-efa5-443d-af58-9d0f8d98d333" />



## Result
Thus the socket for HTTP for web page upload and download created and Executed
