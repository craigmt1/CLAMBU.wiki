Welcome to the CLAMBU wiki!


Proposed Structure of Encrypted Message

`C1 || C2 || ... || Cn-1 || Cn ||  || IV (Public) || Tag (Encrypted)`

Encryption Process:
1. Pad Message
    ex 5 byte remainder:
    M1 || M2 || ... || Mn-1 || Mn + '\x00\x00\x00\x00\x00' || '\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00' + 5
2. Encrypt padded message block stream
