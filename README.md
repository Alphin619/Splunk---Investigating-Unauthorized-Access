# Splunk - Investigating Unauthorized Access

## Objective
This project demonstrates how to search and analyze Linux authentication logs in Splunk to detect unauthorized access attempts.  
The goals include:

- Detect suspicious login behavior.
- Extract meaningful data from fields like `uid`, `paths`, and `status`.
- Identify potential indicators of compromise and privilege escalation attempts.

---

## Log Source
**Linux Auth Log Sample:**  
[Download Linux_UnAuthorized_Auditd_logs.json](https://github.com/0xrajneesh/90-Days-SOC-Challenge-Beginner/blob/main/Linux_UnAuthorized_Auditd_logs.json)  

- Saved as: `Linux_UnAuthorized_Auditd_logs.json`  
- Uploaded to Splunk  
- **Source type:** `_json`  
- **Index:** `main`  

Test search to confirm logs are searchable:
source="Linux_UnAuthorized_Auditd_logs.json" host="alphin-VirtualBox" index="main" sourcetype="_json"
<img width="1771" height="837" alt="Screenshot From 2025-12-05 14-43-53" src="https://github.com/user-attachments/assets/6f0dcab6-f63f-42ab-b474-dc5aab724272" />


## Action 1 - Total Successful Events

index="main" source="Linux_UnAuthorized_Auditd_logs.json" result=success
<img width="1771" height="837" alt="Screenshot From 2025-12-05 14-48-17" src="https://github.com/user-attachments/assets/d8787960-9824-48e0-93b7-611a88a9126f" />


    Total success events: 457

Remove duplicates to focus on unique events:
index="main" source="Linux_UnAuthorized_Auditd_logs.json" result=success | dedup host
<img width="1135" height="412" alt="Screenshot From 2025-12-05 14-52-14" src="https://github.com/user-attachments/assets/a4140bd6-2dcc-47a0-ac6a-20670d9cdd2d" />

## Action 2 - Most Common Events

index="main" source="Linux_UnAuthorized_Auditd_logs.json" event_type=AVC_DENIED
<img width="997" height="743" alt="Screenshot From 2025-12-05 14-54-24" src="https://github.com/user-attachments/assets/f80590cd-e1d4-47ac-a83f-1ad5df903ae4" />

    Most frequent event: AVC_DENIED (103 events)

Explanation: AVC_DENIED = Access Vector Cache Denied (SELinux blocked a process from performing an unauthorized action).

    Typical causes:

        Attempted execution of unauthorized commands

        Usage of unauthorized tools

        Misconfigured applications or user errors

## Action 3 - Identify File Paths Accessed Twice by UID 1010

index="main" sourcetype=_json uid=1010
| stats count by path
| where count==2
<img width="1783" height="323" alt="Screenshot From 2025-12-05 15-11-39" src="https://github.com/user-attachments/assets/d248f2ef-1924-4480-a0c4-6b2e95be5d9c" />

| File Path       | Meaning                  | Why Suspicious                                                                 |
|-----------------|--------------------------|-------------------------------------------------------------------------------|
| `/etc/crontab`  | System cron scheduler    | Attackers often modify cron jobs to maintain persistence (e.g., scheduled malware, reverse shells) |
| `/etc/passwd`   | User account database    | Reading is normal; modifying it is dangerous (can add users or escalate privileges) |
| `/usr/bin/wget` | File download tool       | Often used by attackers to download malware or scripts from external sources |
| `/var/log/syslog` | Main system log        | Reading or erasing logs can hide malicious activity or tampering              |


SOC Recommendations

    Disable user UID 1010 to prevent further unauthorized access.

    Check for alterations to critical files and system paths.

    Investigate signs of tampering and persistence mechanisms.

    Run a full vulnerability scan on the host.

    Check for privilege escalations stemming from this user.

---

Conclusion

In this lab, I learned how to investigate unauthorized access attempts using Splunk by analyzing authentication logs. I gained hands-on experience with SPL (Search Processing Language) to query login data, detect suspicious activity, and extract valuable insights.
This exercise helped me:

    Understand patterns of unauthorized access behavior.
    Use Splunk to identify high-risk user and IP combinations.
    Strengthen my skills in log analysis and incident investigation.
    
