
# StormKiller: Phishing Simulation Framework

A comprehensive educational tool demonstrating modern phishing attack mechanics for cybersecurity training and authorized security testing.

## 🚨 Critical Legal Notice

**AUTHORIZED USE ONLY - VIOLATIONS MAY RESULT IN CRIMINAL PROSECUTION**

This framework is strictly intended for:
- Educational cybersecurity training and coursework
- Authorized penetration testing with documented written consent
- Corporate security awareness training programs
- Controlled red team exercises with proper authorization
- Academic research in approved institutional settings

**Unauthorized deployment of this software constitutes:**
- Wire fraud (18 U.S.C. § 1343)
- Computer fraud and abuse violations (18 U.S.C. § 1030)
- Identity theft (18 U.S.C. § 1028)
- Potential state-level criminal charges

Users bear full legal responsibility for compliance with all applicable laws, regulations, and organizational policies. The author assumes no liability for misuse.

## Table of Contents

- [Overview](#overview)
- [Attack Vectors Demonstrated](#attack-vectors-demonstrated)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [How It Works](#how-it-works)
- [Defense Mechanisms](#defense-mechanisms)
- [Deployment](#deployment)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## Overview

StormKiller is a full-stack phishing simulation built after analyzing real-world phishing campaigns. This project recreates the complete attack lifecycle from initial payload delivery to data exfiltration, demonstrating how attackers exploit human psychology and technical vulnerabilities.

### What Makes This Different

Unlike basic credential capture pages, this simulation demonstrates:
- Multi-stage data collection (credentials + biometric data)
- Permission abuse techniques (camera/microphone/location)
- Evasion tactics (immediate redirect, cleanup, no trace)
- Real-world attack patterns observed in active threat campaigns

### Educational Objectives

- Understand the complete phishing attack kill chain
- Recognize social engineering manipulation tactics
- Identify technical indicators of compromise
- Practice defensive security analysis
- Develop security awareness training content
- Test organizational security controls effectively

## Attack Vectors Demonstrated

### Primary Techniques

1. **Interface Cloning** - Pixel-perfect recreation of legitimate login pages
2. **Form Hijacking** - JavaScript interception of standard form submission
3. **Credential Harvesting** - Silent extraction without visible page refresh
4. **Permission Exploitation** - Unauthorized camera/microphone access requests
5. **Biometric Collection** - Covert snapshot capture without user awareness
6. **Data Exfiltration** - Asynchronous transmission to attacker infrastructure
7. **Track Covering** - Immediate redirect to legitimate site for plausible deniability
8. **Social Engineering** - Leveraging trust in familiar interfaces

### MITRE ATT&CK Framework Mapping

- **T1566.002**: Phishing: Spearphishing Link
- **T1056.003**: Input Capture: Web Portal Capture
- **T1185**: Browser Session Hijacking
- **T1125**: Video Capture
- **T1005**: Data from Local System
- **T1041**: Exfiltration Over C2 Channel

## Architecture

### System Overview

The framework consists of three primary components:

**Frontend Layer**
- HTML/CSS interface mimicking target website
- JavaScript payload for credential interception
- Camera access and snapshot capture functionality
- Automatic redirect mechanism

**Backend Layer**
- Flask web server for payload delivery
- Data reception and storage endpoints
- Timestamp and metadata collection
- Base64 image decoding and storage

**Infrastructure Layer**
- Cloudflare tunnel for HTTPS delivery
- Secure encrypted transport channel
- Public URL generation for distribution
- Firewall and NAT traversal

### Data Flow Architecture

```
Victim Browser → Fake Login Page → JavaScript Intercept → 
Credential Capture → Permission Request → Camera Snapshot → 
Backend Upload → Data Storage → Legitimate Site Redirect
```

## Prerequisites

### System Requirements

- **Operating System**: Ubuntu 20.04+, Debian 11+, or WSL2 on Windows
- **Python**: Version 3.8 or higher
- **RAM**: 512MB minimum, 1GB recommended
- **Storage**: 500MB for application and captured data
- **Network**: Outbound HTTPS access (port 443)

### Required Software

- Python 3 with pip and venv
- Git version control
- curl and wget utilities
- Cloudflared tunnel client

### Knowledge Requirements

- Basic understanding of HTTP/HTTPS protocols
- Familiarity with command line operations
- HTML, CSS, and JavaScript fundamentals
- Python basics
- Web security concepts

## Installation

### Quick Installation

For experienced users, clone and run the setup script:

```bash
git clone https://github.com/yourusername/stormkiller.git
cd stormkiller
chmod +x setup.sh
./setup.sh
```

### Detailed Installation Steps

#### Step 1: System Preparation

Update your system and install core dependencies:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y python3 python3-pip python3-venv git curl wget build-essential
```

#### Step 2: Install Cloudflared

Add the Cloudflare repository and install the tunnel client:

```bash
# Add Cloudflare GPG key
curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg | sudo tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null

# Add repository to sources
echo "deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/cloudflared.list

# Install Cloudflared
sudo apt update && sudo apt install -y cloudflared

# Verify installation
cloudflared --version
```

#### Step 3: Clone the Repository

```bash
git clone https://github.com/yourusername/stormkiller.git
cd stormkiller
```

#### Step 4: Set Up Python Environment

Create an isolated virtual environment to avoid dependency conflicts:

```bash
# Create virtual environment
python3 -m venv venv

# Activate the environment
source venv/bin/activate

# Upgrade pip to latest version
pip install --upgrade pip

# Install Python dependencies
pip install -r requirements.txt
```

#### Step 5: Create Required Directories

```bash
# Create directory structure
mkdir -p captures templates static

# Set appropriate permissions
chmod 700 captures
```

### Windows (WSL2) Installation

If you're using Windows, first ensure WSL2 is properly configured:

```bash
# Check WSL version
wsl --list --verbose

# If using WSL1, upgrade to WSL2
wsl --set-version Debian 2

# Set WSL2 as default
wsl --set-default-version 2
```

If WSL installation fails, manually update the WSL kernel from [Microsoft's official page](https://aka.ms/wsl2kernel), then install Debian from the Microsoft Store.

## Usage

### Starting the Server

Activate your virtual environment and start the Flask server:

```bash
# Activate environment
source venv/bin/activate

# Run the server
python3 server.py
```

The server will start on `http://localhost:5000` by default.

### Creating a Public Tunnel

In a separate terminal window, expose your local server via Cloudflare:

```bash
# Basic tunnel
cloudflared tunnel --url http://localhost:5000

# Recommended: Force HTTP/2 for better firewall compatibility
cloudflared tunnel --url http://localhost:5000 --http2
```

Cloudflared will generate a public HTTPS URL that looks like:
```
https://random-words-1234.trycloudflare.com
```

### Conducting Authorized Tests

**Before any testing:**

1. **Obtain written authorization** from the target organization
2. **Define the scope** clearly (who, what, when, where)
3. **Establish rules of engagement** and boundaries
4. **Document everything** for legal protection
5. **Plan the debrief** and remediation process

**During testing:**

1. Share the generated URL only with authorized participants
2. Monitor incoming data in the captures directory
3. Take detailed notes of user behaviors and responses
4. Document all technical findings

**After testing:**

1. Conduct thorough security awareness training
2. Analyze results and identify vulnerable patterns
3. Provide actionable recommendations
4. Securely delete all captured sensitive data
5. Document lessons learned and improvements

## How It Works

### The Attack Chain

**Stage 1: Initial Contact**
The victim receives a link through email, SMS, or social media that appears to come from a legitimate source.

**Stage 2: Landing Page**
When clicked, the link loads a cloned login interface over HTTPS (via Cloudflare tunnel), making it appear secure in the browser.

**Stage 3: Credential Entry**
The victim enters their username and password into what appears to be a legitimate login form.

**Stage 4: JavaScript Interception**
Instead of submitting normally, JavaScript blocks the default form action and captures the entered data.

**Stage 5: Permission Request**
The script requests camera access, often surprising the victim but sometimes granted due to confusion or trust.

**Stage 6: Silent Capture**
If permission is granted, a photo is captured using hidden HTML5 canvas and video elements without any visible camera interface.

**Stage 7: Data Transmission**
All captured data (credentials, photo, browser metadata) is sent to the Flask backend via an asynchronous POST request.

**Stage 8: Seamless Redirect**
The victim is immediately redirected to the legitimate website, making them think they simply mistyped their password.

### Why This Works

**Psychological Factors:**
- Familiar interface creates false sense of security
- HTTPS padlock icon in browser builds trust
- Immediate redirect provides plausible explanation for "failed" login
- Cognitive bias toward trusting familiar brands

**Technical Factors:**
- Legitimate SSL certificate from Cloudflare
- No browser security warnings
- Fast redirect prevents second-guessing
- Mobile-responsive design matches real sites
- Metadata collection appears normal to modern web apps

## Defense Mechanisms

### Recognizing Phishing Attempts

#### URL Verification Checklist

Always verify the domain before entering credentials:

**Legitimate URLs:**
- `https://www.facebook.com`
- `https://accounts.google.com`
- `https://login.microsoftonline.com`

**Suspicious URLs:**
- `https://facebook-verify.trycloudflare.com` (subdomain spoofing)
- `https://accounts-google.secure-login.com` (similar domain)
- `https://login-microsoft.support-team.net` (domain mimicry)

**Red Flags:**
- Unusual top-level domains (.net, .info, .xyz for major services)
- Extra subdomains or hyphens in brand names
- Shortened URLs (bit.ly, tinyurl) without preview
- IP addresses instead of domain names
- Misspelled brand names (faceb00k, micros0ft)

#### Certificate Inspection

Click the padlock icon in your browser and verify:
- Certificate is issued to the correct domain
- Certificate issuer is a trusted authority
- Certificate is valid and not expired
- Extended Validation (green bar) for banking sites

#### Permission Request Analysis

Be suspicious of permission requests that don't make sense:
- Login pages requesting camera access
- Simple forms asking for location data
- Static content requesting microphone
- Email links requiring notification permissions

### Organizational Security Controls

**Email Security Measures:**
- Deploy SPF, DKIM, and DMARC authentication
- Implement advanced threat protection
- Use link rewriting and URL sandboxing
- Enable attachment scanning and analysis
- Deploy impersonation detection algorithms

**Endpoint Protection:**
- Install DNS filtering to block known phishing domains
- Enable browser isolation technologies
- Deploy credential guard features
- Implement application whitelisting
- Use endpoint detection and response (EDR) tools

**Access Management:**
- Enforce multi-factor authentication (MFA) everywhere
- Use hardware security keys for privileged accounts
- Deploy password managers with domain verification
- Implement conditional access policies
- Enable passwordless authentication where possible

**User Training Programs:**
- Conduct quarterly phishing simulations
- Provide role-specific security training
- Create clear incident reporting procedures
- Establish security champions in each department
- Reward security-conscious behavior

### Technical Countermeasures

**For Individuals:**
- Use password managers that verify domains
- Enable MFA on all accounts
- Hover over links before clicking
- Type URLs directly instead of clicking links
- Use separate browsers for banking
- Keep software and browsers updated

**For Organizations:**
- Deploy email authentication protocols
- Implement security awareness training
- Use threat intelligence feeds
- Monitor for domain spoofing
- Deploy web filtering and proxies
- Enable security event logging

## Deployment

### Production Deployment

For long-term testing environments, consider these deployment options:

**Systemd Service**

Create `/etc/systemd/system/stormkiller.service`:

```ini
[Unit]
Description=StormKiller Phishing Simulation
After=network.target

[Service]
Type=simple
User=youruser
WorkingDirectory=/path/to/stormkiller
Environment="PATH=/path/to/stormkiller/venv/bin"
ExecStart=/path/to/stormkiller/venv/bin/python3 server.py
Restart=always

[Install]
WantedBy=multi-user.target
```

Enable and start:

```bash
sudo systemctl daemon-reload
sudo systemctl enable stormkiller
sudo systemctl start stormkiller
```

**Using Gunicorn**

For better performance and stability:

```bash
pip install gunicorn
gunicorn -w 4 -b 0.0.0.0:5000 server:app
```

**Persistent Cloudflare Tunnel**

Set up a named tunnel for consistent URLs:

```bash
# Authenticate
cloudflared tunnel login

# Create tunnel
cloudflared tunnel create stormkiller-demo

# Configure and run
cloudflared tunnel run stormkiller-demo
```

### Docker Deployment

Build and run as a container:

```bash
# Build image
docker build -t stormkiller .

# Run container
docker run -d -p 5000:5000 -v $(pwd)/captures:/app/captures stormkiller
```

## Troubleshooting

### Common Installation Issues

**WSL Installation Failures**

If WSL refuses to install or shows 0% progress:
1. Manually update WSL kernel from [Microsoft's page](https://aka.ms/wsl2kernel)
2. Install your preferred distribution from Microsoft Store
3. Launch and configure manually
4. Verify version with `wsl --list --verbose`

**"Externally Managed Environment" Error**

This occurs when pip tries to modify system Python. Always use virtual environments:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### Connection Issues

**Port Already in Use**

If port 5000 is occupied:

```bash
# Find and kill the process
sudo lsof -ti:5000 | xargs kill -9

# Or change the port in server.py
```

**Cloudflared Connection Failures**

If tunnels fail to establish:

```bash
# Try forcing HTTP/2
cloudflared tunnel --url http://localhost:5000 --http2

# Or use QUIC protocol
cloudflared tunnel --url http://localhost:5000 --protocol quic

# Check firewall rules
sudo ufw status
```

**Permission Denied Errors**

Ensure proper directory permissions:

```bash
chmod 700 captures
chmod 755 templates static
chmod +x server.py
```

### Runtime Issues

**Flask Server Won't Start**

Check for Python syntax errors and missing dependencies:

```bash
python3 -m py_compile server.py
pip install -r requirements.txt
```

**Cloudflare Tunnel Disconnects**

Monitor tunnel stability and restart if needed:

```bash
# Run in a screen or tmux session
screen -S tunnel
cloudflared tunnel --url http://localhost:5000 --http2
# Detach with Ctrl+A, D
```

**Data Not Being Captured**

Verify directory permissions and disk space:

```bash
ls -la captures/
df -h
```


## Contributing

Contributions that improve the educational value of this project are welcome.

### How to Contribute

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Make your changes with clear documentation
4. Test thoroughly in a controlled environment
5. Commit with descriptive messages (`git commit -m 'Add XYZ feature'`)
6. Push to your branch (`git push origin feature/improvement`)
7. Open a Pull Request with detailed description

### Contribution Guidelines

- All contributions must be for educational purposes only
- Include documentation for new features
- Follow existing code style and structure
- Test changes in isolated environments
- Do not include real credentials or sensitive data
- Respect ethical boundaries and legal requirements

## Ethical Considerations

### Responsible Use

This tool exists to improve cybersecurity through education. Responsible use means:

- Only deploying in authorized, controlled environments
- Obtaining explicit written consent before any testing
- Limiting scope to agreed-upon parameters
- Protecting all captured data appropriately
- Providing thorough debrief and training afterward
- Never targeting individuals without authorization

### Research Ethics

If using this for academic research:

- Obtain IRB approval before any human subjects testing
- Follow your institution's ethical guidelines
- Ensure informed consent from all participants
- Anonymize all data before publication
- Secure data storage and handling procedures
- Report findings responsibly

## License

This project is provided for educational purposes under the MIT License. Users assume all responsibility for legal compliance and ethical use.

## Acknowledgments

This project was inspired by a real phishing attempt received by the author, demonstrating the importance of understanding these attack vectors to defend against them.

### Educational Resources

- [OWASP Phishing Guide](https://owasp.org/www-community/attacks/Phishing)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)
- [Cloudflare Tunnel Documentation](https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/)
- [Flask Documentation](https://flask.palletsprojects.com/)
- [Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

### Security Awareness Training

Organizations looking to deploy comprehensive phishing awareness programs should consider:

- Regular simulated phishing campaigns
- Customized training based on role and risk
- Metrics tracking and improvement measurement
- Incident response procedures
- Culture of security awareness

## Contact

For questions about authorized testing, educational use, or security research collaboration, please open an issue on GitHub.

## Disclaimer

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND. THE AUTHOR ASSUMES NO LIABILITY FOR MISUSE, DAMAGES, OR LEGAL CONSEQUENCES ARISING FROM THE USE OF THIS SOFTWARE.

---

**Remember: Use this knowledge to defend, never to attack. Cybersecurity is about protection, not exploitation.**
```
