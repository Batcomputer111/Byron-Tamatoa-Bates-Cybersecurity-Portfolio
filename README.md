# Byron-Tamatoa-Bates-Cybersecurity-Portfolio
Byron Tamatoa Bates
Date of Birth: February 2, 2010
Email: byronbates911@gmail.com
Phone: 0419038625
Location: Brisbane, Queensland, Australia
Current Date: January 9, 2026
Professional Summary
Aspiring cybersecurity analyst with foundational knowledge in network security, incident response, and risk management. Experienced in applying industry frameworks like NIST Cybersecurity Framework (CSF) to real-world scenarios. Skilled in analyzing denial-of-service attacks, recommending mitigations, and improving organizational security posture. Eager to contribute to protecting digital assets in dynamic environments.
shutterstock.comshutterstock.com

Project 1: Incident Report Analysis – DoS Attack Response
Role: Cybersecurity Analyst (Simulated Scenario)
Organization: Multimedia company providing web design, graphic design, and social media marketing services to small businesses
Framework Used: NIST Cybersecurity Framework (CSF)
coretelligent.com1111systems.com

Summary of the Security Event
The organization suffered a denial-of-service (DoS) attack via an ICMP flood (ping flood).
An external malicious actor exploited a misconfigured firewall allowing unrestricted incoming ICMP echo requests, flooding the network and exhausting resources. This blocked legitimate traffic for two hours.
No data exfiltration occurred, but availability was critically impacted. Response involved blocking ICMP, isolating non-critical services, and restoring operations. Root cause: Lack of rate-limiting and IP verification on the firewall.
cloudflare.comakamai.com

NIST CSF Analysis
Identify

Primary risk: Firewall misconfiguration permitting unlimited external ICMP traffic.
Gaps: Insufficient regular audits of rules and devices.
Affected assets: Entire internal network (routers, firewalls, servers).
Recommendation: Conduct routine audits, vulnerability scans, and configuration reviews.

Protect

Implemented controls: Rate-limiting ICMP, source IP verification, anomaly monitoring software, IDS/IPS filtering.
Additional recommendations: Restrict ICMP types, device hardening, security awareness training.

Detect

Enhancements: Real-time traffic monitoring for anomalies, SIEM logging, user behavior tracking.
Goal: Faster identification of threats like traffic spikes from untrusted sources.

Respond

Plan for future incidents:
Containment: Block/dynamically filter malicious traffic, coordinate with ISP.
Neutralization: Update rules via IDS/IPS.
Analysis: Forensic log review for indicators of compromise.
Improvement: Post-incident reviews and exercises.


Recover

Actions: Prioritize critical service restoration, verify configurations, scan for residuals.
Improvements: Formal recovery plan, tested backups, stakeholder communication.

Skills Demonstrated

Network attack analysis (DoS/ICMP)
Application of NIST CSF
Risk assessment and mitigation planning
Technical writing and structured reporting
