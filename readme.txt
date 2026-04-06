AWS Failed Console Login Detection & Alerting System
📌 Project Overview
This project demonstrates a real-world cloud security monitoring solution to detect failed AWS console login attempts and trigger real-time alerts.

It simulates a basic Security Operations Center (SOC) use case where suspicious login activity is monitored and flagged automatically.

🧱 Architecture Flow
CloudTrail → CloudWatch Logs → Metric Filter → CloudWatch Alarm → SNS → Email Notification

⚙️ AWS Services Used
AWS CloudTrail – Logs all account activity
Amazon CloudWatch Logs – Stores and analyzes logs
Metric Filters – Detect failed login attempts
CloudWatch Alarms – Triggers alerts
Amazon SNS (Simple Notification Service) – Sends email notifications


🔍 Detection Logic
The system detects failed login attempts using this filter pattern:

{ $.eventName = "ConsoleLogin" && $.responseElements.ConsoleLogin = "Failure" }
🚨 Alarm Configuration
Metric Name: IncomingBytes (from log filter)
Threshold: > 10000
Period: 1 minute
Evaluation: 1 datapoint
When the threshold is exceeded, the alarm enters ALARM state and sends an email notification.

📸 Project Evidence (Screenshots)
The following screenshots are included in this repository:

CloudTrail setup
Trail successfully created
Log group and metric filter configuration
CloudWatch metric graph
Alarm creation
Alarm triggered state
SNS email notification received

✅ Key Outcome
Successfully detected failed AWS console login attempts
Created automated alerting system
Verified alert via email notification
Simulated real-world cloud security monitoring scenario

🧠 Skills Demonstrated
Cloud Security Monitoring
Log Analysis (CloudTrail + CloudWatch)
AWS CloudWatch Metrics & Alarms
Incident Detection & Alerting
Practical AWS Security Implementation

🚀 Future Improvements
Automate response using AWS Lambda
Integrate with SIEM tools (Splunk / ELK)
Add Slack/Discord alerting
Use anomaly detection instead of static threshold

👤 Author
Shahan
Cybersecurity Student | AWS Security Enthusiast