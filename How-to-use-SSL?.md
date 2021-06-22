## 👮 How to use SSL?
To use SSL, there needs to be several conditions.
1. You must have a domain registered (for example, mihou.pw).
2. You must have an LetsEncrypt SSL certificate.

If you have all of them, please proceed to the next step which is to create an `ssl.json` file which looks like this:
```json
{
  "pathToPEM": "/path/to/pem",
  "keyPassword": "SSL KEY PASSWORD"
}
```
After that, restart your RoseDB server and it should attempt to use SSL for the server.