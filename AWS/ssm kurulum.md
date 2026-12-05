## Ubuntu
```
#!/bin/bash # Install the SSM Agent using Snap sudo snap install amazon-ssm-agent --classic # Start the service and verify it is running sudo snap start amazon-ssm-agent sudo snap services amazon-ssm-agent
```

## RHEL
```
#!/bin/bash # Download and install the SSM Agent via DNF sudo dnf install -y https://s3.amazonaws.com/ec2-downloads-windows/SSMAgent/latest/linux_amd64/amazon-ssm-agent.rpm # Enable and start the service sudo systemctl enable amazon-ssm-agent sudo systemctl start amazon-ssm-agent
```

Amazon Linux2/2023
```
#!/bin/bash # Download and install the SSM Agent RPM package sudo yum install -y https://s3.amazonaws.com/ec2-downloads-windows/SSMAgent/latest/linux_amd64/amazon-ssm-agent.rpm # Enable and start the service sudo systemctl enable amazon-ssm-agent sudo systemctl start amazon-ssm-agent
```

## Debian
```
#!/bin/bash # Create a temporary directory mkdir -p /tmp/ssm cd /tmp/ssm # Download and install the Debian package wget https://s3.amazonaws.com/ec2-downloads-windows/SSMAgent/latest/debian_amd64/amazon-ssm-agent.deb sudo dpkg -i amazon-ssm-agent.deb # Enable and start the service sudo systemctl enable amazon-ssm-agent sudo systemctl start amazon-ssm-agent
```

## windows
```
# Download the installer package Invoke-WebRequest ` -Uri "https://s3.amazonaws.com/ec2-downloads-windows/SSMAgent/latest/windows_amd64/AmazonSSMAgentSetup.exe" ` -OutFile "$env:USERPROFILE\Desktop\AmazonSSMAgentSetup.exe" # Install silently Start-Process ` -FilePath "\$env:USERPROFILE\Desktop\AmazonSSMAgentSetup.exe" ` -ArgumentList "/S" ` -Wait # Restart the service to ensure it initialized correctly Restart-Service AmazonSSMAgent
```

