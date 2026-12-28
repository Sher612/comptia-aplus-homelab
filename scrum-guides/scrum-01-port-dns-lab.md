Scrum Lab O1: DNS Resolution & TCP Port Verification (macOS / Linux CLI)

Target Exam: CompTIA A+ Core 1 (220-1201) - Domain 2.0 (Networking)
Estimated Scrum Time: 20-30 Minutes
Environment: macOS (zsh) or Linux (bash) terminal + GitHub Account

Project Overview

In data center and enterprise IT operations, technicians rarely rely on graphical interfaces to diagnose network outages. Instead, they use lightweight command-line tools to verify the following two core questions: 

Is DNS (Port 53) translating domain names into IP addresses? 

Is the target server accepting traffic on secure ports (HTTPS/Port 443) while blocking legacy unencrypted ports (Telnet/Port 23)?

In this Scrum exercise, you will execute live network diagnostics from your terminal, capture the raw outputs into a Markdown (.md) runback and push your documented findings to GitHub. 

Step-by-Step Execution

Step A: Clone Your Homelab Repository

1. Create a public repository on GitHub named comptia-aplus-homelab (initialized with a README.md).

2. Open your local Terminal (Cmd + Space, type Terminal, hit Enter) and clone the repository to your Desktop: 

cd ~/Desktop
git clone https://github.com/YOUR_USERNAME/comptia-aplus-homelab.git
cd comptia-aplus-homelab

Step B: Create the Runbook File & Add Markdown Headers

1. Create a directory for your runbacks and initialize your Markdown file: 

mkdir sops-and-runbooks
touch sops-and-runbooks/01-port-and-dns-diagnostics.md
open e- sops-and-runbooks/01-port-and-dns-diagnostics.md

2. In TextEdit, add your Markdown title (#), objective (##), and diagnostic section (#), then save (Cmd + s) and close (Cmd + W).

Step C: Run Live Network Diagnostics & Append ( >> ) Outputs

Run each diagnostic command one line at a time to append live results to the bottom of your Markdown file: 

1. Test DNS Resolution (Port 53): 

nslookup gitHub.com >> sops-and-runbooks/01-port-and-dns-diagnostics.md

2. Test Encrypted HTTPS Connectivity (TCP Port 443): 

nc -zv -w 3 github.com 443 >> sops-and-runbooks/01-port-and-dns-diagnostics.md 2>&1

3. Test Legacy Unencrypted Telnet (TCP Port 23 - Expected Timeout): 

nc -zv -w 3 github.com 23 >> sops-and-runbooks/01-port-and-dns-diagnostics.md 2>&1

Step D: Verify Locally & Push to GitHub

1. Inspect your completed Markdown file in Terminal: 

cat sops-and-runbooks/01-port-and-dns-diagnostics.md

2. Stage, commit, and push your runback to GitHub: 

git add .
git commit -m "Add Lab 01: Port 53 DNS and TCP Port 443/23 diagnostic runbook"
git push

3. Key CompTIA A+ Takeaway Insights

- Gateway & DNS Identification (192.168.1.1#53): nslookup reveals both the Class C private IPv4 address of your local DNS forwarder/router (192.168.1.1) and the port used for DNS queries (#53).   

- Authoritative vs. Non-Authoritative Answers: A non-authoritative answer means your local or ISP recursive DNS resolver answered from cached records rather than directly from GitHub's authoritative name server. 

- Secure vs. Insecure Ports: nc (Netta) confirms that Port 443 (HTTPS) succeeds while Port 23 (Telnet) times out, demonstrating why modern infrastructure blocks plain-text remote protocols in favor of encrypted alternatives (SSN on Port 22 / HTTPS on Port 443).

- Standard Output (1) vs. Standard Error (2): Appending 2>&1 after >> filename ensures status and error messages from nc are captured inside the file alongside standard output. 

4. Field Troubleshooting Tips (Lessons Learned) 

- Smart Quotes Breaking heredoc (cat << 'EOF') in zsh

Symptom: Typing or pasting <<'EOF' triggers a "heredoc>" prompt or "zsh: unknown file attribute" error when macOS converts straight quotes into curly quotes. 

Fix: Press Ctrl + c to cleanly exit heredoc>, then use touch + open -e filename.md to edit the initial Markdown headers directly in TextEdit without shell-escaping issues. 

- nc Output Printing to Screen instead of File  

Symptom: Running 2>&1 >> filename prints Netcat's connection status to the terminal instead of saving it. 

Fix: Type >> followed by filename followed by 2>&1 (>> filename 2>&1) so zsh opens the target file first and routes both standard and error streams into it. 

- GitHub refusing git push  

Symptom: pressing enter after typing git push triggers a "remote:Invalid username or token. Password authentication s not supported for Git operations" error. 

Fix: Generate a Personal Access Toke (Classic) with repo scope under GitHub Settings -> Developer Settings -> Personal Access Tokens, and copy (Ctrl + C) the ghp_...token. Return to your terminal. Type git push and press enter. This time around, the terminal will ask for your username. Type your username and press enter. Then it will prompt you to enter your password. Paste (Ctrl + V) the ghp_...token.  

 
   