# Help Desk Lab

This is a simulated IT help desk lab where I worked a Tier 1 ticket queue
at a fictional company called Brightpath Logistics. Six labs, 100 points,
and I finished all six with a score of 94/100.

Try the lab here: https://muse.ai/s/help-desk-lab-public-xoxd7c3xjboxzxwg/9fIW5D0AqSsG822ovyT7P8Z_A4OQBIffGTafJx6hhu8

Everything here is simulated. The users, tickets, and company are made up,
and this is practice for help desk work, not a real job.

How this was made: I designed and directed an AI-assisted build of this
environment, tested every exercise myself, and then worked the full ticket
queue as the technician to earn the scores above. The AI helped build the
practice environment, the help desk work in it is mine.

## The six labs

1. Ticket Triage (11/15). Set priority and category on 8 incoming tickets.
   The lesson was priority equals impact times urgency: how many people are
   stopped, and how fast it gets worse. A loud user with a printer problem
   is not a P1, and the one true P1 in the queue was easy to miss if you
   went by who sounded most upset.
2. Account and Access (20/20). Password reset with identity verification,
   an Active Directory account lockout where I had to find what was causing
   the lockouts instead of just unlocking it, an MFA reset, new hire
   provisioning, and an access request that had to wait for approval
   instead of just being granted. Big rule from this lab: never ask a user
   for their password.
3. Common Fixes (18/20). Printer not printing (print spooler and queue),
   Outlook not sending, a slow PC, and a no-internet ticket worked in
   order: check the connection, ipconfig, ping the gateway, then check DNS.
4. Phishing and Security (15/15). A user who clicked a phishing link, a
   suspicious email report, a malware popup, and a lost laptop. The pattern
   is contain first, preserve evidence, reset credentials, and escalate to
   security instead of just deleting things and moving on.
5. Communication (15/15). Replying to frustrated users, writing ticket
   updates people can actually follow, SLA awareness, and knowing when to
   escalate to Tier 2 instead of sitting on a ticket.
6. Full Shift Capstone (15/15). A mixed queue worked in the right order
   under SLA pressure, resolving what I could and escalating what I should,
   ending with a shift summary.

## What I took from it

Help desk work is mostly judgment and communication. The technical fixes
are usually the easy part. The real skill is triaging honestly, verifying
identity before touching an account, documenting what you did so the next
tech can follow it, and knowing when a ticket is above your level.

This pairs with my cybersecurity labs: account lockouts, phishing response,
and least-privilege access requests are where help desk and security meet.
