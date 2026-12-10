<img alt="Impacket_light" src="https://github.com/user-attachments/assets/14aed700-0c6e-4865-ac53-686b91874f50" />

Impacket (Exegol fork)
======================

This is [ThePorgs](https://github.com/ThePorgs/Impacket)'s fork of [fortra/impacket](https://github.com/fortra/impacket). CLI banners print `Impacket (Exegol fork)`. Exegol ships this next to upstream Impacket (`*-og.py` aliases).

Upstream is slow to merge. This tree starts from `fortra/impacket` master and carries selected open PRs, one commit per PR, original authors kept. Conflicts were resolved here when needed. This fork is to be considered bleeding-edge, and AI was heavily used to select, merge and resolve conflicts. This means that this fork is to be considered less stable than origin.

This forks is maintained for Exegol. Do not open feature PRs against Fortra here; open them upstream and they can be pulled on the next fork refresh.

Base: [`ae0c07c0`](https://github.com/fortra/impacket/commit/ae0c07c0) (winregistry read-only open flags, fortra/impacket#2308).

PRs added
---------

Links go to the original Fortra PRs.

### New example scripts

* [fortra/impacket#1224](https://github.com/fortra/impacket/pull/1224) `renameMachine.py`
* [fortra/impacket#2171](https://github.com/fortra/impacket/pull/2171) `gmsadump.py`
* [fortra/impacket#2079](https://github.com/fortra/impacket/pull/2079) `asreqUserCheck.py`
* [fortra/impacket#1256](https://github.com/fortra/impacket/pull/1256) `tgssub.py`
* [fortra/impacket#1731](https://github.com/fortra/impacket/pull/1731) `EditGroups.py`
* [fortra/impacket#2311](https://github.com/fortra/impacket/pull/2311) `negoex_parse_token.py`
* [fortra/impacket#2090](https://github.com/fortra/impacket/pull/2090) `getBootKey.py`
* [fortra/impacket#1618](https://github.com/fortra/impacket/pull/1618) `lookupname.py`
* [fortra/impacket#1280](https://github.com/fortra/impacket/pull/1280) `machineAccountQuota.py`
* [fortra/impacket#1941](https://github.com/fortra/impacket/pull/1941) `gmsaMembership.py`
* [fortra/impacket#2045](https://github.com/fortra/impacket/pull/2045) `ldap_shell.py`
* [fortra/impacket#2240](https://github.com/fortra/impacket/pull/2240) `rpcclient.py`
* [fortra/impacket#1994](https://github.com/fortra/impacket/pull/1994) `adidns.py` + `impacket/dnsp.py`
* [fortra/impacket#2033](https://github.com/fortra/impacket/pull/2033) `winrmexec.py` + `impacket/winrm.py`
* [fortra/impacket#2361](https://github.com/fortra/impacket/pull/2361) `ipp_coerce.py` + MS-RPRN opnum 88
* [fortra/impacket#2409](https://github.com/fortra/impacket/pull/2409) `GetFGPP.py` enumerate FGPP/PSO affected principals

### ntlmrelayx / LDAP attacks

* [fortra/impacket#2073](https://github.com/fortra/impacket/pull/2073) SCCM Client Push relay (`--sccm-clientpush`)
* [fortra/impacket#1288](https://github.com/fortra/impacket/pull/1288) CVE-2021-34470 computer-create bypass
* [fortra/impacket#1154](https://github.com/fortra/impacket/pull/1154) ACL attack: allow computer accounts
* [fortra/impacket#2287](https://github.com/fortra/impacket/pull/2287) HTTP SOCKS relay body corruption fix
* [fortra/impacket#2365](https://github.com/fortra/impacket/pull/2365) LDAP signing bypass `--add-computer`
* [fortra/impacket#2382](https://github.com/fortra/impacket/pull/2382) WinRM absolute-form requests are not treated as proxy

### Kerberos / tickets

* [fortra/impacket#2414](https://github.com/fortra/impacket/pull/2414) GetNPUsers offers AES + RC4, AS-REP roasting on AES-only domains
* [fortra/impacket#2401](https://github.com/fortra/impacket/pull/2401) getTGT/getST `-session-etype` to force the session key enctype
* [fortra/impacket#2192](https://github.com/fortra/impacket/pull/2192) PA-FOR-USER checksum on WS2025
* [fortra/impacket#2331](https://github.com/fortra/impacket/pull/2331) GetUserSPNs AES salt from KDC
* [fortra/impacket#2317](https://github.com/fortra/impacket/pull/2317) MIT Kerberos AS replies + TGS checksums
* [fortra/impacket#2303](https://github.com/fortra/impacket/pull/2303) Stop hanging on a silent KDC
* [fortra/impacket#2316](https://github.com/fortra/impacket/pull/2316) Pad empty AES GSS wrap
* [fortra/impacket#2398](https://github.com/fortra/impacket/pull/2398) Complete Kerberos authorization-data type constants
* [fortra/impacket#2086](https://github.com/fortra/impacket/pull/2086) Ticket files chmod 600
* [fortra/impacket#2348](https://github.com/fortra/impacket/pull/2348) Missing Kerberos etype names
* [fortra/impacket#2244](https://github.com/fortra/impacket/pull/2244) MSSQL named-pipe Kerberos ticket selection

### SMB / DCERPC / WMI / other library

* [fortra/impacket#2220](https://github.com/fortra/impacket/pull/2220) SMB 3.0.2 dialect
* [fortra/impacket#2302](https://github.com/fortra/impacket/pull/2302) Stop leaking client OS/hostname
* [fortra/impacket#2306](https://github.com/fortra/impacket/pull/2306) Truncate AES-256 mutual-auth SMB session key to 16 bytes
* [fortra/impacket#2393](https://github.com/fortra/impacket/pull/2393) Stop SMB2 directory queries escaping the configured share
* [fortra/impacket#2297](https://github.com/fortra/impacket/pull/2297) SMB2 high-latency read timeout
* [fortra/impacket#2280](https://github.com/fortra/impacket/pull/2280) SMB share type reporting
* [fortra/impacket#2341](https://github.com/fortra/impacket/pull/2341) DCERPC transports raise `DCERPCException`
* [fortra/impacket#2296](https://github.com/fortra/impacket/pull/2296) WMI Next() last batch + ExecMethod errors
* [fortra/impacket#2272](https://github.com/fortra/impacket/pull/2272) WMI kwargs-style method calls
* [fortra/impacket#2323](https://github.com/fortra/impacket/pull/2323) Keep SACL when DACL is absent
* [fortra/impacket#2270](https://github.com/fortra/impacket/pull/2270) ESE 32KB pages (WS2025 NTDS)
* [fortra/impacket#2349](https://github.com/fortra/impacket/pull/2349) lookupsid `-lookup-domain` / `-lookup-name`
* [fortra/impacket#1698](https://github.com/fortra/impacket/pull/1698) secretsdump `-inline` / `-restore` (ported onto current secretsdump)
* [fortra/impacket#2378](https://github.com/fortra/impacket/pull/2378) secretsdump `-just-dc-user` with VSS
* [fortra/impacket#2380](https://github.com/fortra/impacket/pull/2380) smbserver SMB2 ERROR replies
* [fortra/impacket#2390](https://github.com/fortra/impacket/pull/2390) Report a malformed `-hashes` value instead of a traceback
* [fortra/impacket#2396](https://github.com/fortra/impacket/pull/2396) dns: reject compression pointers into the DNS header

Upstream Impacket
=================

Copyright Fortra, LLC and its affiliated companies. All rights reserved.

Impacket was originally created by [SecureAuth](https://www.secureauth.com/labs/open-source-tools/impacket), and now maintained by Fortra's Core Security.
