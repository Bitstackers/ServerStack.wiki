The Log service centralizes log information and provides a syslog-ish REST-interface for client applications.

# Debug messages

`POST /log/debug`

With the object body: `{ "message" : <string> }` will send an event with the message <string> to the debug stream.

## Success

An empty object is returned along with a success status.

### Example response.

HTTP status: **200 OK**

```json
{}
```

## Failure - malformed request object

### Example response.

HTTP status: **401 Bad request**

```json
{
   "status"      : "bad request",
   "description" : "Invalid, missing or malformed parameters"
 }
```

# Info messages

`POST /log/info`

With the object body: `{ "message" : <string> }` will send an event with the message <string> to the info stream.

## Success

An empty object is returned along with a success status.

### Example response.

HTTP status: **200 OK**

```json
{}
```

## Failure - malformed request object

### Example response.

HTTP status: **401 Bad request**

```json
{
   "status"      : "bad request",
   "description" : "Invalid, missing or malformed parameters"
 }
```

# Error messages

`POST /log/error`

With the object body: `{ "message" : <string> }` will send an event with the message <string> to the error stream.

## Success

An empty object is returned along with a success status.

### Example response.

HTTP status: **200 OK**

```json
{}
```

## Failure - malformed request object

### Example response.

HTTP status: **401 Bad request**

```json
{
   "status"      : "bad request",
   "description" : "Invalid, missing or malformed parameters"
 }
```

# Critical messages

`POST /log/critical`

With the object body: `{ "message" : <string> }` will send an event with the message <string> to the critical stream.

## Success

An empty object is returned along with a success status.

### Example response.

HTTP status: **200 OK**

```json
{}
```

## Failure - malformed request object

### Example response.

HTTP status: **401 Bad request**

```json
{
   "status"      : "bad request",
   "description" : "Invalid, missing or malformed parameters"
 }
```
