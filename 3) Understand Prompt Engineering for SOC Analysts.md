# 🛡️ Understanding Prompt Engineering for SOC Analysts

> **Prompt Engineering is the process of designing clear, structured instructions that guide an AI model to produce useful, relevant, and accurate responses.**

In cybersecurity, analysts work with large amounts of security information, including logs, alerts, incidents, network traffic, and threat intelligence.

AI tools can help analyze this information, but the quality of their responses depends heavily on how we communicate with them.

A vague prompt may produce a vague answer. A well-structured prompt can produce a more focused investigation, useful analysis, and actionable recommendations.

---

# 1. 🧠 Prompt Design Fundamentals

## 1.1 What Is a Prompt?

A **prompt** is an instruction or input given to an AI model to generate a response.

It can contain:

- A question.
- A task description.
- Background information.
- Security logs or evidence.
- Expected output format.
- Rules and restrictions.

**Example:**

Weak prompt:

```text
Analyze this login.
```

Better prompt:

```text
Act as a SOC analyst.

Analyze the following authentication event.

Username: administrator
Source IP: 203.0.113.25
Event: Multiple failed login attempts
Target: VPN Gateway

Explain:
1. What happened?
2. Why might this be suspicious?
3. What additional evidence is required?
4. What investigation steps should be followed?

Separate confirmed facts from assumptions.
Do not declare a compromise without sufficient evidence.
```

The second prompt gives the AI a clear task, context, and expected output.

## 1.2 Why Is Prompt Engineering Important in SOC?

SOC analysts use AI for several activities:

| SOC Activity | How Prompt Engineering Helps |
|---|---|
| Alert Triage | Helps classify and understand security alerts. |
| Threat Investigation | Guides the AI through a structured investigation. |
| Log Analysis | Helps identify patterns and suspicious events. |
| Incident Response | Helps organize response procedures. |
| Threat Hunting | Helps develop hunting hypotheses and queries. |
| Threat Intelligence | Helps analyze and organize IOCs. |
| Incident Reporting | Helps generate structured reports. |

A well-designed prompt reduces ambiguity and makes AI responses easier to review.

However, a good prompt does not guarantee a correct answer. The model can still make mistakes.

## 1.3 Components of a Good Prompt

A useful SOC prompt usually contains six important components.

| Component | Meaning | Example |
|---|---|---|
| Role | Defines the AI's perspective. | Act as a SOC analyst. |
| Task | Explains what to do. | Investigate this alert. |
| Context | Provides relevant background. | This is a Windows domain environment. |
| Data | Supplies evidence. | Authentication logs. |
| Constraints | Defines limitations. | Do not assume compromise. |
| Output Format | Defines how the answer should look. | Return a table with findings and recommendations. |

### The R-T-C-D-C-O Framework

You can remember these components using:

- **R – Role**
- **T – Task**
- **C – Context**
- **D – Data**
- **C – Constraints**
- **O – Output Format**

This is a practical learning framework, not a mandatory industry standard.

### Example: Applying the Framework

```text
ROLE:
Act as an experienced SOC analyst.

TASK:
Investigate suspicious authentication activity.

CONTEXT:
The organization uses Active Directory and
a company VPN.

DATA:
Username: admin
Source IP: 203.0.113.25
Failed attempts: 15
Successful logins: 1
Time: 09:00 - 09:10 UTC

CONSTRAINTS:
- Do not assume the account is compromised.
- Separate facts from assumptions.
- Identify missing evidence.
- Do not invent log entries.

OUTPUT:
Provide:
1. Incident summary.
2. Suspicious observations.
3. Possible explanations.
4. Additional evidence required.
5. Recommended investigation steps.
```

This prompt provides enough structure for a focused investigation.

## 1.4 Characteristics of an Effective Prompt

### A. Clear and Specific

Avoid vague instructions.

Weak:

```text
Check these logs.
```

Better:

```text
Identify repeated authentication failures,
successful logins after failures, unusual
source addresses, and suspicious account activity.
```

### B. Provide Relevant Context

AI needs context to interpret security events.

For example:

A login from a new country might be suspicious for an employee who normally works locally.

But it might be normal for an employee who travels frequently.

Providing the environment's context helps the AI produce more relevant analysis.

### C. Supply Relevant Data

A prompt should include the evidence needed for the task.

Examples:

- Timestamp.
- Username.
- Source IP.
- Destination IP.
- Event ID.
- Process name.
- File hash.
- Alert severity.
- Relevant network activity.

Do not provide passwords, API keys, tokens, or unnecessary personal information.

### D. Set Constraints

Constraints prevent the AI from making unsupported conclusions.

Examples:

```text
Do not invent evidence.

Do not assume that a failed login indicates
a successful attack.

Clearly distinguish facts from hypotheses.

Identify missing information.

Do not recommend destructive actions
without explaining the risks.
```

### E. Specify the Output Format

You can request:

- Tables.
- Bullet points.
- JSON.
- Incident reports.
- Investigation checklists.
- Timeline summaries.
- SIEM queries.

Example:

```text
Return the findings in a table with:

Finding | Evidence | Risk | Recommended Action
```

## 1.5 Weak Prompts vs Strong Prompts

| Weak Prompt | Strong Prompt |
|---|---|
| Analyze this IP. | Explain how to investigate this IP using trusted threat intelligence and internal network logs. |
| Check this log. | Identify suspicious authentication patterns and explain the evidence supporting each finding. |
| Find malware. | Review the supplied file metadata and sandbox results for indicators of potentially malicious behavior. |
| Investigate this incident. | Build an incident timeline, identify confirmed evidence, list missing information, and recommend investigation steps. |
| Find attacks. | Develop a threat-hunting hypothesis for possible credential abuse and suggest relevant log sources and detection queries. |

## 1.6 Important Prompt Engineering Concepts

### Zero-Shot Prompting

Giving an AI a task without providing examples.

```text
Explain the difference between
brute-force attacks and credential stuffing.
```

### Few-Shot Prompting

Providing a few examples to show the AI the expected pattern.

```text
Classify these security events.

Example 1:
Event: Multiple failed logins from one IP.
Classification: Potential brute-force activity.

Example 2:
Event: One user authenticates from two
unexpected locations.
Classification: Potential account misuse.

Now classify the following event:
Event: Repeated failed logins followed
by a successful login.
```

The examples guide the model's response, but they do not establish that the classification is correct.

### Chain-of-Thought and Step-by-Step Analysis

For complex tasks, analysts can ask the AI to provide a structured explanation of its conclusions.

Example:

```text
Analyze the alert systematically.

Show:
1. Relevant evidence.
2. Possible explanations.
3. Uncertainties.
4. Additional evidence required.
5. Final assessment.
```

The goal is to receive an auditable explanation of the result, not simply an unsupported conclusion.

### Structured Output

Structured output makes AI results easier to review and process.

Example:

```json
{
  "alert_type": "Authentication anomaly",
  "severity": "Undetermined",
  "confirmed_facts": [
    "15 failed login attempts",
    "1 successful login"
  ],
  "possible_explanations": [
    "Password guessing",
    "Legitimate user login errors"
  ],
  "missing_evidence": [
    "MFA status",
    "User login history",
    "VPN session details"
  ],
  "recommended_action": "Investigate further"
}
```

The output is only an example. An AI-generated JSON response must still be checked for accuracy and schema validity.

---

# 2. 🔍 Threat Investigation Prompts

## 2.1 What Is Threat Investigation?

Threat investigation is the process of examining suspicious security events to determine:

- What happened?
- Which systems or accounts were involved?
- Whether malicious activity occurred.
- How the activity happened.
- What impact it may have caused.
- What additional evidence is required.

SOC analysts investigate different types of threats, including:

- Unauthorized access.
- Malware infections.
- Phishing attacks.
- Brute-force attacks.
- Privilege escalation.
- Suspicious network connections.
- Data exfiltration.
- Lateral movement.

AI can assist by organizing evidence, explaining suspicious behavior, and suggesting investigation steps.

## 2.2 Structure of a Threat Investigation Prompt

A good threat investigation prompt should contain:

1. Incident context.
2. Available evidence.
3. Investigation questions.
4. Constraints.
5. Expected output.

### Example: Suspicious Login Investigation

Scenario:

An administrator account has experienced repeated failed logins followed by a successful login.

Prompt:

```text
Act as a SOC threat investigation assistant.

Investigate the following authentication activity.

Account: administrator
Source IP: 203.0.113.25
Failed logins: 20
Successful logins: 1
Target: Company VPN

Analyze:

1. Summarize the activity.
2. Identify suspicious observations.
3. Explain possible attack scenarios.
4. Identify evidence needed to confirm or
   reject those scenarios.
5. Suggest relevant security logs to collect.
6. Recommend investigation steps.

Constraints:
- Do not assume a successful compromise.
- Separate facts from assumptions.
- Do not invent evidence.
- Explain the confidence and limitations
  of each conclusion.
```

### What Should the AI Help Identify?

| Investigation Area | What to Check |
|---|---|
| Authentication | Failed and successful login events. |
| Account Activity | Recent account changes and permissions. |
| Source IP | Reputation and historical activity. |
| MFA | Whether MFA was completed or bypassed. |
| VPN | Session details and connection history. |
| Endpoint | Activity on the user's device. |
| Network | Related connections and unusual traffic. |

## 2.3 Malware Investigation Prompt

Scenario:

An endpoint detection system reports a suspicious executable.

Prompt:

```text
Act as a malware investigation assistant.

Analyze the following available information.

Filename: update_service.exe
File Hash: [REDACTED_SAMPLE_HASH]
Detection: Suspicious executable
Source: User download folder
Endpoint: WORKSTATION-01

Explain:

1. What the alert indicates.
2. What file metadata should be examined.
3. Which sandbox results would be useful.
4. What possible malicious behaviors to investigate.
5. What additional evidence is required.
6. Recommended safe investigation steps.

Do not declare the file malicious or harmless
based only on its filename.
```

The analyst can use the AI's suggestions to organize further analysis using approved tools and isolated environments.

## 2.4 Phishing Investigation Prompt

```text
Act as a SOC phishing investigation assistant.

Analyze the following reported email.

Sender: security-alert@example.invalid
Subject: Urgent Account Verification
Message: Your account will be disabled.
Click the link below to verify your password.

Investigate:

1. Suspicious language.
2. Possible social engineering techniques.
3. Sender authentication information to check.
4. URL and domain indicators.
5. Email header information required.
6. Recommended containment and investigation steps.

Separate observed facts from assumptions.
Do not open or execute suspicious links.
```

The analyst should examine the original email headers, sender authentication results, URLs, and relevant email security logs.

## 2.5 Network Threat Investigation Prompt

```text
Act as a network security investigation assistant.

Analyze the following network alert.

Source IP: 192.0.2.15
Destination IP: 198.51.100.20
Protocol: TCP
Destination Port: 4444
Connection Attempts: 150
Time Period: 5 minutes

Identify:

1. What the network activity represents.
2. Why it might be suspicious.
3. Possible explanations.
4. Additional network evidence required.
5. Useful Wireshark or firewall log fields.
6. Recommended investigation steps.

Do not classify the activity as malicious
based only on the destination port.
```

This is useful because unusual ports do not automatically indicate malicious activity.

---

# 3. 📊 Log Analysis Prompts

## 3.1 What Is Log Analysis?

Log analysis is the process of examining recorded events generated by systems, applications, network devices, and security tools.

Logs help security analysts understand what happened in an environment.

Common log sources include:

| Log Source | Information |
|---|---|
| Windows Event Logs | Authentication, account changes, process and system events. |
| Linux Logs | Authentication, system activity, services and processes. |
| Firewall Logs | Allowed and blocked network traffic. |
| Web Server Logs | HTTP requests, responses and client activity. |
| DNS Logs | Domain lookup activity. |
| VPN Logs | Remote connection and authentication activity. |
| EDR Logs | Endpoint processes and security events. |
| Cloud Audit Logs | Cloud account and resource activities. |

## 3.2 Why Use AI for Log Analysis?

Large organizations generate enormous volumes of logs.

Manually examining every entry is time-consuming.

AI can assist with:

- Summarizing large log collections.
- Identifying repeated events.
- Recognizing unusual sequences.
- Grouping related activities.
- Explaining technical event fields.
- Suggesting additional logs to investigate.

AI should not replace dedicated log-processing and detection systems. It is an additional analysis layer.

## 3.3 Authentication Log Analysis

Consider these sample logs:

```text
2026-12-29 09:00:01
User: john
Event: Login Failed
Source: 203.0.113.25

2026-12-29 09:00:05
User: john
Event: Login Failed
Source: 203.0.113.25

2026-12-29 09:00:10
User: john
Event: Login Failed
Source: 203.0.113.25

2026-12-29 09:01:00
User: john
Event: Login Successful
Source: 203.0.113.25
```

Prompt:

```text
Act as a SOC log analysis assistant.

Analyze these authentication logs.

Identify:

1. Event sequence.
2. Repeated activities.
3. Potentially suspicious patterns.
4. Possible explanations.
5. Additional logs required.
6. Recommended investigation steps.

Present the results in a table.

Separate confirmed events from possible
interpretations.

Do not assume an account compromise.
```

Possible observations:

- Three failed login attempts occurred.
- A successful login followed.
- All events came from the same source address.
- Further investigation is required.

Possible explanations include legitimate password errors, password guessing, or another authentication issue.

The supplied events alone do not establish which explanation is correct.

## 3.4 Windows Event Log Analysis

Windows records security-related events in the Windows Event Log.

Some useful Security Event IDs include:

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Account logoff |
| 4648 | Logon using explicit credentials |
| 4672 | Special privileges assigned to a new logon |
| 4720 | User account created |
| 4728 | Member added to a security-enabled global group |
| 4732 | Member added to a security-enabled local group |
| 4740 | User account locked out |
| 1102 | Security audit log cleared |

These event IDs provide useful investigation evidence, but their meaning depends on the surrounding context and event fields.

### Example Prompt

```text
Act as a Windows security log analyst.

Analyze the following Windows Security Event IDs:

4625
4625
4625
4624
4672

Explain:

1. What each event ID represents.
2. How the events may be related.
3. What suspicious behavior might be present.
4. Which event fields should be examined.
5. What additional evidence is required.

Do not conclude that privilege abuse occurred
without supporting evidence.
```

## 3.5 Linux Log Analysis

Linux systems store authentication and system information in different log files depending on the distribution and logging configuration.

Common locations include:

| Log | Purpose |
|---|---|
| `/var/log/auth.log` | Authentication events on Debian-based systems. |
| `/var/log/secure` | Authentication events on many Red Hat-based systems. |
| `/var/log/syslog` | General system messages on some distributions. |
| `/var/log/messages` | General system messages on some distributions. |
| `journalctl` | Access to systemd journal records. |

Example prompt:

```text
Analyze the following Linux authentication logs.

Identify:
1. Failed SSH login attempts.
2. Successful SSH logins.
3. Repeated source addresses.
4. Unusual account activity.
5. Additional evidence required.

Explain which observations are confirmed
and which require further investigation.
```

Useful Linux commands for collecting logs:

```bash
# View authentication logs on Debian-based systems
sudo tail -n 100 /var/log/auth.log

# View authentication logs on many Red Hat-based systems
sudo tail -n 100 /var/log/secure

# View recent system journal entries
sudo journalctl -n 100

# View SSH-related journal entries
sudo journalctl -u ssh
```

Log locations and service names can vary by distribution.

## 3.6 Network Log Analysis

Network logs can reveal:

- Unexpected outbound connections.
- Repeated connection attempts.
- Unusual DNS queries.
- Connections to suspicious destinations.
- Unexpected traffic between internal systems.
- Possible data transfer anomalies.

Example prompt:

```text
Analyze the following firewall log data.

Identify:
1. Allowed and blocked connections.
2. Repeated connection attempts.
3. Unusual destination ports.
4. Unexpected outbound traffic.
5. Possible security concerns.
6. Additional evidence required.

Do not classify traffic as malicious
based only on port numbers.
```

Useful network investigation tools include:

- Wireshark.
- Zeek.
- tcpdump.
- Firewall dashboards.
- SIEM platforms.

## 3.7 Prompt for Multiple Log Sources

A more advanced SOC investigation may require correlating multiple log sources.

```text
Act as a SOC log correlation assistant.

I will provide authentication, endpoint,
firewall, and DNS logs.

Your task:

1. Build a unified event timeline.
2. Identify events involving the same user,
   host, or source address.
3. Highlight unusual sequences.
4. Identify possible relationships between events.
5. List missing evidence.
6. Recommend investigation steps.

Rules:
- Use timestamps carefully.
- Consider time zone differences.
- Do not assume events are related merely
  because they occurred close together.
- Do not invent missing events.
- Clearly identify uncertain conclusions.

Return:
- Timeline
- Related events
- Findings
- Missing evidence
- Recommendations
```

**Important:** Correlation is not automatically causation. Two events involving the same IP address or occurring close together may not be related.

---

# 4. 🚨 Incident Response Prompts

## 4.1 What Is Incident Response?

Incident response is the organized process of identifying, investigating, containing, removing, and recovering from cybersecurity incidents.

Examples of security incidents:

- Malware infection.
- Ransomware attack.
- Account compromise.
- Data breach.
- Unauthorized access.
- Phishing attack.
- Server compromise.

AI can assist incident responders by organizing information, suggesting actions, and generating documentation.

## 4.2 Incident Response Lifecycle

A commonly used incident response model is described in NIST guidance.

The traditional NIST SP 800-61 Rev. 2 lifecycle includes:

```text
Preparation
     |
     v
Detection and Analysis
     |
     v
Containment, Eradication
and Recovery
     |
     v
Post-Incident Activity
```

This is a simplified representation. Real incident response is iterative, and activities may overlap.

## 4.3 Preparation Prompt

Before an incident occurs, organizations need response procedures and plans.

Example:

```text
Act as a cybersecurity incident response assistant.

Help create an incident response preparation checklist.

Include:

1. Required security tools.
2. Incident response team responsibilities.
3. Communication procedures.
4. Backup and recovery requirements.
5. Evidence preservation procedures.
6. Escalation procedures.

Organize the checklist by priority.
```

## 4.4 Detection and Analysis Prompt

Scenario:

An endpoint security tool detects suspicious activity on an employee workstation.

Prompt:

```text
Act as a SOC incident response assistant.

Incident:
A workstation generated an alert for
suspicious executable activity.

Available information:
Hostname: WORKSTATION-01
User: john
Alert: Suspicious executable
Detection Source: EDR
Status: Under investigation

Analyze:

1. Summarize the incident.
2. Identify confirmed facts.
3. List possible security concerns.
4. Identify missing evidence.
5. Suggest investigation steps.
6. Recommend appropriate escalation criteria.

Do not declare a malware infection
without sufficient evidence.
```

## 4.5 Containment Prompt

Containment means limiting the spread or impact of a security incident.

Examples:

- Isolating an infected endpoint.
- Disabling a compromised account.
- Blocking a confirmed malicious destination.
- Restricting suspicious network access.

Prompt:

```text
Act as an incident response assistant.

A workstation may be compromised.

Recommend possible containment options.

For each option, explain:
1. Purpose.
2. Expected security benefit.
3. Operational impact.
4. Risks.
5. Evidence or approval required.

Do not execute any action.
Do not recommend disruptive containment
without considering business impact.
```

AI can help compare options, but containment decisions must follow the organization's incident response procedures.

## 4.6 Eradication and Recovery Prompt

Eradication removes the cause of the incident.

Recovery restores systems to normal and verifies that they are safe to operate.

Prompt:

```text
Act as an incident response assistant.

A workstation has been confirmed to contain malware.

Create an eradication and recovery checklist.

Include:
1. Malware removal considerations.
2. Credential reset requirements.
3. System integrity verification.
4. Patch and configuration review.
5. Backup restoration considerations.
6. Monitoring after recovery.
7. Recovery validation.

Do not assume that deleting the suspicious
file alone completely removes the threat.
```

This is important because malware may create persistence mechanisms, steal credentials, or modify other system components.

## 4.7 Incident Reporting Prompt

Incident reports communicate what happened, what was affected, and what actions were taken.

Prompt:

```text
Act as a professional SOC incident report writer.

Generate a report using only the information provided.

Include:

1. Incident ID.
2. Incident title.
3. Executive summary.
4. Incident timeline.
5. Affected assets.
6. Confirmed evidence.
7. Investigation findings.
8. Actions taken.
9. Business impact.
10. Current status.
11. Recommendations.
12. Lessons learned.

Rules:
- Do not invent missing information.
- Clearly label unconfirmed findings.
- Use professional language.
- Identify missing information.
```

## 4.8 Incident Severity Assessment Prompt

AI can help organize severity assessment, but the final classification should follow the organization's incident severity policy.

Prompt:

```text
Assess the potential severity of this incident.

Consider:
- Number of affected systems.
- Type of data involved.
- Privileges of affected accounts.
- Business impact.
- Availability impact.
- Evidence of unauthorized access.
- Possibility of further spread.

Explain:
1. Potential severity.
2. Evidence supporting the assessment.
3. Missing information.
4. Factors that could increase or decrease severity.

Do not assign a definitive severity
when the available evidence is insufficient.
```

---

# 5. 🎯 Threat Hunting Prompts

## 5.1 What Is Threat Hunting?

**Threat hunting** is the proactive process of searching for hidden or undetected threats within an organization's environment.

Traditional security monitoring often depends on predefined alerts and detection rules.

Threat hunting goes further by asking:

- What if an attacker is already inside the network?
- What suspicious activities might not trigger existing alerts?
- Are there signs of unauthorized access?
- Are attackers moving between systems?
- Is someone abusing legitimate credentials?

Threat hunting is not limited to investigating existing alerts. It can begin with a hypothesis.

## 5.2 Threat Hunting vs Alert Investigation

| Alert Investigation | Threat Hunting |
|---|---|
| Usually starts with an alert. | Often starts with a hypothesis or question. |
| Reactive investigation. | Proactive investigation. |
| Focuses on a specific detected event. | Searches for potentially hidden threats. |
| Uses available alert evidence. | May explore broader datasets. |
| Determines whether an alert is valid. | Searches for suspicious activity that may not have triggered an alert. |

Both activities are important in a SOC.

## 5.3 What Is a Threat Hunting Hypothesis?

A threat hunting hypothesis is an assumption about possible malicious activity that an analyst wants to investigate using evidence.

Example:

```text
Hypothesis:

An attacker may be using compromised
employee credentials to access internal systems.
```

The analyst then identifies evidence that could support or reject the hypothesis.

Possible evidence:

- Unusual login times.
- New source addresses.
- Unexpected authentication patterns.
- Unusual access to sensitive resources.
- Suspicious account changes.
- Unexpected remote sessions.

A hypothesis is not proof of an attack.

## 5.4 Threat Hunting Prompt Structure

A useful threat hunting prompt should include:

1. Environment details.
2. Threat hypothesis.
3. Relevant log sources.
4. Investigation questions.
5. Detection logic or queries.
6. Expected output.
7. Validation requirements.

## 5.5 Credential Abuse Hunting

Hypothesis:

An attacker may be using stolen credentials to access company accounts.

Prompt:

```text
Act as a threat hunting assistant.

Environment:
A company uses Windows Active Directory,
VPN access, and centralized authentication logs.

Hypothesis:
An attacker may be using compromised
employee credentials.

Develop a threat hunting plan.

Include:

1. Relevant log sources.
2. Suspicious behaviors to search for.
3. Useful Windows Event IDs.
4. Possible SIEM queries.
5. Evidence that could support the hypothesis.
6. Evidence that could reject the hypothesis.
7. Investigation and escalation steps.

Do not assume that suspicious behavior
proves credential compromise.
```

## 5.6 Lateral Movement Hunting

**Lateral movement** occurs when an attacker moves from one compromised system to other systems within an environment.

Example:

An attacker compromises an employee workstation and attempts to access an internal server.

Prompt:

```text
Act as a threat hunting assistant.

Hypothesis:
An attacker may be moving laterally
between internal Windows systems.

Suggest:

1. Relevant Windows log sources.
2. Suspicious authentication patterns.
3. Remote access activities to investigate.
4. Useful event IDs.
5. Possible SIEM detection queries.
6. Evidence required to validate findings.
7. Possible false-positive scenarios.

Separate normal administrative activity
from potentially suspicious behavior.
```

## 5.7 PowerShell Activity Hunting

PowerShell is a legitimate Windows administration tool, but attackers can also misuse it.

Prompt:

```text
Act as a threat hunting assistant.

Hypothesis:
PowerShell may be used for suspicious
script execution in the organization.

Create a hunting plan.

Include:

1. Relevant Windows log sources.
2. Suspicious PowerShell behaviors.
3. Useful event IDs.
4. Important command-line fields.
5. Example SIEM queries.
6. Possible false positives.
7. Additional evidence required.

Do not classify all PowerShell activity
as malicious.
```

Useful Windows event sources include:

| Event Source | Purpose |
|---|---|
| Security Event ID 4688 | Process creation, when appropriate auditing is enabled. |
| PowerShell Event ID 4104 | Script block logging, when enabled. |
| PowerShell Event ID 4103 | Module logging, when enabled. |

These events are useful only when the relevant logging and auditing configurations are enabled.

## 5.8 AI-Assisted SIEM Query Generation

SIEM platforms allow analysts to search and correlate security data.

Examples include:

- Microsoft Sentinel.
- Splunk.
- Elastic Security.
- Google Security Operations.

An AI assistant can help draft queries based on a hunting hypothesis.

Example prompt:

```text
Create a Microsoft Sentinel KQL query
to identify repeated failed logins.

Requirements:
- Group events by account and source IP.
- Count failed authentication attempts.
- Filter groups with more than 10 failures.
- Explain each part of the query.
- State assumptions about the table
  and field names.

Do not invent unavailable fields.
```

An example query might be:

```kusto
SecurityEvent
| where EventID == 4625
| summarize FailedAttempts = count()
    by Account, IpAddress, bin(TimeGenerated, 10m)
| where FailedAttempts > 10
| order by FailedAttempts desc
```

**Important:** This query assumes the `SecurityEvent` table contains the specified fields and that Windows security events are being collected. Actual schemas and field names may differ.

The analyst should validate the query in a test environment before using it operationally.

## 5.9 ATT&CK-Informed Threat Hunting

The MITRE ATT&CK framework describes adversary tactics and techniques based on observed attack behavior.

It helps analysts understand how attackers may operate.

Examples:

| ATT&CK Tactic | Meaning |
|---|---|
| Initial Access | Gaining entry into an environment. |
| Execution | Running malicious code. |
| Persistence | Maintaining access. |
| Privilege Escalation | Obtaining higher permissions. |
| Defense Evasion | Avoiding security detection. |
| Credential Access | Obtaining credentials. |
| Discovery | Learning about the environment. |
| Lateral Movement | Moving between systems. |
| Exfiltration | Stealing or transferring data outside the environment. |

A copilot can help map observed behaviors to possible ATT&CK techniques.

Example prompt:

```text
Analyze the following observed behavior.

A user account authenticated to multiple
internal systems shortly after a suspicious
login event.

Suggest relevant MITRE ATT&CK tactics
and possible techniques.

For each suggestion:
1. Explain the relationship.
2. Identify supporting evidence.
3. Identify missing evidence.
4. Explain possible legitimate explanations.

Do not assign techniques based only
on superficial similarities.
```

ATT&CK mappings are investigative aids, not proof that an attacker used a particular technique.

---

# 6. 🔐 Best Practices for SOC Prompt Engineering

## 6.1 Protect Sensitive Information

Never casually paste the following into an unapproved AI service:

- Passwords.
- API keys.
- Authentication tokens.
- Private keys.
- Customer records.
- Personally identifiable information.
- Confidential incident details.
- Internal network configurations.

Use approved AI platforms and follow organizational data-handling policies.

Replace sensitive values with placeholders where possible.

Example:

```text
Username: USER_001
Internal Host: HOST_001
Source IP: [REDACTED]
API Key: [REMOVED]
```

## 6.2 Separate Facts from Assumptions

Always instruct the AI to distinguish:

- Confirmed evidence.
- Possible explanations.
- Unverified assumptions.
- Missing information.
- Recommended actions.

This reduces the risk of treating speculation as fact.

## 6.3 Avoid Overloading Prompts

Do not combine too many unrelated tasks into one prompt.

Instead of asking an AI to investigate malware, analyze network traffic, assess IAM permissions, and generate a compliance report simultaneously, divide the work into stages.

For example:

1. Analyze the alert.
2. Identify missing evidence.
3. Investigate related logs.
4. Evaluate possible impact.
5. Generate the incident report.

This makes the results easier to verify.

## 6.4 Validate AI-Generated Queries

AI can generate incorrect SIEM queries.

Before using a query:

1. Verify the query syntax.
2. Check table and field names.
3. Understand the filtering logic.
4. Test it against known sample data.
5. Check whether the results make sense.
6. Review performance and permissions.

## 6.5 Never Blindly Execute AI Recommendations

An AI assistant might suggest:

- Disabling a user account.
- Blocking a network address.
- Isolating a server.
- Deleting a file.
- Changing firewall rules.

Before executing such actions, verify the evidence, assess operational impact, and obtain appropriate authorization.

## 6.6 Maintain Evidence and Auditability

For important investigations, retain:

- Original log records.
- Alert identifiers.
- Timestamps and time zones.
- Investigation notes.
- AI-generated recommendations.
- Human validation results.
- Approved actions.
- Final incident conclusions.

AI-generated summaries should never replace the original evidence.

---

# 7. 🧪 Hands-on Practical Tasks

The best way to understand prompt engineering is to practice writing and improving prompts.

You can use an approved AI assistant and sample logs for these exercises. Do not connect an AI assistant to production security systems or provide real sensitive company data.

## Task 1: Improve a Weak Prompt

Start with this weak prompt:

```text
Check this log and tell me if it is hacking.
```

Your task:

Rewrite it using the R-T-C-D-C-O framework.

Your improved prompt should include:

- Role.
- Task.
- Context.
- Data.
- Constraints.
- Output format.

**Goal:** Learn how to turn vague instructions into structured security tasks.

## Task 2: Threat Investigation

Analyze this scenario:

```text
Account: admin
Failed Logins: 18
Successful Logins: 1
Source IP: 203.0.113.25
Target: VPN
MFA Status: Unknown
```

Write a prompt that asks AI to:

1. Investigate the activity.
2. Identify suspicious observations.
3. Explain possible attack scenarios.
4. Identify missing evidence.
5. Recommend investigation steps.

**Goal:** Learn how to design threat investigation prompts.

## Task 3: Log Analysis

Use these logs:

```text
09:00:01 - User admin - Login Failed
09:00:05 - User admin - Login Failed
09:00:09 - User admin - Login Failed
09:01:10 - User admin - Login Successful
09:02:30 - User admin - Password Changed
09:05:00 - User admin - New Account Created
```

Write a prompt that asks AI to:

- Build an event timeline.
- Identify unusual activity.
- Explain possible relationships.
- Identify additional logs required.
- Separate facts from assumptions.

**Goal:** Learn to use AI for structured log analysis.

## Task 4: Incident Response

Scenario:

An endpoint security tool reports a suspicious executable on an employee workstation.

Write a prompt asking AI to prepare an incident response plan covering:

- Detection and analysis.
- Containment.
- Eradication.
- Recovery.
- Post-incident activities.

Ask AI to explain risks and approval requirements for disruptive actions.

**Goal:** Learn how AI can assist incident response.

## Task 5: Threat Hunting

Scenario:

You suspect that compromised credentials may be used to access multiple internal systems.

Write a prompt asking AI to create a threat hunting plan.

Include:

- Hunting hypothesis.
- Relevant log sources.
- Suspicious behaviors.
- Useful Windows Event IDs.
- SIEM query suggestions.
- False-positive possibilities.
- Evidence needed to validate the hypothesis.

**Goal:** Learn to design proactive threat hunting prompts.

---

# 8. 📚 Quick Revision

| Topic | Key Concept |
|---|---|
| Prompt Engineering | Designing instructions to guide AI responses. |
| Prompt | Input or instruction provided to an AI model. |
| Role | Defines the AI's perspective. |
| Task | Explains what the AI should do. |
| Context | Provides background information. |
| Data | Supplies evidence for analysis. |
| Constraints | Defines limitations and rules. |
| Output Format | Specifies the expected response structure. |
| Zero-Shot | Asking a question without examples. |
| Few-Shot | Providing examples to guide the response. |
| Threat Investigation | Examining suspicious activity and evidence. |
| Log Analysis | Identifying patterns and understanding recorded events. |
| Incident Response | Managing and recovering from security incidents. |
| Threat Hunting | Proactively searching for hidden threats. |
| SIEM Query Generation | Using AI to draft security search queries. |
| Human Validation | Verifying AI results before acting. |

---

# 9. 🎯 Key Takeaways

1. Prompt engineering helps SOC analysts communicate effectively with AI systems.
2. A good prompt includes a clear role, task, context, data, constraints, and output format.
3. Specific prompts generally produce more useful responses than vague instructions.
4. Threat investigation prompts help organize evidence and guide investigations.
5. Log analysis prompts help summarize events and identify suspicious patterns.
6. Incident response prompts help organize detection, containment, eradication, recovery, and reporting activities.
7. Threat hunting prompts help analysts develop hypotheses and search for hidden threats.
8. AI can assist with SIEM query generation, but queries must be validated.
9. Sensitive information must be protected when interacting with AI systems.
10. AI-generated findings are not automatically correct. Human analysts must validate the evidence.

---

# 10. 🧠 Active Recall — Test Your Understanding

Try answering these questions without looking at the notes.

### Basic Questions

1. What is prompt engineering?
2. What is a prompt?
3. Why is prompt engineering useful for SOC analysts?
4. What are the six components of the R-T-C-D-C-O framework?
5. What is zero-shot prompting?
6. What is few-shot prompting?

### Intermediate Questions

7. What is the difference between a weak prompt and a strong prompt?
8. Why should prompts include constraints?
9. How can AI assist with threat investigations?
10. How can AI help analyze Windows Event Logs?
11. What is the difference between incident response and threat hunting?
12. How can AI assist with SIEM query generation?
13. Why should AI-generated queries be tested before operational use?

### Scenario-Based Questions

14. An AI assistant identifies a login from another country as malicious. What additional information should an analyst collect?

15. An analyst asks AI to investigate a security incident but provides no logs, timestamps, or system details. Why might the response be unreliable?

16. AI generates a KQL query using a field that does not exist in the organization's SIEM table. What should the analyst do?

17. A threat hunting prompt asks AI to identify lateral movement, but the supplied logs only contain failed login events. Can AI confirm lateral movement? Explain.

18. An analyst pastes an actual API key into an unapproved AI platform. What is the security concern?

19. Why should an analyst preserve original logs even after generating an AI incident summary?

<details>
<summary>✅ Show Answers</summary>

1. The process of designing clear and structured instructions to guide AI responses.
2. An instruction or input given to an AI model.
3. It helps analysts obtain more relevant, structured, and useful AI assistance.
4. Role, Task, Context, Data, Constraints, Output Format.
5. Asking an AI to perform a task without providing examples.
6. Providing examples to guide the AI's response.
7. A strong prompt provides specific instructions, relevant context, evidence, constraints, and an expected output.
8. Constraints reduce unsupported assumptions, irrelevant recommendations, and potentially unsafe outputs.
9. By organizing evidence, identifying suspicious observations, suggesting additional logs, and recommending investigation steps.
10. By explaining event IDs, identifying patterns, correlating events, and suggesting additional evidence.
11. Incident response manages a detected or suspected incident, while threat hunting proactively searches for potentially hidden threats.
12. By translating investigation requirements into draft SIEM queries and explaining their logic.
13. Because AI may generate invalid syntax, incorrect field names, or queries that do not match the actual environment.
14. Login history, travel status, VPN usage, device details, MFA events, and related authentication logs.
15. The AI lacks enough context and evidence, so it may generate generic or unsupported conclusions.
16. Check the actual schema, correct the field name, test the query, and validate its results.
17. No. Failed login events alone do not establish lateral movement. Additional authentication, endpoint, and network evidence is required.
18. The key may be exposed, allowing unauthorized parties to access systems or services. It should be treated as compromised and handled according to the organization's credential-rotation procedure.
19. Original logs are the primary evidence. AI summaries may omit details or contain errors and cannot replace the original records.

</details>

---

> 🛡️ **SOC Analyst Mindset:** A good analyst does not simply ask AI questions. A good analyst knows what evidence to provide, what questions to ask, what limitations to consider, and how to verify the answers. Prompt engineering makes AI a more useful investigation assistant—but evidence and human judgment remain essential.
