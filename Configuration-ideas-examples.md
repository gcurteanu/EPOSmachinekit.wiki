#Configuration ideas/examples

YAML?
```yaml
slave:
  canid: 0x100
  profile:
    - 402
    - 401
  configuration:
    - 0x1200 sub=0x03 size=2 value=100
    - 0x6234 size=4 value=0x12FF34FF
  od:
    my-control-word: 0x1234 type=UNS16
    my-status-word: 0x8435 type=INTEGER16
    my-actual-position:  0x1235 type=INTEGER32
    my-bits: 0x3333 type=UNS32
  rxpdo:
    - pdo: 1
      read-only: true
      mapping:
        - 0x6235 type=UNS16
          local: my-status-word
        - 0x1234 type=UNS32
          local: my-actual-position
  profile: 402
    control-word: my-control-word
    status-word: my-status-word
    desired-position: my-desired-position
  profile: 401
    my-bits:
      - bit: 0
        name: device-enable
      - bit: 3
        name: brake
      - bit: 5
      - bit: 7
...
```