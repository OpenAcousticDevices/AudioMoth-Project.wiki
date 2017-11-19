### Heartbeat

              +---+
    Sent      | 0 |
              +---+

              +---+
    Response  | 0 |
              +---+


### Get Time

              +---+
    Sent      | 1 |
              +---+

              +---+------------+
    Response  | 1 |  UNIX Time |
              +---+------------+

### Set Time

              +---+------------+
    Sent      | 2 |  UNIX Time |
              +---+------------+

              +---+------------+
    Response  | 2 |  UNIX Time |
              +---+------------+

### Get Unique ID

              +---+
    Sent      | 3 |
              +---+

              +---+------------------------+
    Response  | 3 |      8-byte UID        |
              +---+------------------------+

### Get Battery State

              +---+
    Sent      | 4 |
              +---+

              +---+---+
    Response  | 4 | b |
              +---+---+

### Get Application Packet

              +---+
    Sent      | 5 |
              +---+

              +---+-------------------------------+
    Response  | 5 |         Custom Payload        |
              +---+-------------------------------+

### Set Application Packet

              +---+-------------------------------+
    Sent      | 6 |         Custom Payload        |
              +---+-------------------------------+
              +---+-------------------------------+
    Response  | 6 |         Custom Payload        |
              +---+-------------------------------+

