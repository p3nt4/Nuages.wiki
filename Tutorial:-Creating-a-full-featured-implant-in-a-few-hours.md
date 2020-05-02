### Introduction
It's been a year since I created Nuages and the project as come a really long way. I have been wanting to create a python Implant for linux/MacOS hosts for a while and I figured it would be a good way to demonstrate how easy it is to create a full featured implant using the Nuages API. 
The following tutorial will go through the process of building the implant using the Nuages API.

### Features
The features I want to implement are:
 - Command execution
 - File Upload
 - File Download
 - Interactive Channels
 - Socks Proxying
 - TCP fowarding

### Setting up the environment
It take five minutes to get a Nuages Server running on a debian hosts with mongodb and node installed:

![Setup](https://user-images.githubusercontent.com/19682240/80866743-65be3480-8c5e-11ea-9cdf-c11c05f9792e.png)

### Choosing a Handler
We need our implant to go through a handler, I am going to use the simple HTTPAES256 Python handler. 

Let's start by running the handler:

![handler](https://user-images.githubusercontent.com/19682240/80867184-bafb4580-8c60-11ea-886c-74806987d03f.png)

### Talking to the Handler
The handler's protocol is fairly simple and it should be possible to reuse a lot of its code given that it is written in Python. The rough details of the communication protocol can be found [here](https://github.com/p3nt4/Nuages/tree/master/Handlers/HTTP/HTTPAES256).

This handler is accessible over HTTP post requests, we can start by writing a simple POST request using the python requests module, and then adding encryption using the AESCipher class from the Handler [code](https://github.com/p3nt4/Nuages/blob/master/Handlers/HTTP/HTTPAES256/HTTPAES256Handler.py).

```python
class NuagesConnector:
    def __init__(self, connectionString, key):
        # The URL of our handler
        self.connectionString = connectionString
        # The seed to generate our encryption key
        self.aes = AESCipher(key)

    def POST(self, url, data):
        # The Json data is sent encrypted in the request body
        encrypted_data = self.aes.encrypt(bytes(data, 'utf-8'))

        # The target URL is sent as Base64 in the Authorization header
        encrypted_url = base64.b64encode(self.aes.encrypt(bytes(url, 'utf-8')))
        headers = {'Authorization': encrypted_url}

        r = requests.post(self.connectionString, encrypted_data, headers=headers)
        if(r.status_code != 200):
            raise Exception(r.status_code)
        
        # The result must be decrypted
        return self.aes.decrypt(r.content)

nuages = NuagesConnector("http://192.168.49.133:8080","password")
response = nuages.POST("register","")
print(response)
```

Perfect! We are talking to Nuages through the Handler!


