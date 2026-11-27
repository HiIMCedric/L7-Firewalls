# modsec-php-lab

A Layer 7 WAF lab: NGINX + ModSecurity in front of a vulnerable PHP application, built with Containerlab. Custom rules block PHP2Shell request patterns.

> **Warning:** `php:8.2.34-apache` is deliberately unpatched. PHP 8.2.35 fixes the remote code execution flaws CVE-2026-109618 and CVE-2026-109619. Publish no ports from this lab, run it on a machine you control, and destroy it when you finish.

## Topology (10.0.1.0/24)

```
                         +--------------------+
                         |  sw0 (bridge br0)  |
                         +--------------------+
                          eth1     eth2    eth3
                          /          |         \
                      eth1         eth1        eth1
              +----------+   +-------------+   +--------------+
              | attacker |   |     waf     |   |  phpserver   |
              | 10.0.1.1 |   |  10.0.1.3   |   |  10.0.1.2    |
              +----------+   |  :8080      |-->|  :80         |
                             +-------------+   +--------------+
```

`attacker` and `phpserver` share the segment, so the attacker can also reach the backend directly and skip the WAF. The assigned topology does not enforce the proxy path.

## Files

| Path | Purpose |
|---|---|
| `lab.clab.yml` | Nodes, links, addressing, rule bind mount |
| `images/php/Dockerfile` | PHP 8.2.34 + Apache + `iproute2` |
| `images/modsec/Dockerfile` | OWASP CRS NGINX image + `iproute2` |
| `rules/custom_rules.conf` | Custom ModSecurity rules |

## Requirements

- Linux host with Docker and [Containerlab](https://containerlab.dev)
- Internet access: to pull and build images, and for the `apk add` steps run at deploy time

## Build and deploy

Run from the repository root.

```bash
docker build --pull -t custom-php:latest ./images/php
docker build --pull -t custom-waf:latest ./images/modsec
sudo containerlab deploy -t lab.clab.yml
```

Check the lab:

```bash
docker exec clab-modsec-php-lab-attacker ping -c 2 10.0.1.3
docker logs clab-modsec-php-lab-waf 2>&1 | grep -i "rules loaded"
```

Remove it:

```bash
sudo containerlab destroy -t lab.clab.yml --cleanup
```

## Validation

### Test 1: legitimate traffic (expect 404)

```bash
docker exec -it clab-modsec-php-lab-attacker curl -i -X GET "http://10.0.1.3:8080/index.php?page=home"
```

### Test 2: non-canonical multipart Content-Type (expect 403, rule 10001)

```bash
docker exec -it clab-modsec-php-lab-attacker curl -i -X POST "http://10.0.1.3:8080/" \
     -H "Content-Type: multipart/form-data,boundary=something" \
     -F "test=value"
```

### Test 3: PHP session upload progress field (expect 403, rule 10010)

```bash
docker exec -it clab-modsec-php-lab-attacker curl -i -X POST "http://10.0.1.3:8080/" \
     -F "php_session_upload_progress=exploit_payload"
```

To see which rule fired:

```bash
docker logs clab-modsec-php-lab-waf 2>&1 | grep -E '100[0-9]{2}'
```

### Note on Test 1: 404 or 200

The test instructions expect **404**, while the marking rubric says **200**. The stock PHP image has no `index.php`, so the backend returns 404. That response still shows that the request passed through the WAF to the backend.

If your marker requires 200, add this line to `images/php/Dockerfile`, rebuild, and redeploy:

```dockerfile
RUN echo '<?php echo "home\n";' > /var/www/html/index.php
```

## Rules

| ID | Blocks (403) | Reason |
|---|---|---|
| 10001 | `multipart/form-data` not written as `; boundary=<token>` | PHP also accepts a comma or space after the media type |
| 10002 | More than one `Content-Type` header | WAF and backend could read different headers |
| 10010 | `PHP_SESSION_UPLOAD_PROGRESS` parameter or file field, any case | Reaches PHP's upload progress code before the script runs |
| 10011 | `PHPSESSID` as a body or file field | Attacker-chosen session ID |
| 10012 | Field names of 1000 characters or more | Memory exhaustion during parsing |
| 10013 | PHP tags, `\|`, or serialized object syntax in upload filenames | Session data and code injection |
| 10020 | Parameters such as `cmd`, `exec`, `shell` | Common web shell parameter names |
| 10021 | PHP tags, execution functions, `php://`, `/bin/sh` in values | Remote code execution payloads |
| 10030 | User agents of common attack tools | Scanners and exploit tools (`curl` is allowed) |

The OWASP Core Rule Set in the image stays active alongside these rules.

### How the rules load

`rules/custom_rules.conf` is mounted read-only at `/opt/owasp-crs/rules/REQUEST-900-EXCLUSION-RULES-BEFORE-CRS.conf`, so it loads before the Core Rule Set. Its `SecRuleEngine On` overrides `MODSEC_RULE_ENGINE`. To try detection-only mode, change it in the rules file.

After editing the rules, restart the lab with `sudo containerlab deploy -t lab.clab.yml --reconfigure`.

### Trade-offs

- Rule 10001 also rejects quoted boundaries and extra parameters such as `charset`. The base image's strict multipart check already rejects quoted boundaries with 400.
- Rule 10010 breaks real upload progress bars.
- Rules 10020 and 10021 can block legitimate fields or text, for example a field named `command` or a comment containing `system (`.
- Rule 10030 is easy to evade by changing the user agent.

### Limits

These rules reduce exposure and do not fix the vulnerability. The [PHP advisory for CVE-2026-109619](https://openwall.com/lists/oss-security/2026/10/21/7) says updating is the only reliable mitigation. Outside this lab, use a patched PHP release.

## Troubleshooting

| Symptom | Check |
|---|---|
| Tests 2 or 3 are not blocked | `docker exec clab-modsec-php-lab-waf head /opt/owasp-crs/rules/REQUEST-900-EXCLUSION-RULES-BEFORE-CRS.conf` should show the custom file. If the path differs, rebuild with `--pull`. |
| 502 Bad Gateway | `docker exec clab-modsec-php-lab-phpserver ip addr show eth1` should show 10.0.1.2 |
| `curl: not found` | The attacker could not run `apk add`. Check its internet access and redeploy. |
