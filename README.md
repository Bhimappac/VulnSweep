# RapidScan: Multi-Tool Web Vulnerability Scanner

![Python](https://img.shields.io/badge/Python-3.6%2B-blue) ![Platform](https://img.shields.io/badge/Platform-Kali%20%7C%20Parrot%20%7C%20Ubuntu-informational) ![License](https://img.shields.io/badge/License-GPL%20v2-green)

RapidScan automates "binge-scanning": instead of running security tools one after another by hand, it runs many of them against a target, classifies the findings by severity, and writes a single report with a description and a suggested fix for each issue.

> **Legal notice:** Only scan systems you own or have explicit written permission to test. Unauthorised scanning is illegal in most countries. The authors and contributors accept no responsibility for misuse.

## Features

- **Runs many tools from one command**: nmap, nikto, wapiti, whatweb, wafw00f, sslyze, dnsrecon, dirb, uniscan, xsser and more
- **Around 80 checks**, including web application firewall and load balancer detection, SSL/TLS weaknesses (Heartbleed, POODLE, FREAK, Logjam), open ports, DNS zone transfers, sub-domain discovery, open directories, and shallow XSS, SQLi, LFI, RFI and RCE indicators
- **Cross-checks findings** across several tools to help spot false positives
- **Severity levels**: critical, high, medium, low, informational
- **Definition and remediation** for every vulnerability found
- **Report and debug log** written to files after each scan
- **Skip any tool**, and press `Ctrl+C` to skip a slow test
- Lightweight: a single Python script with no extra Python dependencies

## Requirements

- Python 3.6+
- Linux. Kali or Parrot is preferred because the scanning tools come preinstalled; Ubuntu works if you install them yourself
- The tools you want to use must be available on your `PATH`. RapidScan checks at start-up and skips any that are missing

## Installation

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

Optionally install it as a command:

```bash
python3 -m pip install .
```

## Usage

```bash
python3 rapidscan.py example.com
```

| Option | Description |
|---|---|
| `-h`, `--help` | Show help |
| `-u`, `--update` | Update RapidScan |
| `-s TOOL`, `--skip TOOL` | Skip a tool (repeatable), e.g. `-s nmap -s nikto` |
| `-n`, `--nospinner` | Disable the loading spinner |

## Output

After a scan, two files are created in the same directory as the script:

| File | Contents |
|---|---|
| `rs.vul.<target>.<date>` | Vulnerability report with the output of the tools that found issues |
| `rs.dbg.<target>.<date>` | Debug log with the full output of every tool |

The terminal also prints a summary: checks run, checks skipped, vulnerabilities found and total time.

## Safe practice targets

Test on systems built for it:

```bash
# DVWA (Damn Vulnerable Web Application)
docker run --rm -p 80:80 vulnerables/web-dvwa
python3 rapidscan.py localhost
```

Other legal targets: OWASP Juice Shop, or `scanme.nmap.org`, which permits scanning.

## How it works

1. Checks which of the supported tools are installed and skips the rest.
2. Runs each tool's command against the target in a randomised order.
3. Searches each tool's output for known indicators of a vulnerability.
4. Records matches with their severity, definition and remediation.
5. Writes the report and debug log and prints a summary.

## Limitations

- It orchestrates existing tools; its accuracy depends on those tools.
- Results are keyword-based, so expect false positives and false negatives. Always verify findings manually.
- Tests run one after another (no parallel scanning), so a full scan can be slow.
- The report is plain text. A PDF report is not available.
- The provided `Dockerfile` uses old Kali repositories and may need updating.

## Roadmap

- [ ] HTML and JSON report output
- [ ] Parallel test execution
- [ ] OWASP Top 10 and CWE mapping for each finding
- [ ] Updated Dockerfile
- [ ] Automatic follow-up tools (for example `wpscan` when WordPress is detected)

## Contributing

1. Fork the repository
2. Create a branch: `git checkout -b my-feature`
3. Commit: `git commit -am "Add my feature"`
4. Push: `git push origin my-feature`
5. Open a pull request

## Credits and license

Based on [RapidScan](https://github.com/skavngr/rapidscan) by Shankar Narayana Damodaran (sh4nx0r). Released under the **GNU General Public License v2.0**; see [LICENSE](LICENSE). Modified versions must remain under the same license and keep this credit.
