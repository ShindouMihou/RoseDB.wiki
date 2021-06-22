## 🧭 Sending Requests

Sending requests is also straightforward with the database, everything is on `JSON` format or in `Queria` format where the value is written in `JSON` format but a more verbose and simple query format `database`.`collection`.`method`(`identifier`, `value`). Also, everything is sent via webhooks which means the address to use is something like: `ws://127.0.0.1:5995`

## ⚠️ Notice
All requests towards RoseDB v1.1.0 must have the Authorization header which is validated at connection, this is not something
that will be backward compatible since we want to enforce this as soon as possible.

## ℹ️ Content-Type
All requests must be made in the Content-Type of `JSON` or `Queria`, all the values for requests using `Queria` will have to be in `JSON` or the server
will reject it unconditionally.