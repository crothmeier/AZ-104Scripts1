# Codebase Review: AZ-104Scripts1

**Review Date:** 2025-11-15
**Reviewer:** Claude Code
**Repository:** AZ-104Scripts1
**Branch:** claude/codebase-review-01BY87F2ydFygnXZdH4xBiWq

---

## Executive Summary

This repository provides reference automation scripts for the **AZ-104: Microsoft Azure Administrator** certification exam, focusing on advanced production scenarios. The codebase demonstrates solid organizational structure and coverage of key Azure administration topics, but contains several critical bugs and incomplete implementations that prevent production use without modifications.

**Overall Assessment:** ⚠️ **Needs Improvement**

**Key Findings:**
- ✅ Well-organized directory structure aligned with exam objectives
- ✅ Good CI/CD integration with automated validation
- ✅ Multi-language approach (PowerShell, Bash, Bicep)
- ❌ **3 critical bugs** preventing script execution
- ❌ Incomplete Application Gateway template
- ❌ Security concerns with hardcoded values
- ⚠️ Limited error handling and validation

---

## Repository Overview

### Purpose
Educational repository providing production-oriented Azure automation scripts for AZ-104 exam preparation. Scripts are designed to be idempotent and follow Azure best practices.

### Technology Stack
- **Infrastructure as Code:** Azure Bicep (≥ 0.26)
- **Scripting:** PowerShell (Az module ≥ 11), Bash (Azure CLI ≥ 2.59)
- **Configuration:** JSON, YAML
- **CI/CD:** GitHub Actions
- **Quality Tools:** PSScriptAnalyzer, ShellCheck

### Code Metrics
- **Total Scripts:** 10 executable scripts
- **Bicep Modules:** 2 reusable templates
- **Total Lines of Code:** ~216 lines
- **Languages:** PowerShell (5), Bash (3), Bicep (4), JSON (1), YAML (1)

---

## Code Structure and Organization

### Directory Layout

```
AZ-104Scripts1/
├── scripts/                    # Organized by Azure service category
│   ├── 01-identity/           # Identity & Access Management
│   ├── 02-networking/         # Network resources
│   ├── 03-compute/            # VMs & Scale Sets
│   ├── 04-storage/            # Storage & Backup
│   └── 05-monitoring/         # Monitoring & Diagnostics
├── modules/                   # Reusable Bicep templates
└── pipelines/                 # CI/CD configurations
```

**Strengths:**
- Clear separation of concerns by Azure service
- Logical numbering system (01-05) matching exam structure
- Separate modules directory for reusable components
- Dedicated pipelines directory for automation

**Observations:**
- No tests directory (automated testing would enhance reliability)
- No examples or sample parameter files
- No .gitignore file (should exclude temporary files, secrets)

---

## Code Quality Analysis

### ✅ Positive Patterns

1. **Error Handling in Bash Scripts**
   - All bash scripts use `set -euo pipefail` for strict error checking
   - Example: `create-vnet-peering.sh:3`

2. **Parameter Validation**
   - PowerShell scripts enforce mandatory parameters
   - Bash scripts validate argument counts
   - Example: `enable-pim.ps1:15-18`

3. **Documentation**
   - PowerShell scripts include synopsis and examples
   - Clear parameter descriptions
   - Example: `enable-pim.ps1:1-13`

4. **Idempotent Design**
   - Resource group creation with `-ErrorAction SilentlyContinue`
   - Example: `vmss-autoscale.ps1:11`

5. **Parameterization**
   - Bicep modules use parameters for flexibility
   - Good separation between code and configuration

### ❌ Critical Issues

#### 1. **Invalid PowerShell Cmdlet** (CRITICAL)
**File:** `scripts/04-storage/enable-azfiles-backup.ps1:8`

```powershell
Enable-AzRecoveryServicesBackupRPMissing
```

**Issue:** This cmdlet does not exist in any Az PowerShell module. The script will fail immediately.

**Impact:** Script is non-functional.

**Recommendation:** This line should likely be removed, or replaced with proper vault context setting:
```powershell
Set-AzRecoveryServicesVaultContext -Vault (Get-AzRecoveryServicesVault -Name $VaultName)
```

---

#### 2. **Hardcoded Email Address** (CRITICAL)
**File:** `scripts/05-monitoring/create-log-alert-rule.ps1:9`

```powershell
-ReceiverEmailAddress "you@example.com"
```

**Issue:** Placeholder email address will not deliver alerts.

**Impact:** Alert system will fail to notify administrators.

**Recommendation:** Add email parameter:
```powershell
param(
    [Parameter(Mandatory=$true)][string]$NotificationEmail
)
```

---

#### 3. **Malformed JSON in Bash Command** (CRITICAL)
**File:** `scripts/03-compute/add-custom-script-extension.sh:8`

```bash
--settings "{"fileUris": ["$3"], "commandToExecute": "bash $(basename $3)"}"
```

**Issue:** Improperly quoted JSON with variable expansion issues. Shell will interpret braces and quotes incorrectly.

**Impact:** Script will fail with JSON parsing error.

**Recommendation:** Properly escape JSON:
```bash
az vm extension set --publisher Microsoft.Azure.Extensions \
  --name CustomScript --version 2.1 \
  --resource-group "$1" --vm-name "$2" \
  --settings "{\"fileUris\": [\"$3\"], \"commandToExecute\": \"bash $(basename "$3")\"}"
```

---

#### 4. **Incomplete Bicep Template** (HIGH)
**File:** `scripts/02-networking/deploy-app-gateway-waf.bicep`

**Issue:** Application Gateway definition is missing critical components:
- Frontend IP configuration
- Backend address pools
- Backend HTTP settings
- HTTP listeners
- Request routing rules

**Impact:** Template will deploy an Application Gateway that cannot route traffic.

**Current State:** Only includes SKU, subnet, and WAF configuration.

**Lines of missing configuration:** ~50-100 lines needed for functional gateway.

**Recommendation:** Either:
1. Add complete configuration for production use, or
2. Add comment indicating this is a partial template for demonstration

---

### ⚠️ Moderate Issues

#### 5. **PIM Script Doesn't Use PIM** (MODERATE)
**File:** `scripts/01-identity/enable-pim.ps1:35`

```powershell
New-AzRoleAssignment -ObjectId (Get-AzADUser -SignedIn).Id @params
```

**Issue:** Script claims to "activate via PIM" but creates a standard role assignment, not a PIM activation. True PIM activation requires Azure AD PIM cmdlets or REST API calls.

**Impact:** Misleading functionality - creates permanent role assignment instead of time-limited PIM activation.

**Recommendation:** Rename script or implement actual PIM activation using PIM cmdlets.

---

#### 6. **Non-Idempotent Action Group Creation** (MODERATE)
**File:** `scripts/05-monitoring/create-log-alert-rule.ps1:9`

**Issue:** Creates new Action Group each time without checking if it exists.

**Impact:** Multiple runs create duplicate action groups.

**Recommendation:** Check for existing action group first:
```powershell
$ag = Get-AzActionGroup -ResourceGroupName $Rg -Name "${AlertName}-ag" -ErrorAction SilentlyContinue
if (-not $ag) {
    $ag = New-AzActionGroup ...
}
```

---

#### 7. **Backup Policy Selection** (MODERATE)
**File:** `scripts/04-storage/enable-azfiles-backup.ps1:16`

```powershell
-Policy (Get-AzRecoveryServicesBackupProtectionPolicy -WorkloadType AzureFiles | Select -First 1)
```

**Issue:** Selects first available policy without validation. Policy name/requirements not verified.

**Impact:** May apply incorrect backup policy.

**Recommendation:** Add parameter for policy name or validate policy meets requirements.

---

### ⚠️ Minor Issues

8. **Missing Version Checks**
   - Scripts assume Az modules/CLI are installed
   - No validation of minimum required versions
   - **Recommendation:** Add version checks in critical scripts

9. **Limited Progress Output**
   - Minimal user feedback during execution
   - **Recommendation:** Add `Write-Host` or `echo` statements for key operations

10. **Inconsistent Formatting**
    - Mixed line lengths in bash scripts
    - **Files:** `enable-diagnostics.sh:8`, `add-custom-script-extension.sh:8`
    - **Recommendation:** Use multi-line format for readability

11. **No Cleanup Scripts**
    - Scripts create resources but no deletion/cleanup counterparts
    - **Recommendation:** Add cleanup scripts for exam practice

---

## Security Review

### ✅ Security Strengths

1. **Web Application Firewall Configuration**
   - WAF in Prevention mode (not Detection)
   - OWASP 3.2 ruleset
   - File: `deploy-app-gateway-waf.bicep:30-35`

2. **Conditional Access Policy**
   - Enforces MFA for all users
   - Excludes trusted locations only
   - Zero-trust approach
   - File: `conditional-access-policy.ps1:7-18`

3. **Least Privilege via PIM** (intent)
   - Time-limited role activation (4 hours)
   - Justification required
   - File: `enable-pim.ps1:29-34`

4. **Secure Communication**
   - HTTP/2 enabled on Application Gateway
   - File: `deploy-app-gateway-waf.bicep:29`

### ⚠️ Security Concerns

1. **Generic PIM Justification** (LOW)
   - **File:** `enable-pim.ps1:33`
   - **Issue:** Hardcoded reason "Exam-style elevation"
   - **Risk:** May not meet audit/compliance requirements
   - **Recommendation:** Accept justification as parameter

2. **No Secret Management** (MODERATE)
   - No examples of Key Vault integration
   - **Recommendation:** Add example showing secure credential handling

3. **VM Admin Credentials** (MODERATE)
   - **File:** `vmss.bicep`
   - **Issue:** No admin authentication configuration (template incomplete)
   - **Recommendation:** Add SSH key parameter, avoid password authentication

4. **Public IP Exposure** (LOW)
   - VMSS gets public IP by default
   - **File:** `vmss-autoscale.ps1:16`
   - **Recommendation:** Add note about production use of private endpoints

---

## Best Practices Compliance

### ✅ Following Best Practices

| Practice | Status | Evidence |
|----------|--------|----------|
| Infrastructure as Code | ✅ | Bicep modules for repeatable deployments |
| CI/CD Integration | ✅ | GitHub Actions with linting |
| Script Documentation | ✅ | PowerShell comment-based help |
| Error Handling | ✅ | Bash strict mode, PowerShell -ErrorAction |
| Parameterization | ✅ | No hardcoded resource names (mostly) |
| Resource Tagging | ⚠️ | Not implemented (should add) |
| Naming Conventions | ✅ | Consistent kebab-case for files |
| API Version Pinning | ✅ | Bicep templates use specific API versions |

### ❌ Missing Best Practices

1. **Resource Tagging**
   - No tags for cost tracking, environment, owner
   - **Recommendation:** Add tag parameters to Bicep modules

2. **Logging and Monitoring**
   - Scripts don't log their own execution
   - **Recommendation:** Add audit logging to PowerShell scripts

3. **Validation/Testing**
   - No automated tests
   - No test parameter files
   - **Recommendation:** Add Pester tests for PowerShell, Bicep what-if validation

4. **Change Management**
   - No CHANGELOG.md
   - **Recommendation:** Track changes for educational value

---

## CI/CD Pipeline Review

**File:** `pipelines/github-actions-ci.yml`

### ✅ Strengths
- Runs on both push and PR
- Multiple validation stages (Bicep, PowerShell, Bash)
- Uses official Microsoft actions
- Uses latest checkout action (v4)

### ⚠️ Observations
1. **Limited Bicep Validation**
   - Line 16 only validates modules, not scripts directory
   - **Recommendation:** Add `find scripts -name '*.bicep'` as well

2. **No Integration Tests**
   - Only static analysis, no deployment tests
   - **Note:** Appropriate for educational repo (avoids Azure costs)

3. **PSScriptAnalyzer Settings**
   - Uses default rules
   - **Recommendation:** Add `.pssa-settings.psd1` for custom rules

---

## Recommendations

### Immediate (Fix Before Use)

1. ✅ **Fix `enable-azfiles-backup.ps1:8`** - Remove or replace invalid cmdlet
2. ✅ **Fix `create-log-alert-rule.ps1:9`** - Parameterize email address
3. ✅ **Fix `add-custom-script-extension.sh:8`** - Properly escape JSON
4. ⚠️ **Document `deploy-app-gateway-waf.bicep`** - Add comment about incomplete status

### Short-term (Improve Quality)

5. Add `.gitignore` file (exclude `.DS_Store`, `*.log`, `.env`, etc.)
6. Add example parameter files (`.json` or `.parameters.json`)
7. Implement actual PIM activation or rename script
8. Add resource tags to all Bicep deployments
9. Improve idempotency of alert rule script
10. Add version validation to scripts

### Long-term (Enhance Repository)

11. Add Pester tests for PowerShell scripts
12. Add cleanup/deletion scripts for each creation script
13. Create CHANGELOG.md
14. Add CONTRIBUTING.md with guidelines
15. Add more comprehensive examples in README
16. Consider adding Terraform equivalents for comparison
17. Add cost estimation comments

---

## File-by-File Summary

| File | Status | Issues | Priority |
|------|--------|--------|----------|
| `enable-pim.ps1` | ⚠️ | Doesn't actually use PIM | MODERATE |
| `conditional-access-policy.ps1` | ✅ | None | - |
| `create-vnet-peering.sh` | ✅ | None | - |
| `deploy-app-gateway-waf.bicep` | ❌ | Incomplete template | HIGH |
| `vmss-autoscale.ps1` | ✅ | Minor: missing tags | LOW |
| `add-custom-script-extension.sh` | ❌ | Malformed JSON | CRITICAL |
| `enable-azfiles-backup.ps1` | ❌ | Invalid cmdlet | CRITICAL |
| `storage-lifecycle-policy.json` | ✅ | None | - |
| `create-log-alert-rule.ps1` | ❌ | Hardcoded email | CRITICAL |
| `enable-diagnostics.sh` | ✅ | Minor: formatting | LOW |
| `vnet.bicep` | ✅ | None | - |
| `vmss.bicep` | ✅ | Minor: no auth config | LOW |
| `github-actions-ci.yml` | ✅ | Could validate more | LOW |

---

## Conclusion

This repository provides a **solid foundation** for AZ-104 exam preparation with well-organized, production-oriented scripts. The modular structure and CI/CD integration demonstrate professional development practices.

However, **3 critical bugs** prevent immediate production use:
1. Invalid PowerShell cmdlet in backup script
2. Hardcoded email in alert script
3. Malformed JSON in VM extension script

After addressing these issues, this repository would serve as an excellent reference for Azure administrators preparing for certification or implementing similar automation.

**Recommended Next Steps:**
1. Fix all critical issues identified above
2. Add `.gitignore` and example parameter files
3. Complete or document the Application Gateway template
4. Add automated tests for continuous quality improvement

---

## Appendix: Detailed Statistics

### Lines of Code by Language
- PowerShell: ~125 lines
- Bash: ~35 lines
- Bicep: ~75 lines
- JSON: ~28 lines
- YAML: ~20 lines

### Script Complexity
- **Simple** (< 20 lines): 6 scripts
- **Moderate** (20-40 lines): 4 scripts
- **Complex** (> 40 lines): 0 scripts

### Azure Services Covered
1. Microsoft Entra ID (formerly Azure AD)
2. Virtual Networks
3. Application Gateway
4. Virtual Machine Scale Sets
5. Storage Accounts
6. Recovery Services Vault
7. Azure Monitor
8. Log Analytics

---

**Review completed successfully.**
**For questions or clarifications, please open an issue in the repository.**
