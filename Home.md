**Coding:**

N.B. Use the 1.8 branch: https://github.com/martinhickson/IcedTea-Web-1/tree/1.8

**Building:**

See: https://github.com/martinhickson/IcedTea-Web-1/blob/1.8/BUILDING_EXAMPLES

GitHub Runner

To sign the MSI/EXE, one option is a self-hosted GitHub runner.

Jenkinsfile/Docker Compose Option

Installing Docker on Windows Server 2022

Download the latest stable Docker Engine static binaries
Invoke-WebRequest -UseBasicParsing -Uri "https://download.docker.com/win/static/stable/x86_64/docker-24.0.7.zip" -OutFile "$env:TEMP\docker.zip"

Extract the binaries directly into Program Files
Expand-Archive -Path "$env:TEMP\docker.zip" -DestinationPath $env:ProgramFiles

Clean up the zip file
Remove-Item "$env:TEMP\docker.zip"

Install the Docker service (runs in the background, no GUI)
& "$env:ProgramFiles\docker\dockerd.exe" --register-service

Start the service and set it to auto-start

Start-Service docker

Set-Service -Name docker -StartupType Automatic

Creating the jenkins user:

Generate a cryptographically secure random UUID for the password
$RandomUUID = [guid]::NewGuid().ToString()
$SecurePassword = ConvertTo-SecureString $RandomUUID -AsPlainText -Force

 Create the local 'jenkins' user
New-LocalUser -Name "jenkins" `
              -Password $SecurePassword `
              -PasswordNeverExpires `
              -UserMayNotChangePassword `
              -Description "Dedicated Jenkins CI/CD Agent Service Account"

Add the user to the local Administrators group (Required for Docker daemon access)
Add-LocalGroupMember -Group "Administrators" -Member "jenkins"

Output the UUID just in case you need it for documentation/auditing 
Write-Host "Jenkins user created successfully."
Write-Host "Generated UUID Password (save this to your internal password manager): $RandomUUID"

**References:**

[https://github.com/martinhickson/pack200/wiki](https://github.com/martinhickson/pack200/wiki)

[Webstart Maven Plugin Fork - Addition of certchain argument to match jarsigner tool](https://github.com/martinhickson/webstart/tree/ARCH-2673)

[Webstart Maven Plugin Fork - Removal of INDEX.LIST file to resolve spurious download attempts](https://github.com/martinhickson/webstart/tree/ARCH-2673)

[Webstart Maven Plugin Form - Use External Pack200 Component (WIP)](https://github.com/martinhickson/webstart/tree/pack200)

[GitHub Workflow Build (Original Project)](https://github.com/AdoptOpenJDK/IcedTea-Web/blob/1.8/.github/workflows/build.yml)

[Removal of Pack200 from the JDK](https://openjdk.org/jeps/367)

[Issue raised on AdoptOpenJDK/IcedTea-Web (Support for an External Pack200 Component)](https://github.com/AdoptOpenJDK/IcedTea-Web/issues/936)
