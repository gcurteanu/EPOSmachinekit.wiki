#Configuration ideas/examples

YAML?
```yaml
slave:
  canid: 0x100
  profiles: 402 401
  configuration:
    - 0x1200 sub=0x03 size=2 value=100
    - 0x6234 size=4 value=0x12FF34FF
  od:
    control-word: 0x1234
    status-word: 0x8435
    actual-position:  0x1231
  rxpdo:
    - pdo: 1
      read-only: true
      mapping:
        - 0x6235 size=2
          local: status-word
        - 0x1234 size=4
          local: actual-position
```