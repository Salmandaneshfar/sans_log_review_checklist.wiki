Linux OS and core applications: /var/log
• Windows OS and core applications: Windows Event Log
(Security, System, Application)
• Network devices: usually logged via Syslog; some use proprietary
locations and formats
WHAT TO LOOK FOR ON LINUX?
Successful user login --> “Accepted password”, “Accepted publickey”,“session opened”
Failed user login -->   “authentication failure”, “failed password”
User log-off --> “session closed”
User account change --> “password changed”, “new user”, “delete user” or deletion
Sudo actions  --> “sudo: … COMMAND=…” “FAILED su”
Service failure --> “failed” or “failure”
