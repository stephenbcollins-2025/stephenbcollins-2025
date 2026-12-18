### Hi, I'm Stephen Collins

**Cybersecurity and cloud security professional** in Nashville, TN. I build and operate security automation, cloud detections and GRC tooling, and I test what I build: a live webhook pipeline with a threat model and incident log, 10 ATT&CK-mapped Splunk rules with Sigma twins replayed against 37,000 recorded attack events, a Checkov-clean AWS baseline, a six-framework control crosswalk, and CI on every repo.

- **Focus:** SOC operations · cloud security (AWS) · detection engineering · GRC (NIST CSF 2.0, CIS, SOC 2, PCI DSS, HIPAA)
- **Certifications:** CompTIA Security+ (DoD 8570 IAT II) · CompTIA A+ · Google Cybersecurity Certificate
- **In progress:** AWS Solutions Architect Associate · CISSP track · B.S. Cybersecurity Management (MTSU)
- **Education:** University of Tennessee · Middle Tennessee State University · Vanderbilt University Cybersecurity Boot Camp, top of cohort
- **Background:** financial-services compliance (PCI DSS, SOX), fleet and physical security operations, enterprise customer success at Dell Technologies
- **Open to:** SOC analyst, cloud security, GRC and security engineering roles (remote or relocation)
- **Currently:** deploying the AWS baseline to a sandbox for evidence, replaying the remaining Splunk rules against brute-force and ransomware datasets, and studying for AWS SAA

---

### Featured projects

| Project | What it shows |
|---|---|
| [**market-intelligence-pipeline**](https://github.com/stephenbcollins-2025/market-intelligence-pipeline) | Serverless webhook pipeline I built and operate daily: 19 live feeds, fail-closed auth, a queue that ended dropped messages, a freshness watchdog and budget-aware scheduler. STRIDE threat model with residual risks, 12 blameless incident write-ups, 38 tests |
| [**aws-security-baseline**](https://github.com/stephenbcollins-2025/aws-security-baseline) | Terraform for CloudTrail, GuardDuty, AWS Config (15 rules), KMS and ATT&CK-mapped CloudWatch alarms; read-only boto3 auditor with 11 moto tests; four NIST 800-61 cloud incident playbooks; Checkov in CI (134 passed, 0 failed) and a script that captures live-account evidence |
| [**splunk-detections-mitre**](https://github.com/stephenbcollins-2025/splunk-detections-mitre) | 10 Splunk detections along the ransomware kill chain as detection-as-code, each with a Sigma version for other SIEMs; ATT&CK mapping, tuning notes, response runbooks; replayed against 37,364 events of recorded attacks (5 of 10 fire, the rest have synthetic tests), which found and fixed a missed PowerShell cradle; CI validates, converts and replays every rule |
| [**grc-starter-kit**](https://github.com/stephenbcollins-2025/grc-starter-kit) | NIST CSF 2.0 gap assessment, scored risk register, crosswalk across 6 frameworks (CSF, CIS, ISO 27001, SOC 2, PCI DSS, HIPAA), six policies, a scored vendor risk questionnaire, generated leadership report |
| [**security-ai-field-guide**](https://github.com/stephenbcollins-2025/security-ai-field-guide) · [site](https://stephenbcollins-2025.github.io/security-ai-field-guide/) | Cybersecurity and AI security study guide: prompt injection, OWASP Top 10 for LLM applications, NIST AI RMF, plus Linux, networking, GRC and blue-team commands, with a Sources section on every topic page |
| [**audiobook-pipeline**](https://github.com/stephenbcollins-2025/audiobook-pipeline) | Offline text-to-speech pipeline built with supply-chain controls: SHA-256-pinned model files, no-shell ffmpeg calls, pip-audit and gitleaks in CI; 27 tests. Used to produce the audio edition of a book I wrote |

### Toolbox

**Used in these repos:** Splunk SPL · Sigma · Terraform · AWS (IAM, CloudTrail, GuardDuty, Config, KMS, CloudWatch, EventBridge, SNS) · Python · boto3 · Checkov · MITRE ATT&CK · Google Apps Script · GitHub Actions<br>
**Lab experience:** Wireshark · Nessus · Burp Suite · Metasploit · Kali Linux · Active Directory · Azure AD · PowerShell · Bash · SQL<br>
**Frameworks:** NIST CSF 2.0 · NIST AI RMF · ISO 27001 · SOC 2 · PCI DSS · HIPAA · CIS Controls · OWASP Top 10 and LLM Top 10

### Connect

[LinkedIn](https://linkedin.com/in/stephen-b-collins) · StephenBCollins91@gmail.com
