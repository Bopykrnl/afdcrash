# AFD.SYS IRP Exhaustion Vulnerability

**Author:** bopykrnl

## Overview

This repository demonstrates a vulnerability in Windows AFD.SYS (Ancillary Function Driver for WinSock) that allows unprivileged local users to exhaust kernel non-paged pool memory through IRP (I/O Request Packet) resource exhaustion.

The vulnerability exists in how AFD.SYS handles I/O Request Packets (IRPs) for socket receive operations. When a `recv()` call is made on a TCP socket, the Windows kernel allocates IRP structures in non-paged pool memory. These IRPs remain allocated for the duration of the blocking receive operation.

## Affected Systems

- Windows 10 and later
- All versions with vulnerable AFD.SYS driver



## Disclaimer

This code is provided for educational and research purposes only. The author is not responsible for any misuse or damage caused by this code. Only use in authorized test environments.


**Author:** 426f7079/Bopykrnl  

