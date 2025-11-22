# Microsoft-Entra-Scripts

# Remove Broken Graph Modules

# Make sure TLS 1.2 is used (old OS sometimes default to TLS 1.0)
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12

# Make sure PSGallery is available
Get-PSRepository

# If PSGallery is missing/untrusted, you can do:
# Register-PSRepository -Name "PSGallery" -SourceLocation "https://www.powershellgallery.com/api/v2" -InstallationPolicy Trusted


# Pre-Requisites For Conditional Access Policies Export

# Install the meta-module (this pulls all the sub-modules:
# Ensure the below Module is available

Install-Module Microsoft.Graph -Scope AllUsers -Repository PSGallery -AllowClobber -Force

After it finishes, close that PowerShell window, open a new one, then test:

# Expect an output when below commands are ran, if output is there Script will work.

Import-Module Microsoft.Graph

Connect-MgGraph -Scopes "Policy.Read.All","Directory.Read.All","Organization.Read.All"

Get-MgOrganization | Select-Object DisplayName
Get-MgIdentityConditionalAccessPolicy -Top 1


########################################################################
# Troubleshooting Guide (added as comments and console-help)
########################################################################
<#
Troubleshooting & Common Errors
--------------------------------

1) "Connect-MgGraph" or "Get-MgOrganization" not recognized
   Symptoms:
     - Error: The term 'Connect-MgGraph' is not recognized
     - Error: CommandNotFoundException for Get-MgOrganization / Get-MgIdentityConditionalAccessPolicy

   Causes & Fixes:
     - Microsoft.Graph module isn't installed or not imported. Ensure Install-Module Microsoft.Graph runs successfully.
       Run:
         Install-Module Microsoft.Graph -Scope CurrentUser -AllowClobber -Force
         Import-Module Microsoft.Graph
     - You're running an older PowerShell without module autoloading — explicitly import the module.
     - If installation fails due to permissions, run PowerShell as Administrator, or use -Scope CurrentUser.

2) "Administrator rights are required to install or update"
   Fixes:
     - Either re-run PowerShell as Administrator or add '-Scope CurrentUser' to Install-Module.
     - Ensure PowerShellGet and PackageManagement are up-to-date:
         Install-Module PowerShellGet -Force -Scope CurrentUser

3) TLS / PSGallery connectivity errors
   Symptoms:
     - Unable to connect to PSGallery, errors referencing TLS or certificate
   Fix:
     - Force TLS 1.2 before Install-Module:
         [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12

4) Select-MgProfile -Name beta fails
   - Not critical. Beta exposes preview endpoints; script will continue using the default profile.
   - If you need beta-only features, ensure you have the right module set and profile support.

5) Permission / Consent Errors while calling Graph
   Symptoms:
     - 403 Forbidden or access denied
   Fix:
     - The signed-in account lacks required Graph delegated permissions. Provide consent for:
         Policy.Read.All, Directory.Read.All, Organization.Read.All
     - For app-only usage, use an app registration with application permissions and use Connect-MgGraph -ClientId/Certificate or -ClientSecret flow.

6) Get-MgIdentityConditionalAccessPolicy returns empty or incomplete results
   - Ensure you used '-All' to fetch all policies in large tenants.
   - If using an app-only token, ensure the app has Policy.Read.All application permission and admin consent granted.

7) Resolving appId -> ServicePrincipal (app names)
   - Service principal lookup uses Get-MgServicePrincipal -Filter "appId eq 'GUID'".
   - If no service principal found, the app may be a legacy or external app; fallback is to show the GUID.

8) CSV/HTML Encoding or Layout issues in browser
   - Ensure Out-File uses UTF8 encoding (the script writes UTF8 by default).
   - If logos or local images don't show: use file:/// path or embed base64.

9) ExecutionPolicy preventing script from running
   - Check: Get-ExecutionPolicy -List
   - To allow running locally:
       Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned

10) Module autoload / module cannot be loaded due to blocking
    - If you get "cannot be loaded because running scripts is disabled on this system", adjust execution policy.
    - If module files are blocked (downloaded from internet), unblock:
        Get-ChildItem -Path (Split-Path (Get-Module Microsoft.Graph).Path -Parent) -Recurse | Unblock-File

11) SMTP/email sending failures (if you extended script)
    - Check port, firewall rules, and that SMTP server accepts the From address.
    - If using auth, ensure username/password are correct; for modern SMTP services you may require app-specific passwords or OAuth flows.

12) Long runtime / Timeouts
    - Large tenants or many policies will increase runtime (resolving many users/groups/apps).
    - Consider running the script on a machine with good network access and leave it running; or limit scope by filtering policies or using -Top N for testing.

Quick verification commands (run before script):
    # Verify module availability
    Get-Module -ListAvailable Microsoft.Graph

    # Check you can call a simple Graph command
    Connect-MgGraph -Scopes "Organization.Read.All"
    Get-MgOrganization | Select-Object DisplayName

    # Test CA policy read (get one)
    Get-MgIdentityConditionalAccessPolicy -Top 1

If you hit an error, copy the exact error message and run these checks:
    - Is Microsoft.Graph installed? (Get-Module -ListAvailable Microsoft.Graph)
    - Can you run a single Graph command successfully? (Get-MgOrganization)
    - Do you have necessary permissions? (Policy.Read.All etc.)
    - Are you running as an account with network/internet access and not blocked by proxy?

If you'd like, paste the exact error text here and I will diagnose it and give a specific fix.

# End of troubleshooting block
#>

########################################################################
# End of script (resume original script sections if they were truncated)
########################################################################

