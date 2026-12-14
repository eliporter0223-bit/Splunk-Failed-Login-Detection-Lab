# Splunk Failed Login Detection Lab

A hands-on Splunk security monitoring project that analyzes Windows authentication logs, detects repeated failed logins, and identifies successful logins that happen after multiple failures.

## Project Overview

For this project, I built a small SIEM lab using Splunk Enterprise on Windows Server 2025.

I configured Splunk to monitor the local Windows Security event log and used SPL searches to investigate authentication activity.

I then built a dashboard and an alert for suspicious login behavior.

## What I Built

- Windows Server 2025 virtual machine using Hyper-V
- Splunk Enterprise SIEM environment
- Windows Security event log monitoring
- Failed login detection using Event ID 4625
- Successful login monitoring using Event ID 4624
- Failed login analysis by account
- Failed login activity over time
- Successful vs failed login comparison
- Detection for repeated failed logins followed by a successful login
- Scheduled Splunk alert that checks for suspicious login behavior
- Splunk dashboard for monitoring authentication activity

## Technologies Used

- Splunk Enterprise
- SPL (Search Processing Language)
- Windows Server 2025
- Windows Event Logs
- Hyper-V
- Windows Event Viewer
- Git and GitHub

## Windows Events Used

### Event ID 4625

Represents a failed Windows logon attempt.

I used this event to identify repeated failed authentication attempts.

### Event ID 4624

Represents a successful Windows logon.

I used this together with Event ID 4625 to detect situations where several failed login attempts were followed by a successful login.

## Detection Logic

The main behavior-based detection looks for an account that has multiple failed login attempts followed by a successful login.

Example pattern:

```text
FAILED
FAILED
FAILED
SUCCESS
```

This type of pattern could be worth investigating because it may indicate repeated password guessing followed by a successful authentication.

For this lab, the events were intentionally generated in a controlled environment.

## Dashboard

The Splunk dashboard includes:

- Failed Logins Over Time
- Failed Logins by Account
- Successful vs Failed Logins
- Successful Login After Repeated Failures

## Alert

I created a scheduled alert called:

`Repeated Failed Logins Followed by Success`

The alert runs every 5 minutes and searches recent Windows authentication events.

It triggers when Splunk detects at least three failed login attempts followed by a successful login.

## What I Learned

This project helped me learn how a SIEM collects and analyzes security logs.

I practiced writing SPL searches, working with Windows authentication events, creating dashboards, building detection logic, and configuring a scheduled security alert.

The biggest thing I learned was how individual Windows events can be combined to identify a pattern that may be more important than one event by itself.