# AuditKit Troubleshooting Guide

## Table of Contents
1. [Common Issues](#common-issues)
2. [Authentication Problems](#authentication-problems)
3. [Scanning Errors](#scanning-errors)
4. [Report Generation Issues](#report-generation-issues)
5. [Performance Problems](#performance-problems)
6. [Integration Issues](#integration-issues)
7. [Debugging Tips](#debugging-tips)

## Common Issues

### Installation Problems

#### Go Version Error
```
Error: requires Go 1.19 or higher
```
**Solution:**
```bash
# Check Go version
go version

# Update Go
# macOS
brew upgrade go

# Linux
sudo rm -rf /usr/local/go
wget https://go.dev/dl/go1.21.0.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.21.0.linux-amd64.tar.gz
```

#### Module Download Failures
```
Error: module download failed: connection timeout
```
**Solution:**
```bash
# Use proxy
go env -w GOPROXY=https://proxy.golang.org,direct

# Clear module cache
go clean -modcache

# Retry
go mod download
```

### Build Errors

#### Missing Dependencies
```
Error: package github.com/aws/aws-sdk-go-v2/service/s3 not found
```
**Solution:**
```bash
# Update dependencies
go mod tidy

# Force download
go mod download

# Rebuild
go build ./cmd/auditkit
```

## Authentication Problems

### AWS Authentication

#### No Credentials Found
```
Error: failed to load AWS config: no valid credential sources found
```
**Solution:**
```bash
# Option 1: Configure AWS CLI
aws configure
# Enter: Access Key ID, Secret Access Key, Region

# Option 2: Use environment variables
export AWS_ACCESS_KEY_ID="your-key"
export AWS_SECRET_ACCESS_KEY="your-secret"
export AWS_DEFAULT_REGION="us-east-1"

# Option 3: Use profile
auditkit scan -profile production
```

#### Invalid Credentials
```
Error: AWS connection failed: InvalidUserID.NotFound
```
**Solution:**
```bash
# Verify credentials
aws sts get-caller-identity

# Check profile
aws sts get-caller-identity --profile production

# Ensure correct permissions (read-only is sufficient)
```

#### MFA Required
```
Error: Access denied: MFA required
```
**Solution:**
```bash
# Get MFA token
aws sts get-session-token \
  --serial-number arn:aws:iam::123456789012:mfa/username \
  --token-code 123456

# Export temporary credentials
export AWS_ACCESS_KEY_ID=<temp-access-key>
export AWS_SECRET_ACCESS_KEY=<temp-secret-key>
export AWS_SESSION_TOKEN=<session-token>
```

### Azure Authentication

#### No Azure Credentials
```
Error: AZURE_SUBSCRIPTION_ID environment variable not set
```
**Solution:**
```bash
# Option 1: Azure CLI login
az login
export AZURE_SUBSCRIPTION_ID=$(az account show --query id -o tsv)

# Option 2: Service Principal
export AZURE_CLIENT_ID="your-app-id"
export AZURE_CLIENT_SECRET="your-password"
export AZURE_TENANT_ID="your-tenant"
export AZURE_SUBSCRIPTION_ID="your-subscription"
```

#### Subscription Not Found
```
Error: Subscription 'xxx' not found
```
**Solution:**
```bash
# List available subscriptions
az account list --output table

# Set correct subscription
az account set --subscription "subscription-name"
export AZURE_SUBSCRIPTION_ID="correct-id"
```

## Scanning Errors

### API Rate Limiting

#### AWS Throttling
```
Error: RequestLimitExceeded: Rate exceeded
```
**Solution:**
```bash
# Scan specific services to reduce API calls
auditkit scan -services s3,iam

# Add delays (modify code)
# In scanner.go, add:
time.Sleep(100 * time.Millisecond)
```

#### Azure Rate Limits
```
Error: Too many requests
```
**Solution:**
```bash
# Reduce parallel operations
# Scan services sequentially
auditkit scan -services storage
auditkit scan -services network
```

### Permission Errors

#### Insufficient AWS Permissions
```
Error: User is not authorized to perform: s3:GetBucketPublicAccessBlock
```
**Solution:**
Create IAM policy with required permissions:
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": [
      "s3:ListAllMyBuckets",
      "s3:GetBucketPublicAccessBlock",
      "s3:GetBucketEncryption",
      "s3:GetBucketVersioning",
      "s3:GetBucketLogging",
      "iam:ListUsers",
      "iam:GetAccountPasswordPolicy",
      "iam:ListAccessKeys",
      "iam:GetAccessKeyLastUsed",
      "iam:ListMFADevices",
      "iam:GetAccountSummary",
      "ec2:DescribeInstances",
      "ec2:DescribeSecurityGroups",
      "ec2:DescribeVolumes",
      "cloudtrail:DescribeTrails",
      "cloudtrail:GetTrailStatus",
      "config:DescribeConfigurationRecorders",
      "guardduty:ListDetectors",
      "guardduty:GetDetector"
    ],
    "Resource": "*"
  }]
}
```

#### Azure Permission Denied
```
Error: AuthorizationFailed: does not have authorization
```
**Solution:**
Assign "Reader" role:
```bash
# Assign reader role
az role assignment create \
  --assignee <service-principal-id> \
  --role "Reader" \
  --scope "/subscriptions/<subscription-id>"

# For Graph API access
az ad app permission add \
  --id <app-id> \
  --api 00000003-0000-0000-c000-000000000000 \
  --api-permissions User.Read.All=Role
```

### Service-Specific Errors

#### S3 Region Mismatch
```
Error: BucketRegionError: incorrect region
```
**Solution:**
```bash
# Use global S3 endpoint
export AWS_S3_USE_GLOBAL_ENDPOINT=true

# Or specify region per bucket in code
```

#### CloudTrail Not Configured
```
Error: No CloudTrail trails found
```
**Solution:**
1. This is a legitimate finding - CloudTrail should be enabled
2. To fix: Enable CloudTrail in AWS Console
3. Scanner will report as FAIL (correct behavior)

## Report Generation Issues

### PDF Generation Errors

#### Font/Unicode Issues
```
Error: Unicode character not supported
```
**Solution:**
The PDF library has limited Unicode support. The code includes cleanString() function to handle this:
```go
// Already implemented in pdf.go
func cleanString(s string) string {
    // Removes non-ASCII characters
}
```

#### Large Report Crashes
```
Error: runtime: out of memory
```
**Solution:**
```bash
# Increase memory limit
GOGC=200 ./auditkit scan -format pdf

# Or scan specific frameworks
auditkit scan -framework soc2 -format pdf
```

### HTML Report Issues

#### Browser Compatibility
Some older browsers may not display correctly.
**Solution:**
- Use modern browsers (Chrome, Firefox, Safari, Edge)
- Report includes fallback CSS for older browsers

## Performance Problems

### Slow Scans

#### Full Account Scan Taking Hours
**Solution:**
```bash
# Scan specific services
auditkit scan -services s3,iam,ec2

# Scan specific framework
auditkit scan -framework soc2

# Use verbose to see progress
auditkit scan -verbose
```

#### Memory Usage High
**Solution:**
```bash
# Limit concurrent operations
# Modify in code: scanner.go
# Reduce worker pool size

# Or scan in batches
auditkit scan -services s3
auditkit scan -services iam
```

### Timeout Issues

#### API Call Timeouts
```
Error: context deadline exceeded
```
**Solution:**
Increase timeouts in code:
```go
// In scanner initialization
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Minute)
```

## Integration Issues

### ScubaGear Integration

#### File Not Found
```
Error: ScubaGear file not found: ScubaResults.json
```
**Solution:**
```bash
# Verify file exists
ls -la ScubaResults.json

# Check file path
auditkit integrate -source scubagear -file ./ScubaResults/ScubaResults.json
```

#### Invalid JSON Format
```
Error: invalid character 'ï' looking for beginning of value
```
**Solution:**
```bash
# Check for BOM or encoding issues
file ScubaResults.json

# Convert encoding if needed
iconv -f UTF-16 -t UTF-8 ScubaResults.json > converted.json
```

#### Missing Mappings
```
Error: ScubaGear mappings not found
```
**Solution:**
```bash
# Ensure mappings directory exists
ls scanner/mappings/scubagear/

# Should contain:
# - entra.json
# - exo.json
# - sharepoint.json
# etc.
```

## Debugging Tips

### Enable Verbose Output

```bash
# See what's happening
auditkit scan -verbose

# Shows:
# - Which checks are running
# - API calls being made
# - Errors in real-time
```

### Check Specific Services

```bash
# Isolate problematic service
auditkit scan -services s3 -verbose
```

### Use JSON Output for Debugging

```bash
# Get raw results
auditkit scan -format json > debug.json

# Examine specific control
jq '.controls[] | select(.status == "ERROR")' debug.json
```

### Common Debug Patterns

#### Check Authentication
```bash
# AWS
aws sts get-caller-identity

# Azure
az account show
```

#### Test API Access
```bash
# AWS S3
aws s3 ls

# Azure Storage
az storage account list
```

#### Verify Permissions
```bash
# AWS IAM Simulator
aws iam simulate-principal-policy \
  --policy-source-arn $(aws sts get-caller-identity --query Arn --output text) \
  --action-names s3:GetBucketPublicAccessBlock \
  --resource-arns "*"
```

### Log Analysis

#### Enable Debug Logging
Add to code for troubleshooting:
```go
// In main.go
if verbose {
    log.SetLevel(log.DebugLevel)
}

// In checks
log.Debugf("Checking bucket: %s", bucketName)
```

#### Common Log Patterns
```bash
# Find all errors
./auditkit scan -verbose 2>&1 | grep -i error

# Find specific service issues
./auditkit scan -verbose 2>&1 | grep -i s3

# Save logs for analysis
./auditkit scan -verbose > scan.log 2>&1
```

### Getting Help

1. **Check Error Message**: Most errors include helpful context
2. **Review Documentation**: Check relevant section in docs
3. **Enable Verbose Mode**: Get detailed output
4. **Check GitHub Issues**: Known issues and solutions
5. **File New Issue**: Include:
   - AuditKit version (`auditkit version`)
   - Cloud provider and region
   - Error message
   - Verbose output
   - Steps to reproduce