Deliverable 1:
What does "Inbound connections" show for each profile (Domain, Private, Public)? What is the default behavior… block or allow?
For each profile, inbound connections are enabled, but the default behavior is set to block.

Why might this default make sense from a security perspective?
This makes sense from a security perspective because we don't want people sending anything malicious to our computers.

Deliverable 2:
<img width="474" height="66" alt="Screenshot 2026-09-09 125711" src="https://github.com/user-attachments/assets/3f62ae2e-50cd-4772-b968-00b2d76ea209" />

Deliverable 3: Take a screenshot of a failed RDP session for your neighbors.

<img width="820" height="607" alt="image" src="https://github.com/user-attachments/assets/7ffdf326-cf7b-47eb-8cb6-cc010b066a52" />


Deliverable 4: Take a screenshot of a failed ping from the blocked IP address.

<img width="336" height="133" alt="image" src="https://github.com/user-attachments/assets/56a6200a-4ca1-4211-b034-5fdcd181366e" />

Deliverable 5: Create an Attack Timeline 

<img width="715" height="317" alt="image" src="https://github.com/user-attachments/assets/d7cf47d0-9c91-47ce-8667-95af972d9c06" />

Deliverable 6: Answer these analysis questions
What activity shows up in IIS logs but NOT in Event Viewer?

Website access attempts show up in IIS logs but not Event Viewer.

What activity shows up in Event Viewer but NOT in IIS logs?

RDP connection attempts show up in Event Viewer but not IIS logs


Which neighbor's blocked web attempts appear in your logs? Why?

Ryan's blocked web attempts appear in my logs. This is because he is trying to access it when access to the website is restricted.

If you saw 50 Event ID 4625 entries in 2 minutes, what would that indicate?

50 Event ID 4625 entries in 2 minutes indicates that someone was successfully able to login to a computer with RDP 50 times.
How many failed login attempts before you'd investigate?

I would investigate after 5 failed login attempts because while people do forget their credentials, after a couple attempts most people would likely request a credential change or reset their password.





