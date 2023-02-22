# Warning
This type of authentication implies access to the application under **ANY USER THROUGH A SINGLE KEY**, which is extremely insecure and should only be used in trusted environments.

**NOTE: Don't forget to change RFID key in source OR via JMX.**

# Description
To authenticate using this method, it is necessary to send a *POST* request to the *RFID API* (`/api/fast/rfid` by default). Parameters sent with the request:

- `login` - username
- `password` - RFID key for authentication
- `from` - Base64 encoded application URL to redirect with JWT token after successful authentication
- `app` - SSO application name for additional authorization

**Note:** all parameters are mandatory.

## Test template
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>RFID Open page</title>
  </head>
  <style>
  .centered {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translateX(-50%);
    width: 200px;
    height: 100px;
  }
  </style>
  <body>
    <form class="centered" method="post" action="http://localhost:9999/api/fast/rfid">
        <input type="hidden" name="login" value="admin">
        <input type="hidden" name="password" value="RFID_KEY">
        <input type="hidden" name="from" value="aHR0cDovL2V4YW1wbGUuY29t">
        <input type="hidden" name="app" value="example">
        <button type="submit" style="width: 100%; height: 100%;">Enter</button>
    </form>
  </body>
</html>
```

After logging in, you will be redirected to the example.com page with the parameters necessary for further authorization:  
`http://example.com?token=eyJhbGciOiJSUzI1NiJ9.eyJpYXQiOjE2NzcwMzc5NTQsImV4cCI6MTY3NzAzODI1NCwibG9naW4iOiJhZG1pbiIsImF1dGhvcml0aWVzIjpbImV4YW1wbGUiLCJST0xFX0FETUlOIiwicHJpdmlsZWdlMSJdfQ.MXd9sIl4O7Mhw-0QkJ1fldz2-pTsPGlYeSOE9Ugk5Pa9dEuGD2oitVaHGy9wXvM0TL9Zuzsr_RwvDrFZMXfoV1AFVSricfDoUwlmLThlUF0huCpUPJAEgkF6TDqPGaeCCUdsuE7X8b3RXzfZFut9Cbyp3_ut8txueZuhVY3rJLlktoKkCqx1_4mXjNNLuB16sb4baall39206Dzlw1peIjq2WIOA4QeLePoCDUFkB2v8upmTIPApczOGyx7KzGLcRjlb2Qibet0RPdiCIA3S522UM6oTZd21j8VE0DK4Lt6fsv9L1y6RUgpiUv2HLtvdNBX_hVAOm17vlRgwu3mk4g&serverTime=1677037954787&_t_rfid`

# Setup

```
# Enable JMX to activate change RFID key endpoint
# Default: false
spring.jmx.enabled=true

# Activation flag of RFID authentication
# Default: false
sso.server.rfid.activate=true
```