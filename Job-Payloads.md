## Job payloads
Job payloads are in the format {Type: "", Options: {}} and can be implemented in anyway desired, although using standardized payloads will enable more compatibility for modules and clients down the road.

The following job payloads are currently defined:

### Command

Payload:
```javascript
{
  "type":"command", 
  "options":{
    "path":".", // The path to execute the command in (Optional)
    "cmd":"hostname" // The command
  }
}
```

Jobresult:
```javascript
{
  "n": 0,
  "moreData": false,
  "error": false,
  "result": "John-PC\r\n", // The stdout and stderr of the command
  "jobId": "hYSVr8AR240BQ86OcWQ8jGkgi2Ix2oBU",
  "data": ""
}
```

### Exit

Payload:
```javascript
{
  "type":"exit", 
  "options":{}
}
```

Jobresult:
```javascript
{
  "n": 0,
  "moreData": false,
  "error": false,
  "result": "Bye Bye!", // A polite good bye message
  "jobId": "hYSVr8AR240BQ86OcWQ8jGkgi2Ix2oBU",
  "data": ""
}
```
### Configure

Payload:
```javascript
{
  "type":"configure",
  "options":{
    "config":{"sleep":"5"} // An object containing the configuration items to modify
  }
}
```

Jobresult:
```javascript
{
  "n": 0,
  "moreData": false,
  "error": false,
  "result": "{\"sleep\":\"5\",\"maxrequestsize\":\"50000\",\"id\":\"O4jRCnANBHj4StyFIbt7SYon3d797cDC\"}", // The new configuration of the implant (as a string)
  "jobId": "IbaWXsw94KukCs9gmfjTq1Jj09SXQRdW",
  "data": ""
}
```
### Download

Payload:
```javascript
{
  "type":"download",
  "options":{
    "file":"calc.bat", // The absolute or relative path where to download the file
    "filename":"calc.bat", // The original filename of the file, used if "file" is a directory
    "pipe_id":"MYV7fuK6o4seL45Zb0IKlzKgD9WBbhSv", // The pipe to load the file from
    "length":20, // The size of the file in bytes
    "path":"C:\\Temp" // The path where to execute the Download (if the file option is a relative path)
  }
}
```

Jobresult:
```javascript
{
  "n": 0,
  "moreData": false,
  "error": false,
  "result": "C:\\Temp\\calc.bat", // The path where the file was downloaded
  "jobId": "MYV7fuK6o4seL45Zb0IKlzKgD9WBbhSv",
  "data": ""
}
```

### Upload

Payload:
```javascript
{
  "type":"upload",
  "options":{
    "file":"calc.bat", // The absolute or relative path of the file to upload
    "pipe_id":"MYV7fuK6o4seL45Zb0IKlzKgD9WBbhSv", // The pipe to upload the file to
    "path":"C:\\Temp" // The path where to execute the Download (if the file option is a relative path)
  }
}
```

Jobresult:
```javascript
{
  "n": 0,
  "moreData": false,
  "error": false,
  "result": "C:\\Temp\\calc.bat", // The path of the uploaded file
  "jobId": "9EPJ5IJhvLZBi3pWeyfjtvlHE40YIyeB",
  "data": "U3RhcnQgY2FsYy5leGU=" // The base64 content of the current chunk
}
```

### CD

Payload:
```javascript
{
  "type":"cd",
  "options":{
    "dir":"Temp", // The absolute or relative path of the directory to CD into
    "path":"C:\\" // The path where to execute the CD from (if the dir option is a relative path)
  }
}
```

Jobresult:
```javascript
{
  "n": 0,
  "moreData": false,
  "error": false,
  "result": "C:\\Temp", // The new directory
  "jobId": "9EPJ5IJhvLZBi3pWeyfjtvlHE40YIyeB"
}
```
### Interactive

Payload:
```javascript
{
  "type":"socks",
  "options":{
    "pipe_id":"9EPJ5IJhvLZBi3pWeyfjtvlHE40YIyeB", // The pipe the process needs to interact with
    "filename": "cmd.exe", // The program to execute
    "path": // The path to execute it from
  }
}
```

Jobresult:
```javascript
{
  "n": 0,
  "moreData": false,
  "error": false,
  "result": "Process Terminated!", 
  "jobId": "9EPJ5IJhvLZBi3pWeyfjtvlHE40YIyeB"
}
```

### Socks

Payload:
```javascript
{
  "type":"socks",
  "options":{
    "pipe_id":"9EPJ5IJhvLZBi3pWeyfjtvlHE40YIyeB", // The pipe the socks proxy needs to connect to
  }
}
```

Jobresult:
```javascript
{
  "n": 0,
  "moreData": false,
  "error": false,
  "result": "", // The new directory
  "jobId": "9EPJ5IJhvLZBi3pWeyfjtvlHE40YIyeB"
}
```

### TCP Forwarding

Payload:
```javascript
{
  "type":"tcp_fwd",
  "options":{
    "pipe_id":"9EPJ5IJhvLZBi3pWeyfjtvlHE40YIyeB", // The pipe the tcp stream needs to be connected to
    "host": www.google.com,
    "port": 443
  }
}
```

Jobresult:
```javascript
{
  "n": 0,
  "moreData": false,
  "error": false,
  "result": "", // The new directory
  "jobId": "9EPJ5IJhvLZBi3pWeyfjtvlHE40YIyeB"
}
```

### Powershell Execution

Payload:
```javascript
{
    type:"posh_in_mem", 
    options:{
        "pipe_id":"MYV7fuK6o4seL45Zb0IKlzKgD9WBbhSv", // The pipe to load the powershell file from
        length: "12345", // The length of the powershell file
        command: "Invoke-Kerberoast" // A command to add at the end of the script
    }
}
```

Jobresult:
```javascript
{
  "n": 0,
  "moreData": false,
  "error": false,
  "result": "John-PC\r\n", // The stdout and stderr of the command
  "jobId": "hYSVr8AR240BQ86OcWQ8jGkgi2Ix2oBU",
  "data": ""
}
```

### Reflected Assembly Execution

Payload:
```javascript
{
    type:"posh_in_mem", 
    options:{
        pipe_id: "9EPJ5IJhvLZBi3pWeyfjtvlHE40YIyeB", // The pipe to load the assembly file from
        length: "12345", 
        filename: "SharpSploit.dll", // The name of the assembly
        class:  SharpSploit.Enumeration.Keylogger // The class to run
        method: StartKeylogger // The method to run
        arguments: [int]25 // Argumentlist in format: MyString,[bool]true,[int]21
    }
}
```

Jobresult:
```javascript
{
  "n": 0,
  "moreData": false,
  "error": false,
  "result": "John-PC\r\n", // The stdout and stderr of the command
  "jobId": "hYSVr8AR240BQ86OcWQ8jGkgi2Ix2oBU",
  "data": ""
}
```
