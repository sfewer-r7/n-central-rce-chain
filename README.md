## Overview

This proof-of-concept (PoC) exploit script demonstrates chaining an access control bypass (CVE-2026-86206), to an authentication bypass (CVE-2026-86207), to a privilege escalation (CVE-2026-125958), to achieve unauthenticated RCE as root against a vulnerable N-able N-central appliance.

Both CVE-2026-86206 and CVE-2026-86207 have been patched by the vendor in N-central 2026.3 Hotfix 3 (version 2026.3.1.13). For a full technical analysis see the [Rapid7 disclosure blog](https://www.rapid7.com/blog/post/ve-cve-2026-86206-cve-2026-86207-n-able-n-central-authentication-bypass-fixed/).

For a technical analysis of CVE-2026-125958, see the [Rapid7 disclosure blog](https://www.rapid7.com/blog/post/ve-cve-2026-125958-n-able-n-central-privilege-escalation-via-unsigned-upgrade-packages/).

## Example
The below screenshot shows the PoC exploit achieving unauthenticated RCE against a vulnerable N-central version 2026.3.1.10 appliance.

![screenshot.png](screenshot.png)
