# Technical Architecture & Design Decisions

This document provides comprehensive technical documentation for the Terraform Provider for Stalwart Mail Server, covering architecture, design decisions, implementation patterns, and guidelines for contributors.

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Core Design Principles](#core-design-principles)
3. [Additive Array Management Pattern](#additive-array-management-pattern)
4. [Stalwart Management API](#stalwart-management-api)
5. [API Client Architecture](#api-client-architecture)
6. [Resource Lifecycle Management](#resource-lifecycle-management)
7. [Error Handling Strategy](#error-handling-strategy)
8. [Data Sources vs Resources](#data-sources-vs-resources)
9. [Validation Framework](#validation-framework)
10. [Testing Strategy](#testing-strategy)
11. [Common Pitfalls & Best Practices](#common-pitfalls--best-practices)
12. [Code Quality & Pre-Push Checklist](#code-quality--pre-push-checklist)

---

## Architecture Overview

### Component Structure

```
terraform-provider-stalwart/
├── internal/provider/
│   ├── provider.go              # Provider definition & configuration
│   ├── client.go                # Stalwart API client
│   ├── resource_*.go            # Resource implementations (Domain, Group, Account)
│   ├── data_source_*.go         # Data source implementations
│   ├── utils.go                 # Shared utility functions
│   └── *_test.go                # Unit and acceptance tests
└── main.go                      # Provider entry point
```

### Technology Stack

- **Framework**: HashiCorp Terraform Plugin Framework (v6)
- **Language**: Go 1.21+
- **API Protocol**: REST/JSON over HTTPS
- **Authentication**: Bearer token (API key)

---

## Core Design Principles

### 1. Idempotency First

**Principle**: All resource operations must be idempotent. Running the same operation multiple times should produce the same result without errors.

**Implementation**:
- Create operations check for existing resources and import them instead of failing
- Update operations compare current state with desired state before making changes
- Delete operations treat "not found" as success

**Example** (from `resource_domain.go:111`):
```go
// Check if domain already exists
if isNameFieldAlreadyExistsError(err) {
    // Domain exists - import and update it instead
    tflog.Info(ctx, fmt.Sprintf("Domain '%s' already exists, importing and updating", data.Domain.ValueString()))
    // ... perform import and update
}
```

### 2. State Separation Pattern

**Principle**: Distinguish between three types of state:
1. **Terraform Config**: What the user declares in their `.tf` files
2. **Terraform State**: What this specific configuration manages
3. **API State**: The actual state in Stalwart server

**Why**: In monorepo setups with multiple domain configurations, the same account/group may be managed by multiple Terraform configurations. Each configuration should only track what IT adds/removes, not the complete API state.

### 3. Minimal API Calls

**Principle**: Minimize API requests to reduce latency and respect rate limits.

**Implementation**:
- Batch operations where possible (PATCH with multiple actions)
- Skip API calls when no changes are detected
- Use exponential backoff for rate limit handling

**Example** (from `client.go:207`):
```go
// If no changes, return early
if len(actions) == 0 {
    return nil
}
```

---

## Additive Array Management Pattern

### Problem Statement

In traditional Terraform providers, resource state matches API state exactly. This creates problems in monorepo scenarios:

**Traditional Approach** (❌ Not used):
```hcl
# Domain 1 config
resource "stalwart_account" "admin" {
  aliases = concat(
    data.stalwart_account.admin.aliases,  # Current state from API
    ["admin@domain1.com"]                 # What this config adds
  )
}

# Domain 2 config
resource "stalwart_account" "admin" {
  aliases = concat(
    data.stalwart_account.admin.aliases,  # Current state from API
    ["admin@domain2.com"]                 # What this config adds
  )
}
```

**Problems**:
- Verbose `data + concat` boilerplate
- Race conditions between configs
- Dependency on data sources
- Unclear ownership of array items

### Solution: Additive Array Management

**New Approach** (✅ Implemented):
```hcl
# Domain 1 config
resource "stalwart_account" "admin" {
  aliases = ["admin@domain1.com"]  # Only what THIS config manages
}

# Domain 2 config
resource "stalwart_account" "admin" {
  aliases = ["admin@domain2.com"]  # Only what THIS config manages
}

# Use data source to see merged reality
data "stalwart_account" "admin" {
  name = "admin"
}

output "all_aliases" {
  value = data.stalwart_account.admin.aliases  # Shows ["admin@domain1.com", "admin@domain2.com"]
}
```

### Implementation Details

#### Create Operation (`resource_account.go:122-219`)

```go
// Extract config arrays (what THIS configuration wants to manage)
configAliases := extractListFromModel(ctx, data.Aliases, &resp.Diagnostics)
configGroups := extractListFromModel(ctx, data.Groups, &resp.Diagnostics)
configRoles := extractListFromModel(ctx, data.Roles, &resp.Diagnostics)

// Try to create account
_, err := r.client.CreateAccountPrincipal(ctx, ...)
if err != nil {
    if isNameFieldAlreadyExistsError(err) {
        // Account exists - fetch current API state
        existingAccount, readErr := r.client.GetPrincipal(ctx, data.Name.ValueString())

        // Extract existing arrays from API
        existingEmails := getStringArray(existingAccount["emails"])
        existingGroups := getStringArray(existingAccount["memberOf"])
        existingRoles := getStringArray(existingAccount["roles"])

        // MERGE: existing + config items (deduplicated)
        mergedEmails := mergeStringArrays(existingEmails, createEmails)
        mergedGroups := mergeStringArrays(existingGroups, configGroups)
        mergedRoles := mergeStringArrays(existingRoles, configRoles)

        // Update API with merged state
        updateErr := r.client.UpdateAccountPrincipal(ctx, ..., mergedEmails, mergedGroups, mergedRoles, ...)
    }
}

// Save only managed items to state (NOT full API state)
sort.Strings(configAliases)
aliasesList, _ := types.ListValueFrom(ctx, types.StringType, configAliases)
data.Aliases = aliasesList
```

**Key Points**:
1. On create, if resource exists, **merge** config items with existing API items
2. Save only **config items** to state, not full API state
3. Other configurations' items remain in API but not in this config's state

#### Read Operation (`resource_account.go:221-258`)

```go
// Update only non-array fields from API
if name, ok := account["name"].(string); ok {
    data.Name = types.StringValue(name)
}
if description, ok := account["description"].(string); ok {
    data.Description = types.StringValue(description)
}

// Update primary email if it changed in the API
emailsList := getStringArray(account["emails"])
if len(emailsList) > 0 {
    data.Email = types.StringValue(emailsList[0])
}

// NOTE: Aliases, Groups, and Roles are NOT updated from API during Read
// State tracks only what this configuration manages, not the full API state
// Use data source to view full merged reality
```

**Key Points**:
1. Update scalar fields (name, description, primary email) from API
2. **Do NOT** update array fields from API
3. Arrays remain as-is in state (preserving managed items)
4. Use data source to see full API state

#### Update Operation (`resource_account.go:260-347`)

```go
var data AccountResourceModel
var priorData AccountResourceModel

// Read both new config and prior state
resp.Diagnostics.Append(req.Plan.Get(ctx, &data)...)
resp.Diagnostics.Append(req.State.Get(ctx, &priorData)...)

// Extract new config and prior state arrays
newAliases := extractListFromModel(ctx, data.Aliases, &resp.Diagnostics)
priorAliases := extractListFromModel(ctx, priorData.Aliases, &resp.Diagnostics)

// Fetch current API state
existingAccount, err := r.client.GetPrincipal(ctx, data.Name.ValueString())
apiEmails := getStringArray(existingAccount["emails"])

// Calculate diff: what to add and what to remove
aliasesToAdd := diffStringArrays(newAliases, priorAliases)       // In new but not in prior
aliasesToRemove := diffStringArrays(priorAliases, newAliases)   // In prior but not in new

// Apply diff to API state (preserving non-managed items)
updatedAliases := applyArrayDiff(apiEmails[1:], aliasesToAdd, aliasesToRemove)

// Update API
updatedEmails := []string{data.Email.ValueString()}
updatedEmails = append(updatedEmails, updatedAliases...)
updateErr := r.client.UpdateAccountPrincipal(ctx, ..., updatedEmails, ...)
```

**Key Points**:
1. Compare **new config** vs **prior state** (NOT vs API state)
2. Calculate diff: items to add and items to remove
3. Fetch current API state
4. Apply diff to API state (preserving non-managed items)
5. Save only managed items to state

**Helper Functions** (`resource_account.go:560-616`):

```go
// diffStringArrays returns items in array 'a' that are not in array 'b'
func diffStringArrays(a, b []string) []string {
    bSet := make(map[string]bool)
    for _, item := range b {
        bSet[item] = true
    }
    result := make([]string, 0)
    for _, item := range a {
        if !bSet[item] {
            result = append(result, item)
        }
    }
    return result
}

// applyArrayDiff applies add and remove operations to an array
func applyArrayDiff(current, toAdd, toRemove []string) []string {
    itemSet := make(map[string]bool)
    for _, item := range current {
        itemSet[item] = true
    }
    for _, item := range toRemove {
        delete(itemSet, item)
    }
    for _, item := range toAdd {
        itemSet[item] = true
    }
    result := make([]string, 0, len(itemSet))
    for item := range itemSet {
        result = append(result, item)
    }
    return result
}
```

#### Delete Operation (`resource_account.go:349-423`)

```go
// Extract managed arrays from state
stateAliases := extractListFromModel(ctx, data.Aliases, &resp.Diagnostics)
stateGroups := extractListFromModel(ctx, data.Groups, &resp.Diagnostics)
stateRoles := extractListFromModel(ctx, data.Roles, &resp.Diagnostics)

// Fetch current API state
existingAccount, err := r.client.GetPrincipal(ctx, data.Name.ValueString())
apiEmails := getStringArray(existingAccount["emails"])
apiGroups := getStringArray(existingAccount["memberOf"])
apiRoles := getStringArray(existingAccount["roles"])

// Remove only managed items from API state
updatedAliases := removeFromArray(apiEmails[1:], stateAliases)
updatedGroups := removeFromArray(apiGroups, stateGroups)
updatedRoles := removeFromArray(apiRoles, stateRoles)

// Get secrets from state - needed for update
stateSecrets := extractListFromModel(ctx, data.Secrets, &resp.Diagnostics)

// Update account with managed items removed (NOT delete principal)
updateErr := r.client.UpdateAccountPrincipal(ctx, ..., updatedEmails, updatedGroups, updatedRoles, stateSecrets)
```

**Key Points**:
1. Extract managed arrays from **state** (not config)
2. Fetch current API state
3. Remove only **managed items** from API arrays
4. Update account (don't delete principal)
5. Account remains if other configs manage it
6. **Important**: Pass secrets from state to prevent authentication loss

### Benefits of This Pattern

✅ **No Data Source Boilerplate**: Users don't need `data + concat` in configs
✅ **Clear Ownership**: Each config clearly shows what IT manages
✅ **Safe Multi-Config**: Multiple configs can safely manage the same resource
✅ **Self-Healing**: If one config is destroyed, others re-add their items on next apply
✅ **Visibility**: Data sources show complete merged reality

### To-Dos

- ✅ Implement for `stalwart_account` resource (aliases, groups, roles)
- ✅ Implement for `stalwart_group` resource (aliases)
- ❌ NOT implemented for `stalwart_domain` (domains have no array fields)

### Not-To-Dos

❌ **Do NOT** update array fields during Read operations
❌ **Do NOT** save full API state to Terraform state
❌ **Do NOT** compare new config vs API state in Update (compare vs prior state)
❌ **Do NOT** delete principals during Delete (only remove managed items)

---

## Stalwart Management API

### Official Documentation

The Stalwart Management API is officially documented at: https://stalw.art/docs/api/management/endpoints/

This provider implements a subset of the Management API endpoints focused on principal (domain, group, account) management.

### API Architecture & Behavior

#### Base URL Structure

```
https://{server_hostname}/api/{endpoint}
```

**Examples**:
- `https://mail.example.com/api/principal` - Principal operations
- `https://mail.example.com/api/principal/username` - Specific principal
- `https://mail.example.com/api/dkim` - DKIM operations
- `https://mail.example.com/api/dns/records/domain.com` - DNS records

#### Authentication

All API requests use **Bearer token authentication**:

```http
Authorization: Bearer api_dGVycmFmb3JtOnFjZDUyZVcyOWQwNFNpMmdtQ0N0R0hCdERuWTJ6Vg==
```

**Important**: The API key must include the `api_` prefix. The provider does NOT add it automatically.

#### HTTP Status Codes (Critical Behavior)

**⚠️ Important API Quirk**: The Stalwart API does NOT always return useful HTTP status codes. Most responses return `200 OK` regardless of success or failure.

**Error Detection Pattern**:
```json
// Success response (HTTP 200)
{
  "data": 123
}

// Error response (also HTTP 200!)
{
  "error": "fieldAlreadyExists",
  "field": "name"
}
```

**Implementation** (`client.go:116-118`):
```go
if resp.StatusCode != http.StatusOK {
    return 0, fmt.Errorf("unexpected status code: %d, body: %s", resp.StatusCode, string(respBody))
}

// Even with HTTP 200, check for error key in response
if errorMsg, ok := result["error"]; ok {
    return 0, fmt.Errorf("API error: %v", errorMsg)
}
```

**Exception**: `404 Not Found` is properly returned when resources don't exist (`client.go:254`).

### Principal Types

Stalwart uses a unified "principal" concept with three types:

| Type | Purpose | Provider Resource |
|------|---------|-------------------|
| `domain` | Email domain | `stalwart_domain` |
| `group` | Email group/distribution list | `stalwart_group` |
| `individual` | Email account/user | `stalwart_account` |

### Core Endpoints Used

#### 1. Create Principal - `POST /api/principal`

**Purpose**: Create a new principal (domain, group, or account)

**Request Body** (Domain):
```json
{
  "type": "domain",
  "name": "example.com",
  "description": "Example Domain"
}
```

**Request Body** (Group):
```json
{
  "type": "group",
  "name": "support",
  "description": "Support Team",
  "emails": [
    "support@example.com",
    "help@example.com"
  ],
  "enabledPermissions": [
    "email-send",
    "email-receive"
  ]
}
```

**Request Body** (Account):
```json
{
  "type": "individual",
  "name": "john",
  "description": "John Doe",
  "secrets": ["password123"],
  "emails": [
    "john@example.com",
    "j.doe@example.com"
  ],
  "memberOf": ["support", "admin"],
  "roles": ["user"]
}
```

**Success Response** (HTTP 200):
```json
{
  "data": 123
}
```
*Returns the new principal ID*

**Error Response** (HTTP 200):
```json
{
  "error": "fieldAlreadyExists",
  "field": "name"
}
```

**Implementation**: `client.go:98-141`

#### 2. Read Principal - `GET /api/principal/{name}`

**Purpose**: Retrieve a specific principal by name

**Request**: No body required

**Success Response** (HTTP 200):
```json
{
  "data": {
    "id": 123,
    "type": "individual",
    "name": "john",
    "description": "John Doe",
    "emails": [
      "john@example.com",
      "j.doe@example.com"
    ],
    "memberOf": ["support", "admin"],
    "roles": ["user"],
    "secrets": "$argon2id$v=19$m=..."  // Hashed, cannot be compared
  }
}
```

**Error Response** (HTTP 200):
```json
{
  "error": "notFound"
}
```

**Implementation**: `client.go:144-176`

**Important Notes**:
- Secrets are returned hashed (Argon2), making comparison impossible
- We always send secrets during updates to prevent authentication loss
- Emails array: first item is primary email, rest are aliases

#### 3. Update Principal - `PATCH /api/principal/{name}`

**Purpose**: Update an existing principal using action-based format

**Request Body** (Action-Based):
```json
[
  {
    "action": "set",
    "field": "description",
    "value": "Updated Description"
  },
  {
    "action": "addItem",
    "field": "emails",
    "value": "new@example.com"
  },
  {
    "action": "removeItem",
    "field": "memberOf",
    "value": "old-group"
  },
  {
    "action": "set",
    "field": "secrets",
    "value": ["password123"]
  }
]
```

**Action Types**:
- `set`: Update a simple field or replace entire array
- `addItem`: Add one item to an array field
- `removeItem`: Remove one item from an array field

**Success Response** (HTTP 200):
```json
{
  "data": null
}
```

**Implementation**: `client.go:179-238, 534-645`

**Design Decision**: We calculate minimal set of actions by comparing current and desired states. This reduces API payload size and prevents unnecessary churn.

#### 4. Delete Principal - `DELETE /api/principal/{name}`

**Purpose**: Delete a principal

**Request**: No body required

**Success Response** (HTTP 200):
```json
{
  "data": null
}
```

**Error Response** (HTTP 404 or 200 with error key):
```json
{
  "error": "notFound"
}
```

**Implementation**: `client.go:241-280`

**Important**: We treat "notFound" as success for idempotency.

#### 5. List Principals - `GET /api/principal?types={type}`

**Purpose**: List principals of specific type(s)

**Query Parameters**:
- `types=domain` - List only domains
- `types=group` - List only groups
- `types=individual` - List only accounts
- `types=domain,group` - List multiple types

**Success Response** (HTTP 200):
```json
{
  "data": {
    "items": [
      {
        "id": 1,
        "type": "domain",
        "name": "example.com",
        "description": "Example Domain"
      },
      {
        "id": 2,
        "type": "individual",
        "name": "john",
        "description": "John Doe"
      }
    ],
    "total": 2
  }
}
```

**Implementation**: `client.go:283-358` (three variants for domain/group/account)

#### 6. Generate DKIM - `POST /api/dkim`

**Purpose**: Create DKIM signing key for a domain

**Request Body**:
```json
{
  "domain": "example.com",
  "algorithm": "ed25519"  // or "rsa"
}
```

**Success Response** (HTTP 200):
```json
{
  "data": null
}
```

**Error Response** (HTTP 200):
```json
{
  "error": "fieldAlreadyExists"  // DKIM key already exists
}
```

**Implementation**: `client.go:435-467`

**Design Decision**: Treat "fieldAlreadyExists" as success for idempotency.

#### 7. Get DNS Records - `GET /api/dns/records/{domain}`

**Purpose**: Retrieve required DNS records for a domain (MX, SPF, DKIM, DMARC)

**Request**: No body required

**Success Response** (HTTP 200):
```json
{
  "data": [
    {
      "type": "MX",
      "name": "example.com",
      "content": "10 mail.example.com"
    },
    {
      "type": "TXT",
      "name": "example.com",
      "content": "v=spf1 mx -all"
    },
    {
      "type": "TXT",
      "name": "_dmarc.example.com",
      "content": "v=DMARC1; p=reject; rua=mailto:postmaster@example.com"
    },
    {
      "type": "TXT",
      "name": "default._domainkey.example.com",
      "content": "v=DKIM1; k=ed25519; p=..."
    }
  ]
}
```

**Implementation**: `client.go:400-432`

### API Dependency Rules

The Stalwart API enforces certain dependency rules:

#### ✅ Domain Must Exist Before Group/Account Creation

**Rule**: Groups and accounts with emails require the domain to exist first.

**Example**:
```go
// ❌ This will FAIL if example.com domain doesn't exist
CreateGroupPrincipal(ctx, "support", "Support Team", []string{"support@example.com"})

// ✅ This is the correct order
CreatePrincipal(ctx, "example.com", "Example Domain")  // Create domain first
CreateGroupPrincipal(ctx, "support", "Support Team", []string{"support@example.com"})  // Then create group
```

**Error if domain doesn't exist**:
```json
{
  "error": "invalidValue",
  "field": "emails"
}
```

**Provider Handling**: The provider relies on Terraform's dependency graph to ensure domains are created before groups/accounts that use them.

#### ⚠️ Domain Deletion Doesn't Fail Even with Dependents

**Observation**: When a domain is deleted, groups and accounts that use emails from that domain do NOT fail.

**Behavior**:
1. Domain `example.com` is deleted
2. Account `john` with email `john@example.com` continues to exist
3. The email `john@example.com` remains in the account's emails array
4. **No error is returned** from the API

**Implication**: Orphaned emails can exist in the system. The provider doesn't prevent this as it follows Terraform's destroy order.

**Example**:
```bash
# This works without error, even though example.com has accounts
terraform destroy -target=stalwart_domain.example
```

#### ✅ Group Deletion Cleans Up Memberships

**Rule**: When a group is deleted, all account memberships to that group are automatically removed.

**Behavior**:
1. Group `support` is deleted
2. Account `john` with `memberOf: ["support", "admin"]` is automatically updated
3. Account's `memberOf` becomes `["admin"]`
4. **This happens automatically** without provider intervention

**Example**:
```bash
# Delete group - all account memberships are auto-removed
terraform destroy -target=stalwart_group.support
```

**Provider Handling**: The provider doesn't need to clean up memberships manually. The API handles this.

### API Response Patterns

#### Success Pattern

```json
{
  "data": <value>  // Can be ID (number), null, object, or array
}
```

#### Error Pattern (still HTTP 200)

```json
{
  "error": "<error_type>",
  "field": "<field_name>"  // Optional, present for field-specific errors
}
```

**Common Error Types**:
- `fieldAlreadyExists` - Resource already exists (field usually = "name")
- `notFound` - Resource doesn't exist
- `invalidValue` - Invalid value for a field
- `missingField` - Required field is missing

### API Quirks & Workarounds

#### 1. HTTP 200 for Errors

**Quirk**: Most errors return HTTP 200 instead of 4xx/5xx status codes.

**Workaround**: Always parse response body and check for `error` key, even when status is 200.

**Implementation** (`client.go:125-133`):
```go
// Check for error key even with HTTP 200
if errorMsg, ok := result["error"]; ok {
    if errorMsg == "fieldAlreadyExists" {
        // Special handling for already-exists case
        return c.GetPrincipalIDByName(ctx, domain)
    }
    return 0, fmt.Errorf("API error: %v", errorMsg)
}
```

#### 2. Secrets Cannot Be Compared

**Quirk**: Secrets are hashed (Argon2) and returned as encrypted strings.

**Workaround**: Always use `set` action for secrets, never try to compare.

**Implementation** (`client.go:749-756`):
```go
// We cannot compare secrets, so always "set" the entire array
// This is idempotent - sending same secrets multiple times is safe
actions = append(actions, map[string]interface{}{
    "action": "set",
    "field":  "secrets",
    "value":  secrets,
})
```

#### 3. Primary Email Position Matters

**Quirk**: In the `emails` array, the first item is always the primary email.

**Pattern**:
```json
{
  "emails": [
    "primary@example.com",   // Index 0 = primary email
    "alias1@example.com",    // Index 1+ = aliases
    "alias2@example.com"
  ]
}
```

**Provider Handling** (`resource_account.go`):
```go
// Build emails array with primary first
emails := []string{data.Email.ValueString()}
emails = append(emails, aliases...)
```

#### 4. Domain Deletion Doesn't Cascade

**Quirk**: Deleting a domain doesn't delete or fail on dependent groups/accounts.

**Observation**: Emails with deleted domains remain in the system but become orphaned.

**Provider Handling**: Relies on Terraform's dependency graph. If dependencies are properly declared, Terraform will destroy in the correct order (accounts → groups → domains).

### Rate Limiting

The API implements rate limiting and returns `HTTP 429 Too Many Requests`.

**Provider Handling** (`client.go:44-92`):
- Retry up to 5 times with exponential backoff
- Backoff schedule: 1s, 2s, 4s, 8s, 16s
- Total max wait: ~31 seconds

**Implementation**:
```go
// Retry up to 5 times with exponential backoff
for attempt := 0; attempt <= maxRetries; attempt++ {
    resp, err := c.getHTTPClient().Do(req)

    if resp.StatusCode != http.StatusTooManyRequests {
        return resp, nil
    }

    // Wait with exponential backoff
    backoff := time.Duration(1<<uint(attempt)) * time.Second
    time.Sleep(backoff)
}
```

### Bruno Collection Reference

A complete Bruno API collection demonstrating all endpoints is available at:
```
C:\Users\sam\Desktop\Stalwart\
```

**Collection Structure**:
```
Stalwart/
├── collection.bru          # Base configuration
├── Domains/
│   ├── Create Domain.bru
│   ├── Read Domain.bru
│   ├── Delete Domain.bru
│   ├── List Domains.bru
│   ├── Generate DNS Records.bru
│   ├── Generate Ed25519 DKIM.bru
│   └── Generate RSA DKIM.bru
├── Groups/
│   ├── Create Group.bru
│   ├── Read Group.bru
│   ├── Delete Group.bru
│   └── List Groups.bru
└── Accounts/
    ├── Create Account.bru
    ├── Read Account.bru
    ├── Update Account.bru
    ├── Delete Account.bru
    └── List Accounts.bru
```

**Variables** (from `collection.bru`):
```javascript
base_url: https://iris.cloud.olandiz.com/api
domain_name: example.org
group_name: test
account_name: tester
```

---

## API Client Architecture

### Client Structure (`client.go:14-29`)

```go
type StalwartClient struct {
    ServerHostname string
    ApiKey         string
    UserAgent      string
    httpClient     *http.Client
}

func (c *StalwartClient) getHTTPClient() *http.Client {
    if c.httpClient == nil {
        c.httpClient = &http.Client{
            Timeout: 30 * time.Second, // Default timeout for API calls
        }
    }
    return c.httpClient
}
```

**Design Decision**: Lazy initialization of HTTP client to support connection pooling and proper timeout handling.

### Request Handling with Retry Logic (`client.go:32-95`)

**Exponential Backoff for Rate Limiting**:

```go
// Retry up to 5 times with exponential backoff
maxRetries := 5
for attempt := 0; attempt <= maxRetries; attempt++ {
    resp, err := c.getHTTPClient().Do(req)
    if err != nil {
        return nil, fmt.Errorf("error executing request: %w", err)
    }

    // If not rate limited, return immediately
    if resp.StatusCode != http.StatusTooManyRequests {
        return resp, nil
    }

    // If we've exhausted retries, return the rate limit error
    if attempt == maxRetries {
        // ... return error
    }

    resp.Body.Close()

    // Wait with exponential backoff: 1s, 2s, 4s, 8s, 16s
    backoff := time.Duration(1<<uint(attempt)) * time.Second
    time.Sleep(backoff)
}
```

**Backoff Schedule**:
- Attempt 0: 1s delay
- Attempt 1: 2s delay
- Attempt 2: 4s delay
- Attempt 3: 8s delay
- Attempt 4: 16s delay
- Total max wait: ~31 seconds

### Authentication (`client.go:57-63`)

```go
// Use Bearer auth with full API key (including "api_" prefix)
req.Header.Set("Authorization", fmt.Sprintf("Bearer %s", c.ApiKey))
req.Header.Set("Accept", "application/json")
req.Header.Set("Content-Type", "application/json")
if c.UserAgent != "" {
    req.Header.Set("User-Agent", c.UserAgent)
}
```

**Important**: API key must include the `api_` prefix. The provider does NOT add it automatically.

### PATCH-based Updates (`client.go:534-570`)

Stalwart API uses an action-based PATCH format instead of replacing entire objects:

```go
// Build the patch actions array
var actions []map[string]interface{}

// Update simple fields
if action := buildSimpleFieldAction(current, "name", newName); action != nil {
    actions = append(actions, *action)
}

// Update array fields
currentEmails := getStringArray(current["emails"])
actions = append(actions, buildArrayUpdateActions("emails", currentEmails, emails)...)
```

**Action Types**:
- `set`: Update a simple field value
- `addItem`: Add an item to an array field
- `removeItem`: Remove an item from an array field

**Example PATCH Request**:
```json
[
    {"action": "set", "field": "description", "value": "Updated description"},
    {"action": "addItem", "field": "emails", "value": "new@example.com"},
    {"action": "removeItem", "field": "memberOf", "value": "old-group"}
]
```

**Design Decision**: Use `buildArrayUpdateActions` to calculate minimal set of actions by comparing current and desired states. This reduces API payload size and prevents unnecessary churn.

---

## Resource Lifecycle Management

### Resource vs Data Source

| Aspect | Resource | Data Source |
|--------|----------|-------------|
| Purpose | Manage infrastructure | Read infrastructure |
| Operations | Create, Read, Update, Delete | Read only |
| State tracking | Tracks managed items | Returns full API state |
| Idempotency | Must be idempotent | Always safe to re-read |
| Example | `stalwart_account` | `data.stalwart_account` |

### Import-if-Exists Pattern

**Principle**: Resources should be importable if they already exist, rather than failing with "already exists" errors.

**Implementation** (all resources):

```go
_, err := r.client.CreateAccountPrincipal(ctx, ...)
if err != nil {
    // Check if account already exists
    if isNameFieldAlreadyExistsError(err) {
        // Resource exists - import and update it instead
        tflog.Info(ctx, "Resource already exists, importing and updating")

        // Fetch existing resource
        existing, readErr := r.client.GetPrincipal(ctx, data.Name.ValueString())

        // Merge with config values
        // ... (see Additive Array Management section)

        // Add warning to inform user
        resp.Diagnostics.AddWarning("External Resource Imported",
            fmt.Sprintf("Resource '%s' already existed and has been imported into Terraform state", data.Name.ValueString()))

        return
    }
    // Other errors - fail as normal
    resp.Diagnostics.AddError("Client Error", fmt.Sprintf("Unable to create resource: %s", err))
    return
}
```

**Benefits**:
- Allows importing manually created resources
- Enables multi-configuration management
- Reduces error rate in CI/CD pipelines
- Users get clear warnings instead of cryptic errors

### Plan Modifiers

**RequiresReplace** (`resource_account.go:76-78, 87-89`):

```go
"name": schema.StringAttribute{
    MarkdownDescription: "Account name (must be unique)",
    Required:            true,
    PlanModifiers: []planmodifier.String{
        stringplanmodifier.RequiresReplace(),
    },
},
```

**Design Decision**: Certain fields (name, email) are marked as `RequiresReplace` because changing them in the API would require deleting and recreating the resource. This ensures Terraform properly handles these changes.

**Fields with RequiresReplace**:
- Account: `name`, `email`
- Group: `name`, `email`
- Domain: `domain`

### Secrets Handling

**Important Pattern** (`resource_account.go:403-406`):

```go
// Get secrets from state - needed for update
stateSecrets := extractListFromModel(ctx, data.Secrets, &resp.Diagnostics)

// Update account with managed items removed
updateErr := r.client.UpdateAccountPrincipal(ctx, ..., stateSecrets)
```

**Why**: The API returns hashed secrets, so we can't compare them. During updates (including Delete), we must pass the original secrets from state to prevent authentication loss.

**Secrets Always Use `set` Action** (`client.go:749-756`):

```go
// Update secrets - NOTE: Secrets are hashed by API and returned as encrypted string
// We cannot compare them, so we always "set" the entire secrets array
// This is idempotent - sending the same secrets multiple times is safe
actions = append(actions, map[string]interface{}{
    "action": "set",
    "field":  "secrets",
    "value":  secrets,
})
```

---

## Error Handling Strategy

### API Error Parsing (`utils.go:113-142`)

Stalwart API returns errors in JSON format within HTTP 200 responses:

```json
{
  "error": "fieldAlreadyExists",
  "field": "name"
}
```

**Error Detection Function**:

```go
func isNameFieldAlreadyExistsError(err error) bool {
    if err == nil {
        return false
    }

    errStr := err.Error()

    // Check if error message contains "fieldAlreadyExists"
    if !strings.Contains(errStr, "fieldAlreadyExists") {
        return false
    }

    // Try to extract JSON from error message (format: "... body: {...}")
    if idx := strings.Index(errStr, "body: "); idx != -1 {
        jsonStr := errStr[idx+6:] // Skip "body: "
        var result map[string]interface{}
        if err := json.Unmarshal([]byte(jsonStr), &result); err == nil {
            // Check if both error is "fieldAlreadyExists" AND field is "name"
            if errorMsg, ok := result["error"].(string); ok && errorMsg == "fieldAlreadyExists" {
                if field, ok := result["field"].(string); ok && field == "name" {
                    return true
                }
            }
        }
    }

    return false
}
```

**Critical**: Must check BOTH `error == "fieldAlreadyExists"` AND `field == "name"` together. Other fields (like email) may also trigger "fieldAlreadyExists" but should not be treated as importable.

### Not Found Handling

**In Resources** (`resource_account.go:230-233`):

```go
if err != nil {
    // If the resource doesn't exist, remove it from state
    if strings.Contains(err.Error(), "not found") {
        resp.State.RemoveResource(ctx)
        return
    }
    // ... other error handling
}
```

**In Data Sources** (`data_source_account.go:149-163`):

```go
if err != nil {
    // Check if the error is "not found" - if so, just return empty state
    if strings.Contains(err.Error(), "notFound") {
        // Set empty values for all computed fields
        data.Email = types.StringValue("")
        emptyList, _ := types.ListValueFrom(ctx, types.StringType, []string{})
        data.Aliases = emptyList
        // ... return empty state
        return
    }
    // For other errors (like network issues), still report an error
    resp.Diagnostics.AddError("Client Error", fmt.Sprintf("Unable to read account: %s", err))
    return
}
```

**Design Decision**:
- Resources remove themselves from state when not found (drift detection)
- Data sources return empty state for "not found" (graceful degradation)

### Delete Idempotency (`client.go:253-258`)

```go
// Check for HTTP 404
if resp.StatusCode == http.StatusNotFound {
    // Already deleted, not an error
    return nil
}

// ... later in response parsing
if errorMsg, ok := result["error"].(string); ok {
    // notFound means already deleted or doesn't exist - treat as success
    if errorMsg == "notFound" {
        return nil
    }
    return fmt.Errorf("API error: %v", errorMsg)
}
```

**Design Decision**: Delete operations treat "not found" as success to ensure idempotency. This prevents errors when running `terraform destroy` multiple times.

---

## Data Sources vs Resources

### Purpose Separation

**Resources** (`resource_account.go`):
- Manage infrastructure lifecycle (CRUD)
- Track **only managed items** in state
- Enforce plan modifiers (RequiresReplace)
- Use additive array management

**Data Sources** (`data_source_account.go`):
- Read-only access to infrastructure
- Return **complete API state**
- No lifecycle management
- Always show merged reality

### Example Usage Pattern

```hcl
# Domain 1 configuration
resource "stalwart_account" "admin" {
  name    = "admin"
  email   = "admin@domain1.com"
  aliases = ["support@domain1.com"]  # Only what this config manages
  groups  = ["domain1-admins"]
}

# Domain 2 configuration
resource "stalwart_account" "admin" {
  name    = "admin"
  email   = "admin@domain1.com"  # Same account, different domain
  aliases = ["support@domain2.com"]  # Only what this config manages
  groups  = ["domain2-admins"]
}

# Read complete merged state
data "stalwart_account" "admin" {
  name = "admin"
}

output "all_admin_aliases" {
  # Shows: ["support@domain1.com", "support@domain2.com"]
  value = data.stalwart_account.admin.aliases
}

output "all_admin_groups" {
  # Shows: ["domain1-admins", "domain2-admins"]
  value = data.stalwart_account.admin.groups
}
```

### Data Source Implementation Details

**Always Sort Arrays** (`data_source_account.go:89-105`):

```go
func extractStringArrayField(account map[string]interface{}, fieldName string) []string {
    var result []string
    if fieldData, ok := account[fieldName].([]interface{}); ok {
        for _, item := range fieldData {
            if str, ok := item.(string); ok {
                result = append(result, str)
            }
        }
    }
    if result == nil {
        result = []string{}
    }
    // Sort for consistency
    sort.Strings(result)
    return result
}
```

**Design Decision**: Always sort arrays in data sources for consistent output. This prevents spurious diffs when array order changes in API.

---

## Validation Framework

### Built-in Validators

**Email Validation** (`utils.go:28-68`):

```go
type emailValidator struct{}

func (v emailValidator) ValidateString(ctx context.Context, req validator.StringRequest, resp *validator.StringResponse) {
    if req.ConfigValue.IsNull() || req.ConfigValue.IsUnknown() {
        return
    }

    value := req.ConfigValue.ValueString()

    // RFC 5322 compliant email regex (simplified version)
    emailRegex := regexp.MustCompile(`^[a-zA-Z0-9.!#$%&'*+/=?^_` + "`" + `{|}~-]+@[a-zA-Z0-9]([a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?(\.[a-zA-Z0-9]([a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?)*$`)

    if !emailRegex.MatchString(value) {
        resp.Diagnostics.AddAttributeError(
            req.Path,
            "Invalid Email Address",
            fmt.Sprintf("The value '%s' is not a valid email address. "+
                "Email addresses must be in the format: user@domain.com", value),
        )
        return
    }

    // Additional length check
    if len(value) > 320 { // RFC 5321 maximum email length
        resp.Diagnostics.AddAttributeError(
            req.Path,
            "Invalid Email Address",
            fmt.Sprintf("The email address '%s' exceeds the maximum length of 320 characters", value),
        )
        return
    }
}
```

**Domain Validation** (`utils.go:70-111`):

```go
type domainNameValidator struct{}

func (v domainNameValidator) ValidateString(ctx context.Context, req validator.StringRequest, resp *validator.StringResponse) {
    value := req.ConfigValue.ValueString()

    // Regex for valid domain name
    domainRegex := regexp.MustCompile(`^([a-zA-Z0-9]([a-zA-Z0-9\-]{0,61}[a-zA-Z0-9])?\.)+[a-zA-Z]{2,}$`)

    if !domainRegex.MatchString(value) {
        resp.Diagnostics.AddAttributeError(
            req.Path,
            "Invalid Domain Name",
            fmt.Sprintf("The domain name '%s' is not valid. Domain names must consist of labels separated by dots, "+
                "where each label contains only alphanumeric characters and hyphens (not starting or ending with a hyphen). "+
                "Examples: 'example.com', 'mail.example.com', 'sub.domain.example.org'", value),
        )
        return
    }

    // Additional checks
    if len(value) > 253 {
        resp.Diagnostics.AddAttributeError(
            req.Path,
            "Invalid Domain Name",
            fmt.Sprintf("The domain name '%s' exceeds the maximum length of 253 characters", value),
        )
        return
    }
}
```

### Validation Composition

**Example** (`resource_account.go:87-94`):

```go
"email": schema.StringAttribute{
    MarkdownDescription: "Primary email address",
    Required:            true,
    Validators: []validator.String{
        emailValidator{},
        stringvalidator.LengthBetween(3, 320),
    },
    PlanModifiers: []planmodifier.String{
        stringplanmodifier.RequiresReplace(),
    },
},
```

**List Validators** (`resource_group.go:79-82`):

```go
"aliases": schema.ListAttribute{
    Validators: []validator.List{
        listvalidator.ValueStringsAre(emailValidator{}),
        listvalidator.SizeAtMost(100), // Reasonable limit
    },
}
```

---

## Testing Strategy

### Test Structure

```
internal/provider/
├── *_test.go           # Unit tests for utilities
└── *_test.go           # Acceptance tests for resources
```

### Unit Tests (`utils_test.go`)

**Test Deduplication**:

```go
func TestDeduplicateEmails(t *testing.T) {
    tests := []struct {
        name     string
        input    []string
        expected []string
    }{
        {
            name:     "no duplicates",
            input:    []string{"a@example.com", "b@example.com", "c@example.com"},
            expected: []string{"a@example.com", "b@example.com", "c@example.com"},
        },
        {
            name:     "with duplicates",
            input:    []string{"a@example.com", "b@example.com", "a@example.com"},
            expected: []string{"a@example.com", "b@example.com"},
        },
        // ... more test cases
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result := deduplicateEmails(tt.input)
            if !reflect.DeepEqual(result, tt.expected) {
                t.Errorf("deduplicateEmails() = %v, expected %v", result, tt.expected)
            }
        })
    }
}
```

### Acceptance Tests (`resource_account_test.go`)

**Test Lifecycle**:

```go
func TestAcc_AccountResource(t *testing.T) {
    resource.Test(t, resource.TestCase{
        PreCheck:                 func() { testAccPreCheck(t) },
        ProtoV6ProviderFactories: testAccProtoV6ProviderFactories,
        Steps: []resource.TestStep{
            // Create and Read testing
            {
                Config: testAccAccountResourceConfig(...),
                Check: resource.ComposeAggregateTestCheckFunc(
                    resource.TestCheckResourceAttrSet("stalwart_account.test", "id"),
                    resource.TestCheckResourceAttr("stalwart_account.test", "email", "test@example.com"),
                ),
            },
            // ImportState testing
            {
                ResourceName:            "stalwart_account.test",
                ImportState:             true,
                ImportStateVerify:       true,
                ImportStateId:           "test_account",
                ImportStateVerifyIgnore: []string{"secrets"}, // Write-only
            },
            // Update and Read testing
            {
                Config: testAccAccountResourceConfig(...), // Updated config
                Check: resource.ComposeAggregateTestCheckFunc(
                    resource.TestCheckResourceAttr("stalwart_account.test", "description", "Updated"),
                ),
            },
            // Delete testing automatically occurs at the end
        },
    })
}
```

### Running Tests

```bash
# Unit tests
go test ./internal/provider -v

# Acceptance tests (requires live Stalwart server)
export STALWART_SERVER_HOSTNAME="mail.example.com"
export STALWART_API_KEY="api_..."
export TF_ACC=1
go test ./internal/provider -v -timeout 30m
```

---

## Common Pitfalls & Best Practices

### ❌ Pitfall 1: Updating Arrays During Read

**Wrong**:
```go
func (r *AccountResource) Read(ctx context.Context, req resource.ReadRequest, resp *resource.ReadResponse) {
    account, _ := r.client.GetPrincipal(ctx, data.Name.ValueString())

    // ❌ DON'T DO THIS - overwrites managed items with full API state
    apiAliases := getStringArray(account["emails"])[1:]
    aliasesList, _ := types.ListValueFrom(ctx, types.StringType, apiAliases)
    data.Aliases = aliasesList
}
```

**Right**:
```go
func (r *AccountResource) Read(ctx context.Context, req resource.ReadRequest, resp *resource.ReadResponse) {
    account, _ := r.client.GetPrincipal(ctx, data.Name.ValueString())

    // ✅ Only update non-array fields
    if description, ok := account["description"].(string); ok {
        data.Description = types.StringValue(description)
    }

    // ✅ Arrays remain as-is in state
}
```

### ❌ Pitfall 2: Comparing Against API State in Update

**Wrong**:
```go
func (r *AccountResource) Update(ctx context.Context, req resource.UpdateRequest, resp *resource.UpdateResponse) {
    var data AccountResourceModel
    resp.Diagnostics.Append(req.Plan.Get(ctx, &data)...)

    // ❌ DON'T DO THIS - compares against API state
    apiAccount, _ := r.client.GetPrincipal(ctx, data.Name.ValueString())
    apiAliases := getStringArray(apiAccount["emails"])[1:]
    newAliases := extractListFromModel(ctx, data.Aliases, &resp.Diagnostics)

    toAdd := diffStringArrays(newAliases, apiAliases)  // Wrong comparison
}
```

**Right**:
```go
func (r *AccountResource) Update(ctx context.Context, req resource.UpdateRequest, resp *resource.UpdateResponse) {
    var data AccountResourceModel
    var priorData AccountResourceModel

    resp.Diagnostics.Append(req.Plan.Get(ctx, &data)...)
    resp.Diagnostics.Append(req.State.Get(ctx, &priorData)...)  // ✅ Get prior state

    // ✅ Compare new config vs prior state
    newAliases := extractListFromModel(ctx, data.Aliases, &resp.Diagnostics)
    priorAliases := extractListFromModel(ctx, priorData.Aliases, &resp.Diagnostics)

    toAdd := diffStringArrays(newAliases, priorAliases)  // Correct comparison
    toRemove := diffStringArrays(priorAliases, newAliases)

    // Then fetch API state and apply diff
    apiAccount, _ := r.client.GetPrincipal(ctx, data.Name.ValueString())
    apiAliases := getStringArray(apiAccount["emails"])[1:]
    updatedAliases := applyArrayDiff(apiAliases, toAdd, toRemove)
}
```

### ❌ Pitfall 3: Deleting Principals Instead of Removing Items

**Wrong**:
```go
func (r *AccountResource) Delete(ctx context.Context, req resource.DeleteRequest, resp *resource.DeleteResponse) {
    // ❌ DON'T DO THIS - deletes entire account
    err := r.client.DeletePrincipal(ctx, data.Name.ValueString())
}
```

**Right**:
```go
func (r *AccountResource) Delete(ctx context.Context, req resource.DeleteRequest, resp *resource.DeleteResponse) {
    // ✅ Remove only managed items
    stateAliases := extractListFromModel(ctx, data.Aliases, &resp.Diagnostics)

    apiAccount, _ := r.client.GetPrincipal(ctx, data.Name.ValueString())
    apiAliases := getStringArray(apiAccount["emails"])[1:]

    updatedAliases := removeFromArray(apiAliases, stateAliases)
    updatedEmails := []string{apiAccount["emails"].([]interface{})[0].(string)}
    updatedEmails = append(updatedEmails, updatedAliases...)

    // Update account with managed items removed
    stateSecrets := extractListFromModel(ctx, data.Secrets, &resp.Diagnostics)
    r.client.UpdateAccountPrincipal(ctx, ..., updatedEmails, ..., stateSecrets)
}
```

### ❌ Pitfall 4: Forgetting Secrets in Updates

**Wrong**:
```go
// ❌ Passing empty secrets array breaks authentication
updateErr := r.client.UpdateAccountPrincipal(ctx, name, newName, description, emails, locale, groups, roles, []string{})
```

**Right**:
```go
// ✅ Pass secrets from state
stateSecrets := extractListFromModel(ctx, data.Secrets, &resp.Diagnostics)
updateErr := r.client.UpdateAccountPrincipal(ctx, name, newName, description, emails, locale, groups, roles, stateSecrets)
```

### ✅ Best Practice 1: Always Sort Arrays for Consistency

```go
// Before saving to state
sort.Strings(configAliases)
aliasesList, _ := types.ListValueFrom(ctx, types.StringType, configAliases)
data.Aliases = aliasesList
```

### ✅ Best Practice 2: Use Helper Functions for Extracting Lists

```go
// Helper function (already implemented)
func extractListFromModel(ctx context.Context, list types.List, diags *diag.Diagnostics) []string {
    if list.IsNull() || list.IsUnknown() {
        return []string{}
    }
    var result []string
    diags.Append(list.ElementsAs(ctx, &result, false)...)
    return result
}

// Usage
configAliases := extractListFromModel(ctx, data.Aliases, &resp.Diagnostics)
```

### ✅ Best Practice 3: Log Important Operations

```go
tflog.Info(ctx, fmt.Sprintf("Group '%s' already exists, importing and updating", data.Name.ValueString()))
tflog.Trace(ctx, "created a group resource")
```

### ✅ Best Practice 4: Add Descriptive Error Messages

```go
resp.Diagnostics.AddError(
    "Client Error",
    fmt.Sprintf("Unable to create account '%s': %s", data.Name.ValueString(), err),
)

resp.Diagnostics.AddWarning(
    "External Resource Imported",
    fmt.Sprintf("Account '%s' already existed and has been imported into Terraform state", data.Name.ValueString()),
)
```

---

## Code Quality & Pre-Push Checklist

This section covers all the code quality checks, testing requirements, and tools needed to maintain high code quality standards before pushing changes.

### Code Quality Requirements

The project maintains high quality standards through automated checks and linters. All code must pass the following checks:

#### 1. **gofmt** - Code Formatting

**What it does**: Ensures consistent code formatting across the entire codebase.

**How to run**:
```bash
# Check if code is formatted
gofmt -l .

# Auto-format all files
gofmt -w .
```

**CI Check**: Enabled in `.golangci.yaml` and enforced on every commit.

**Rules**:
- ✅ All `.go` files must be formatted with `gofmt`
- ✅ No files should appear when running `gofmt -l .`
- ✅ Use consistent indentation (tabs, not spaces)

#### 2. **go vet** - Code Correctness

**What it does**: Examines Go source code and reports suspicious constructs, such as Printf calls whose arguments do not align with the format string.

**How to run**:
```bash
go vet ./...
```

**CI Check**: Runs in the `lint` job of `.github/workflows/test.yaml:39-40`

**Common issues caught**:
- Printf format mismatches
- Unreachable code
- Incorrect struct tags
- Shadowed variables

#### 3. **staticcheck** - Advanced Static Analysis

**What it does**: Advanced Go linter that finds bugs and performance issues not caught by the compiler.

**How to run**:
```bash
# Install
go install honnef.co/go/tools/cmd/staticcheck@latest

# Run
staticcheck ./...
```

**CI Check**: Runs in the `lint` job of `.github/workflows/test.yaml:42-46`

**Enabled in**: `.golangci.yaml:14`

**Common issues caught**:
- Deprecated function usage
- Inefficient string concatenation
- Redundant type assertions
- Dead code

**Note**: Deprecation warnings from Terraform plugin framework dependencies are excluded (`.golangci.yaml:35-38`):
```yaml
exclude-rules:
  - text: "SA1019:"
    linters:
      - staticcheck
```

#### 4. **golangci-lint** - Multi-Linter Runner

**What it does**: Runs multiple linters in parallel for comprehensive code quality checks.

**How to run**:
```bash
# Install (if not already installed)
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest

# Run with same config as CI
golangci-lint run --timeout=5m
```

**CI Check**: Runs in the `lint` job of `.github/workflows/test.yaml:30-34`

**Configuration**: `.golangci.yaml`

**Enabled Linters**:
- `gosimple` - Simplify code
- `govet` - Go vet
- `ineffassign` - Detect ineffectual assignments
- `staticcheck` - Go static analysis
- `unused` - Check for unused constants, variables, functions and types
- `gofmt` - Check formatting
- `goimports` - Check imports
- `misspell` - Check for misspelled words
- `typecheck` - Type checks like compiler

**Disabled Linters** (and why):
```yaml
disable:
  - errcheck      # Too many false positives with type assertions in TF providers
  - gocritic      # Too opinionated for Terraform provider patterns
  - gocyclo       # High complexity is normal for CRUD operations in TF providers
```

#### 5. **tfproviderlint** - Terraform Provider Specific Linter

**What it does**: Checks for Terraform provider-specific best practices and common mistakes.

**How to run**:
```bash
# Install
go install github.com/bflad/tfproviderlint/cmd/tfproviderlint@latest

# Run (with R018 disabled, as we intentionally use time.Sleep for exponential backoff)
tfproviderlint -R018=false ./...
```

**CI Check**: Runs in the `lint` job of `.github/workflows/test.yaml:48-52`

**Disabled Rules**:
- `R018`: Intentional use of `time.Sleep` for HTTP rate limit exponential backoff (see `client.go:91`)

**Important Pattern** (`client.go:90-91`):
```go
//nolint:R018 // Intentional use of time.Sleep for HTTP rate limit exponential backoff
time.Sleep(backoff)
```

#### 6. **gocyclo** - Cyclomatic Complexity Check

**What it does**: Calculates cyclomatic complexity of functions and reports those over a threshold.

**How to run**:
```bash
# Install
go install github.com/fzipp/gocyclo/cmd/gocyclo@latest

# Check functions with complexity > 15
gocyclo -over 15 internal/provider/
```

**Threshold**: 15 (functions with complexity > 15 should be refactored)

**Why disabled in golangci-lint**: CRUD operations in Terraform providers naturally have higher complexity due to state management logic. We check it separately to allow exceptions.

**Current Status**: All functions pass the complexity check ✅

### Testing Requirements

#### Unit Tests

**Location**: `internal/provider/*_test.go`

**Coverage Target**: Aim for >70% coverage

**Run tests**:
```bash
# Run all tests with coverage
go test -v -cover ./...

# Run specific test file
go test -v ./internal/provider -run TestDeduplicateEmails

# Generate coverage report
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out
```

**CI Check**: Runs in the `test` job of `.github/workflows/test.yaml:92-93`

**Required Tests**:
- ✅ Unit tests for all utility functions (`utils_test.go`)
- ✅ Unit tests for validators (`utils_test.go`)
- ✅ Acceptance tests for all resources (`resource_*_test.go`)

#### Acceptance Tests

**Purpose**: Test the provider against a real Stalwart API server.

**Requirements**:
```bash
# Set environment variables
export STALWART_SERVER_HOSTNAME="mail.example.com"
export STALWART_API_KEY="api_your_key_here"
export TF_ACC=1

# Run acceptance tests
go test ./internal/provider -v -timeout 30m
```

**Test Structure** (from `resource_account_test.go`):
```go
func TestAcc_AccountResource(t *testing.T) {
    resource.Test(t, resource.TestCase{
        PreCheck:                 func() { testAccPreCheck(t) },
        ProtoV6ProviderFactories: testAccProtoV6ProviderFactories,
        Steps: []resource.TestStep{
            // Create and Read
            { Config: ..., Check: ... },
            // Import
            { ResourceName: ..., ImportState: true, ... },
            // Update
            { Config: ..., Check: ... },
            // Delete (automatic)
        },
    })
}
```

**Important**:
- ❌ **DO NOT** run acceptance tests in CI (requires live server with credentials)
- ✅ **DO** run acceptance tests locally before major releases
- ✅ **DO** clean up test resources after running acceptance tests

### Makefile Targets

The project includes a `Makefile` for common development tasks:

```bash
# Show all available commands
make help

# Build the provider
make build

# Run unit tests
make test

# Run linters (go vet + staticcheck)
make lint

# Generate documentation
make docs

# Install provider locally for testing
make install

# Clean build artifacts
make clean
```

### Pre-Push Checklist

**Before pushing code, ensure ALL of these pass**:

```bash
# 1. Format code
gofmt -w .

# 2. Verify formatting
gofmt -l .  # Should return nothing

# 3. Run go vet
go vet ./...

# 4. Run staticcheck
staticcheck ./...

# 5. Run golangci-lint
golangci-lint run --timeout=5m

# 6. Run tfproviderlint
tfproviderlint -R018=false ./...

# 7. Check cyclomatic complexity
gocyclo -over 15 internal/provider/

# 8. Run unit tests
go test -v -cover ./...

# 9. Build the provider
go build -v .

# 10. (Optional) Run acceptance tests if you have a test server
# export STALWART_SERVER_HOSTNAME="..."
# export STALWART_API_KEY="..."
# export TF_ACC=1
# go test ./internal/provider -v -timeout 30m
```

**Or use the Makefile**:
```bash
# Quick check before commit
make lint && make test && make build
```

### CI/CD Pipeline

The project uses GitHub Actions for continuous integration. The pipeline runs on:
- **Pull Requests**: All checks must pass before merge
- **Push to main**: Validates main branch integrity

#### Pipeline Jobs

**1. Lint Job** (`.github/workflows/test.yaml:16-52`):
- ✅ golangci-lint (5 minute timeout)
- ✅ go vet
- ✅ staticcheck
- ✅ tfproviderlint

**2. Build Job** (`.github/workflows/test.yaml:54-73`):
- ✅ go build
- ⚠️ Only runs if lint passes

**3. Test Job** (`.github/workflows/test.yaml:75-93`):
- ✅ Unit tests with coverage
- ✅ Runs in parallel with build

**4. Terraform Validate Job** (`.github/workflows/test.yaml:95-154`):
- ✅ Terraform format check on examples
- ✅ Build provider locally
- ✅ Terraform init
- ✅ Terraform validate

### Common Code Quality Issues

#### Issue 1: Unused Imports

**Error**:
```
unused.go:5:2: "encoding/json" imported but not used
```

**Fix**:
```bash
# Use goimports to automatically fix
go install golang.org/x/tools/cmd/goimports@latest
goimports -w .
```

#### Issue 2: Shadowed Variables

**Error**:
```
shadow.go:10:3: declaration of "err" shadows declaration at line 5
```

**Fix**:
```go
// ❌ Bad - shadows outer err
if err := doSomething(); err != nil {
    if err := doSomethingElse(); err != nil {  // Shadows outer err
        return err
    }
}

// ✅ Good - use different variable name or scope properly
if err := doSomething(); err != nil {
    if err2 := doSomethingElse(); err2 != nil {
        return err2
    }
}
```

#### Issue 3: Printf Format Mismatch

**Error**:
```
Printf format %s has arg of wrong type int
```

**Fix**:
```go
// ❌ Bad
fmt.Printf("Count: %s\n", 42)

// ✅ Good
fmt.Printf("Count: %d\n", 42)
```

#### Issue 4: Ineffectual Assignment

**Error**:
```
ineffectual assignment to err
```

**Fix**:
```go
// ❌ Bad - assigns err but never uses it
err := doSomething()
err = doSomethingElse()
return nil

// ✅ Good - use the error
if err := doSomething(); err != nil {
    return err
}
if err := doSomethingElse(); err != nil {
    return err
}
return nil
```

### Documentation Generation

The provider uses `tfplugindocs` to generate documentation from schema definitions.

**Generate docs**:
```bash
make docs
```

**Or manually**:
```bash
go install github.com/hashicorp/terraform-plugin-docs/cmd/tfplugindocs@latest
tfplugindocs generate
```

**Important**:
- ✅ Documentation is generated from `MarkdownDescription` fields in schema
- ✅ Examples should be in `examples/` directory
- ✅ Templates can be customized in `templates/` directory (if it exists)
- ❌ **DO NOT** manually edit generated docs in `docs/` directory

### Local Development Setup

**1. Install required tools**:
```bash
# golangci-lint
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest

# staticcheck
go install honnef.co/go/tools/cmd/staticcheck@latest

# tfproviderlint
go install github.com/bflad/tfproviderlint/cmd/tfproviderlint@latest

# gocyclo
go install github.com/fzipp/gocyclo/cmd/gocyclo@latest

# tfplugindocs
go install github.com/hashicorp/terraform-plugin-docs/cmd/tfplugindocs@latest
```

**2. Set up local provider override**:

Create `~/.terraformrc` (Linux/macOS) or `%APPDATA%\terraform.rc` (Windows):
```hcl
provider_installation {
  dev_overrides {
    "bilbilak/stalwart" = "/path/to/terraform-provider-stalwart"
  }

  direct {}
}
```

**3. Build and test**:
```bash
# Build provider
go build -v .

# Test with Terraform (no need for terraform init)
cd /path/to/your/terraform/config
terraform plan
terraform apply
```

### Release Process

Releases are automated via `.github/workflows/release.yaml` when a new tag is pushed.

**Create a release**:
```bash
# Ensure main is clean and all tests pass
git checkout main
git pull origin main

# Run full quality check
make lint && make test && make build

# Tag the release (follows semantic versioning)
git tag v1.2.3
git push origin v1.2.3
```

**The release workflow will**:
1. Build binaries for multiple platforms (Linux, macOS, Windows)
2. Sign binaries
3. Create GitHub release
4. Publish to Terraform Registry

### Summary: Quality Gates

All code must pass these quality gates before being merged:

| Check | Tool | Config | Enforced |
|-------|------|--------|----------|
| Format | gofmt | - | CI + golangci-lint |
| Imports | goimports | .golangci.yaml | CI + golangci-lint |
| Vet | go vet | - | CI |
| Static Analysis | staticcheck | .golangci.yaml | CI + golangci-lint |
| Linting | golangci-lint | .golangci.yaml | CI |
| Provider Lint | tfproviderlint | - | CI (R018=false) |
| Complexity | gocyclo | - | Manual (threshold: 15) |
| Unit Tests | go test | - | CI |
| Build | go build | - | CI |
| Terraform | terraform fmt/validate | - | CI (examples/) |

**All checks must pass** before code can be merged to main. The CI pipeline enforces this automatically.

---

## Future Considerations

### Planned Improvements

1. **Batch Operations**: Implement bulk create/update for multiple resources
2. **Quota Management**: Add resource quotas and limits support
3. **Locale Support**: Once API supports it, add locale field updates
4. **Enhanced Logging**: Add structured logging with context propagation
5. **Metrics**: Add performance metrics collection

### API Limitations

**Current Limitations** (as of implementation):
- Locale field cannot be updated via API (only set during creation)
- Secrets are hashed and cannot be compared
- No bulk operations support
- Rate limiting is aggressive (requires exponential backoff)

### Migration Path

If migrating from manual management or other tools:

1. Use `terraform import` to import existing resources
2. Run `terraform plan` to see what will change
3. Use data sources to verify current state
4. Apply changes incrementally

**Example**:
```bash
# Import existing account
terraform import stalwart_account.admin admin

# Verify state
terraform plan

# Apply changes
terraform apply
```

---

## Summary Checklist

When implementing a new resource:

- [ ] Implement Create with import-if-exists pattern
- [ ] Implement Read updating only non-array fields
- [ ] Implement Update with diff-based array management
- [ ] Implement Delete removing only managed items
- [ ] Add proper validators for all fields
- [ ] Mark immutable fields with RequiresReplace
- [ ] Handle secrets properly (always pass from state)
- [ ] Sort arrays before saving to state
- [ ] Add comprehensive error messages
- [ ] Write unit tests for utility functions
- [ ] Write acceptance tests for full lifecycle
- [ ] Document in wiki and provider docs
- [ ] Update CHANGELOG.md

---

## Contact & Support

For questions or issues related to this architecture:

- **GitHub Issues**: [terraform-provider-stalwart/issues](https://github.com/bilbilak/terraform-provider-stalwart/issues)
- **Discussions**: [terraform-provider-stalwart/discussions](https://github.com/bilbilak/terraform-provider-stalwart/discussions)
- **Wiki**: [terraform-provider-stalwart/wiki](https://github.com/bilbilak/terraform-provider-stalwart/wiki)
