Deliverable 1: Screenshot of your rules file 

<img width="710" height="80" alt="Screenshot 2026-09-21 122727" src="https://github.com/user-attachments/assets/5a40411d-be6e-440a-b2ac-3950ae964420" />

Deliverable 2: Screenshot of both Bob and Eve’s screen. 

Ryan as Bob
<img width="276" height="43" alt="Screenshot 2026-09-21 123137" src="https://github.com/user-attachments/assets/48f98425-fe5c-4e33-b15b-56e665f8aae6" />

Deliverable 3: Bob and Eve take a screenshot of inputs and outputs

<img width="119" height="60" alt="Screenshot 2026-09-21 123442" src="https://github.com/user-attachments/assets/947f318c-be64-4650-8c70-1e8941ada61c" />

Deliverable 4: Bob and Eve take a screenshot of inputs and outputs

<img width="365" height="182" alt="Screenshot 2026-09-21 123600" src="https://github.com/user-attachments/assets/1f44e411-2a94-4cb9-be26-ca54757bb906" />

Deliverable 5: Bob and Eve take a screenshot of inputs and outputs

<img width="216" height="48" alt="Screenshot 2026-09-21 124013" src="https://github.com/user-attachments/assets/0158115d-3f8d-4278-b2a1-e46dad7d20d1" />

Deliverable 6-9: Same snips as deliverables 2-5 this time as the opposite role. 

Danniel as Bob
<img width="283" height="73" alt="Screenshot 2026-09-21 124340" src="https://github.com/user-attachments/assets/7cd85c33-3f27-4708-aecb-b568137444fd" />
<img width="645" height="132" alt="Screenshot 2026-09-21 124454" src="https://github.com/user-attachments/assets/4a2038d6-a29a-4b63-b6f7-6d94bedde3b8" />
<img width="323" height="91" alt="Screenshot 2026-09-21 124732" src="https://github.com/user-attachments/assets/f0e4fbd7-d277-4b86-877f-2e10ed3fb5fd" />

Deliverable 10: A screenshot of all three ausearch outputs
<img width="1903" height="1054" alt="image" src="https://github.com/user-attachments/assets/889e3a72-e6f7-4ec1-b2fd-5ff85247c8ff" />
<img width="1510" height="1036" alt="image" src="https://github.com/user-attachments/assets/80828a2e-7ca5-405e-916f-94bf80109a5f" />

Deliverable 11: Answer the following questions based on your experience in this lab:
Explain, in your own words, how the nc -lvp 8001 listener and nc X.X.X.X 8001 client produced an interactive shell. Which side is executing the shell process in each variant?

The way that the nc -lvp 8001 listener and nc X.X.X.X 8001 client produced an interactive shell is by allowing the client to connect remotely to the host device and execute commands on that device. The nc -lvp 8001 listener is executing the shell process in each variant because it is listening for remote connections to port 8001 and the nc X.X.X.X 8001 is connecting to that port allowing it to interact with the listener device.

What is the difference in behavior between nc -lvp 8001 and nc -lvp 8001 -e /bin/bash? Why does the -e option change the attacker's capabilities?
Why does sending plain text (e.g., echo “password is 1337” > FakeEvidenceHere.txt) demonstrate persistence of command execution, and where is that file stored?

The difference in behavior between nc -lvp 8001 and nc -lvp 8001 -e /bin/bash is that the -e /bin/bash shell takes the inputs from the client device and executes it over the network.

How might an attacker escalate from this simple shell to long-term control? List at least three techniques (e.g., persistence mechanisms, privilege escalation, scheduling tasks).

Some ways that an attacker might escalate from this simple shell is by using it to create files that contain malicious code and having them run at a specified time, or attempting to reach the root directory using the host's credentials, and also opening more ports on the listening device to allow for easier access.

Examine the ausearch output from your bash-from-nc rule. What specific information does the audit log capture about the bash execution? Identify at least 4 key fields (e.g., timestamp, user, process ID, parent process) and explain why each would be valuable to a security analyst.

The audit log captures the time it was executed, the process name, the port it was run on, and the IP it came from. The time it happened is useful because it helps identify how long it has been since this incident occured, the process name allows you to know what commands were run, the port number is important because it tells you what port is being attacked and narrows down where the threat is from, and the IP it came from is helpful because it tells you if it was from an IP on the network or an outside attack.

Your audit rule captured the bash execution on port 8001. If an attacker used port 443 instead (HTTPS), would your current rules still detect the activity? Why or why not? How might you modify your audit rules to be more flexible? 

If an attacker were to use port 443 instead, then the current rules would not detect the activity because it was not included in the ports whose activity is being logged. The way you could modify your audit rules to be more flexible is by adding all commonly used port numbers so that you get audit logs for more possible threats.
