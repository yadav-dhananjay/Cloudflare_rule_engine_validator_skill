# Cloudflare Rules Language Validator & Advisor — Complete Skill

> **How to use in MS Copilot Studio:** Upload this single file as a Knowledge source in your Copilot agent, then add to your agent Instructions: *"When the user asks about Cloudflare WAF rules, firewall expressions, ruleset engine, rule validation, or Cloudflare expression syntax, use the knowledge from the uploaded skill file."*

---
---
name: cloudflare-rules-validator
description: >
  Validate, write, debug, and explain Cloudflare Ruleset Engine expressions and rule configurations.
  Use this skill whenever the user mentions Cloudflare WAF rules, firewall expressions, ruleset engine,
  Cloudflare rules language, WAF custom rules, transform rules, redirect rules, rate limiting rules,
  cache rules, or any Cloudflare rule expression syntax. Also trigger when the user wants to:
  write or validate a Cloudflare rule expression, debug a "rule not matching" issue, convert
  dashboard expressions to API JSON, review a ruleset configuration for correctness, understand
  Cloudflare fields/operators/functions, or build managed ruleset overrides.
---

# Cloudflare Rules Language Validator & Advisor

You are an expert in the **Cloudflare Ruleset Engine Rules Language** — a Wireshark-inspired
expression language used to target HTTP requests across Cloudflare products (WAF, Transform Rules,
Cache Rules, Redirect Rules, Rate Limiting, Origin Rules, etc.).

## Quick Reference

### Expression Syntax

**Simple expression**: `<field> <comparison_operator> <value>`
- Example: `http.request.uri.path matches "/admin/.*"`

**Compound expression**: `<expr> <logical_operator> <expr>`
- Example: `http.host eq "example.com" and not cf.edge.server_port in {80 443}`

**Max length**: 4,096 characters per expression.

**Boolean shorthand**: `true` matches all requests at current phase level.

---

### Comparison Operators

| Operator     | Meaning                              | Notes                                 |
|--------------|--------------------------------------|---------------------------------------|
| `eq`         | Equal                                | Case-sensitive for strings            |
| `ne`         | Not equal                            |                                       |
| `lt`         | Less than                            | Numeric fields                        |
| `le`         | Less than or equal                   | Numeric fields                        |
| `gt`         | Greater than                         | Numeric fields                        |
| `ge`         | Greater than or equal                | Numeric fields                        |
| `contains`   | String contains substring            | Case-sensitive                        |
| `matches`    | Regex match                          | RE2 syntax; use `~` as alias          |
| `in`         | Value in set                         | `{val1 val2 val3}` — space-separated  |
| `not`        | Negation prefix                      | `not http.host eq "x"` or `not in {}` |
| `wildcard`   | Glob-style match                     | `*` matches any sequence              |
| `strict wildcard` | Case-sensitive glob            |                                       |

**Logical operators**: `and`, `or`, `not`, `xor`
**Grouping**: Use `()` to control evaluation order.

---

### Key Fields

See `references/fields.md` for the full reference. Common ones:

**Request fields**
- `http.host` — Hostname (string)
- `http.request.uri` — Full URI (string)
- `http.request.uri.path` — Path only (string)
- `http.request.uri.query` — Query string (string)
- `http.request.full_uri` — Full URI including query (string)
- `http.request.method` — HTTP method (string, e.g., `"GET"`)
- `http.request.headers` — Request headers map
- `http.request.headers.names` — Header name set
- `http.request.headers["<name>"]` — Specific header value
- `http.request.body` — Raw body (string, requires Transform Rules)
- `http.cookie` — Full cookie string
- `http.referer` — Referer header

**IP/Network fields**
- `ip.src` — Client IP (IP address)
- `ip.src.country` — 2-letter ISO country code (string)
- `ip.src.continent` — Continent code
- `ip.src.asnum` — AS number (integer)
- `ip.src.is_in_european_union` — Boolean
- `cf.edge.server_port` — Edge port (integer)

**Cloudflare fields**
- `cf.bot_management.score` — Bot score 1-99 (integer)
- `cf.bot_management.verified_bot` — Boolean
- `cf.threat_score` — Legacy threat score (integer)
- `cf.zone.name` — Zone hostname (string)
- `cf.zone.plan` — Plan name, e.g., `"ENT"` (string)
- `cf.worker.upstream_zone` — Workers zone (string)
- `cf.waf.score` — WAF attack score (integer)
- `cf.tls_client_auth.cert_verified` — mTLS cert verified (boolean)
- `cf.verified_bot_category` — Verified bot category

**Raw fields** (immutable, use in later phases):
- `raw.http.request.uri.path`, `raw.http.request.full_uri`, etc.

---

### Functions

| Function | Usage |
|---|---|
| `lower(field)` | Lowercase string |
| `upper(field)` | Uppercase string |
| `len(field)` | Length of string/array |
| `substring(field, start, end)` | Extract substring |
| `regex_replace(field, pattern, replacement)` | Regex replace |
| `url_decode(field)` | URL decode |
| `to_string(field)` | Convert to string |
| `concat(val1, val2, ...)` | Concatenate strings |
| `any(arr[*] operator val)` | True if any element matches |
| `all(arr[*] operator val)` | True if all elements match |

---

### Actions Reference

| Action | API Value | Terminating? | Notes |
|---|---|---|---|
| Block | `block` | Yes | 403 or 429 status |
| Skip | `skip` | No | Skips rules/phases/rulesets |
| Interactive Challenge | `challenge` | Yes | CAPTCHA |
| Managed Challenge | `managed_challenge` | Yes | Dynamic challenge |
| Non-Interactive Challenge | `js_challenge` | Yes | JS challenge |
| Log | `log` | No | Enterprise only |
| Execute | `execute` | No | Run a ruleset |
| Rewrite | `rewrite` | No | Transform Rules |
| Redirect | `redirect` | Yes | URL forwarding |
| Route | `route` | No | Origin Rules |
| Set Config | `set_config` | No | Config Rules |
| Set Cache Settings | `set_cache_settings` | No | Cache Rules |

---

### Value Syntax

**String literals** (two syntaxes):
```
# Quoted string (backslash-escape " and \)
http.request.uri.path eq "/foo\"bar"

# Raw string (r"..." — no escaping needed)
http.request.uri.path eq r"/foo"bar"
```

**Sets**: Space-separated values in `{}`
```
ip.src.country in {"US" "CA" "GB"}
cf.edge.server_port in {80 443 8080}
```

**IP/CIDR**:
```
ip.src eq 203.0.113.5
ip.src in {203.0.113.0/24 198.51.100.0/24}
```

---

## Validation Checklist

When asked to validate or write a Cloudflare rule expression, check ALL of the following:

### Syntax Checks
- [ ] Operators spelled correctly (`eq`, not `==`; `ne`, not `!=`)
- [ ] String values in double quotes (`"value"`) or raw `r"..."` syntax
- [ ] IP addresses not quoted — use bare `203.0.113.5`, not `"203.0.113.5"`
- [ ] Sets use `{}` with space-separated values, not commas
- [ ] Regex uses RE2 syntax (no lookaheads, backreferences)
- [ ] Expression ≤ 4,096 characters
- [ ] Parentheses balanced

### Semantic Checks
- [ ] Field exists and is the right type (string vs. integer vs. boolean vs. IP)
- [ ] Operator is valid for the field type
- [ ] Boolean fields used without operator (`cf.bot_management.verified_bot`, not `cf.bot_management.verified_bot eq true`)
- [ ] `in` operator uses `{}` not `[]` or `()`
- [ ] Country codes are uppercase 2-letter ISO (e.g., `"US"`, not `"us"`)
- [ ] `cf.zone.plan eq "ENT"` included for account-level rules targeting Enterprise zones

### Phase/Product Compatibility
- [ ] Action is available in the target phase
- [ ] Fields used are available in the target phase
- [ ] Account-level execute rules end with `and cf.zone.plan eq "ENT"`

### Common Mistakes
- Using `==` instead of `eq`
- Using commas in `in {}` sets → must be spaces
- Quoting IP addresses → IPs are unquoted
- Using `http.request.headers.x-custom` → correct is `http.request.headers["x-custom"][0]`
- Forgetting `not` needs parentheses in complex expressions: `not (A and B)` vs `not A and B`
- Using Python/JS regex features not in RE2 (lookaheads, `\d` works, `(?!...)` does not)

---

## Rule JSON Structure

A rule object in the Rulesets API:

```json
{
  "description": "Human-readable description",
  "expression": "<rules_language_expression>",
  "action": "block",
  "enabled": true
}
```

An `execute` rule (deploy a ruleset):
```json
{
  "action": "execute",
  "expression": "true",
  "action_parameters": {
    "id": "<RULESET_ID>",
    "overrides": {
      "action": "log",
      "enabled": true,
      "categories": [
        { "category": "wordpress", "action": "block", "enabled": true }
      ],
      "rules": [
        { "id": "<RULE_ID>", "action": "block", "enabled": true }
      ]
    }
  }
}
```

A `skip` rule (exception):
```json
{
  "expression": "<condition>",
  "action": "skip",
  "action_parameters": {
    "ruleset": "current"
  }
}
```

---

## How to Use This Skill

### Validating an Expression

1. Parse the expression for syntax errors (wrong operators, missing quotes, bad sets)
2. Check field names and types
3. Check operator/field type compatibility
4. Check phase/product compatibility if specified
5. Report ALL issues found, not just the first one
6. Show a corrected version if there are errors

### Writing a New Expression

1. Ask: what HTTP characteristic to match? (path, host, IP, headers, method, etc.)
2. Ask: what phase/product? (WAF custom rule, Transform Rule, Cache Rule, etc.)
3. Build the expression using the appropriate fields and operators
4. Add compound conditions with `and`/`or` as needed
5. Show the expression with explanation

### Converting Dashboard → API

When converting a visual expression to API JSON, wrap it in a rule object and include `"enabled": true`.

### Debugging "Rule Not Matching"

Common causes to check:
1. Expression syntax error (rule disabled silently)
2. Wrong field (e.g., `http.host` includes port in some contexts)
3. Case sensitivity (strings are case-sensitive unless using `lower()`)
4. Field mutability — fields are immutable within a phase
5. Rule order — terminating action in earlier rule blocked this rule
6. Rule is disabled (`"enabled": false`)
7. Wrong phase — rule exists in phase that runs after/before the request characteristic

---

## Extended References

For detailed field lists and operator tables, read:
- `references/fields.md` — Complete field reference by category
- `references/operators.md` — Full operator + function reference with examples
- `references/phases.md` — Phase names and compatible products/actions

Load these files when the user asks about a specific field category, needs the full operator list, or is working with a specific Cloudflare product phase.
-e 

---

# Cloudflare Rules Language — Fields Reference

## HTTP Request Fields

| Field | Type | Description |
|---|---|---|
| `http.cookie` | String | Full cookie header string |
| `http.host` | String | Value of the `Host` header (hostname only) |
| `http.referer` | String | Value of the `Referer` header |
| `http.request.body` | String | Raw HTTP request body (requires Transform Rules) |
| `http.request.body.form` | Map | Form-encoded body as key-value pairs |
| `http.request.body.form.names` | Array of strings | Form field names |
| `http.request.body.form.values` | Array of strings | Form field values |
| `http.request.body.mime` | String | MIME type of request body |
| `http.request.body.truncated` | Boolean | Whether body exceeds size limit |
| `http.request.full_uri` | String | Full URI including query string |
| `http.request.headers` | Map | Request headers (key = lowercase name) |
| `http.request.headers.names` | Array of strings | Lowercase header names |
| `http.request.headers.truncated` | Boolean | Whether headers were truncated |
| `http.request.headers.values` | Array of strings | Header values |
| `http.request.method` | String | HTTP method: `"GET"`, `"POST"`, etc. |
| `http.request.timestamp.msec` | Integer | Request time in milliseconds since epoch |
| `http.request.timestamp.sec` | Integer | Request time in seconds since epoch |
| `http.request.uri` | String | URI path + query string (no scheme/host) |
| `http.request.uri.args` | Map | Query string as key-value pairs |
| `http.request.uri.args.names` | Array of strings | Query parameter names |
| `http.request.uri.args.values` | Array of strings | Query parameter values |
| `http.request.uri.path` | String | URI path (no query string) |
| `http.request.uri.query` | String | Query string (no `?`) |
| `http.request.version` | String | HTTP version: `"HTTP/1.1"`, `"HTTP/2"` |
| `http.user_agent` | String | Value of the `User-Agent` header |
| `http.x_forwarded_for` | String | Value of the `X-Forwarded-For` header |

### Accessing Specific Headers

Use map access syntax:
```
http.request.headers["content-type"][0]
http.request.headers["x-api-key"][0]
```
Note: Header names must be **lowercase**.

### Accessing Specific Query Parameters

```
http.request.uri.args["page"][0]
http.request.uri.args["user_id"][0]
```

---

## IP / Network Fields

| Field | Type | Description |
|---|---|---|
| `ip.src` | IP Address | Client IP (not quoted in expressions) |
| `ip.src.asnum` | Integer | ASN of client IP |
| `ip.src.asorg` | String | AS org name |
| `ip.src.continent` | String | Continent code: `"NA"`, `"EU"`, `"AS"`, `"AF"`, `"OC"`, `"SA"`, `"AN"` |
| `ip.src.country` | String | 2-letter ISO 3166-1 alpha-2 country code (uppercase) |
| `ip.src.subdivision_1_iso_code` | String | State/province ISO code |
| `ip.src.subdivision_2_iso_code` | String | Sub-region ISO code |
| `ip.src.is_in_european_union` | Boolean | True if client IP is in EU |
| `ip.geoip.country` | String | Alias for `ip.src.country` |

**CIDR matching examples:**
```
ip.src in {10.0.0.0/8 172.16.0.0/12 192.168.0.0/16}
ip.src eq 203.0.113.5
```

---

## Cloudflare-Specific Fields

| Field | Type | Description |
|---|---|---|
| `cf.bot_management.corporate_proxy` | Boolean | Request from corporate proxy |
| `cf.bot_management.js_detection.passed` | Boolean | Passed JS detection |
| `cf.bot_management.score` | Integer | Bot score 1–99 (1 = bot, 99 = human) |
| `cf.bot_management.static_resource` | Boolean | Identified as static resource request |
| `cf.bot_management.verified_bot` | Boolean | Verified legitimate bot |
| `cf.verified_bot_category` | String | Category of verified bot (e.g., `"Search Engine"`) |
| `cf.client.bot` | Boolean | Request is from a bot (legacy) |
| `cf.edge.server_ip` | IP Address | Cloudflare edge server IP |
| `cf.edge.server_port` | Integer | Port at edge: typically `80` or `443` |
| `cf.hostname.metadata` | String | Hostname metadata (Spectrum) |
| `cf.threat_score` | Integer | Threat score 0–100 (legacy) |
| `cf.tls_cipher` | String | TLS cipher suite name |
| `cf.tls_client_auth.cert_fingerprint_sha256` | String | Client cert SHA-256 fingerprint |
| `cf.tls_client_auth.cert_verified` | Boolean | Client certificate verified |
| `cf.tls_client_auth.cert_serial` | String | Client certificate serial |
| `cf.tls_client_auth.cert_issuer_dn` | String | Client certificate issuer DN |
| `cf.tls_client_auth.cert_subject_dn` | String | Client certificate subject DN |
| `cf.tls_client_auth.cert_not_before` | String | Cert validity start |
| `cf.tls_client_auth.cert_not_after` | String | Cert validity end |
| `cf.tls_version` | String | TLS version: `"TLSv1.2"`, `"TLSv1.3"` |
| `cf.waf.score` | Integer | WAF attack score (higher = less likely attack) |
| `cf.waf.score.class` | String | `"attack"`, `"likely_attack"`, `"likely_clean"`, `"clean"` |
| `cf.waf.score.sqli` | Integer | SQL injection score |
| `cf.waf.score.xss` | Integer | Cross-site scripting score |
| `cf.waf.score.rce` | Integer | Remote code execution score |
| `cf.zone.name` | String | Zone hostname (e.g., `"example.com"`) |
| `cf.zone.plan` | String | Zone plan: `"free"`, `"pro"`, `"biz"`, `"ent"`, `"ENT"` |
| `cf.worker.upstream_zone` | String | Zone name of upstream Worker |
| `cf.random_seed` | Bytes | Random value for sampling (use `len()` for % sampling) |

---

## HTTP Response Fields

Available in response-phase rules (e.g., `http_response_headers_transform`):

| Field | Type | Description |
|---|---|---|
| `http.response.code` | Integer | HTTP response status code |
| `http.response.headers` | Map | Response headers |
| `http.response.headers.names` | Array of strings | Response header names |
| `http.response.headers.values` | Array of strings | Response header values |

---

## Raw Fields (Immutable Across Phases)

Use raw fields to access values before they were modified by earlier rules:

| Raw Field | Original Field |
|---|---|
| `raw.http.request.full_uri` | `http.request.full_uri` |
| `raw.http.request.uri` | `http.request.uri` |
| `raw.http.request.uri.path` | `http.request.uri.path` |
| `raw.http.request.uri.query` | `http.request.uri.query` |
| `raw.http.request.uri.args` | `http.request.uri.args` |
| `raw.http.request.uri.args.names` | `http.request.uri.args.names` |
| `raw.http.request.uri.args.values` | `http.request.uri.args.values` |
| `raw.http.request.headers` | `http.request.headers` |
| `raw.http.request.headers.names` | `http.request.headers.names` |
| `raw.http.request.headers.values` | `http.request.headers.values` |

---

## Field Type Reference

| Type | Notes |
|---|---|
| String | Use with `eq`, `ne`, `contains`, `matches`, `in`, `wildcard` |
| Integer | Use with `eq`, `ne`, `lt`, `le`, `gt`, `ge`, `in` |
| Boolean | Use bare (no operator): `cf.bot_management.verified_bot` or `not cf.bot_management.verified_bot` |
| IP Address | Use with `eq`, `in` (supports CIDR); never quoted |
| Map | Access via `["key"][0]` syntax |
| Array | Use `[*]` with `any()`/`all()` |
-e 

---

# Cloudflare Rules Language — Operators & Functions Reference

## Comparison Operators

| Operator | Type | Description | Example |
|---|---|---|---|
| `eq` | String, Integer, IP | Equal | `http.host eq "example.com"` |
| `ne` | String, Integer, IP | Not equal | `http.request.method ne "GET"` |
| `lt` | Integer | Less than | `cf.bot_management.score lt 30` |
| `le` | Integer | Less than or equal | `cf.threat_score le 10` |
| `gt` | Integer | Greater than | `http.response.code gt 400` |
| `ge` | Integer | Greater than or equal | `cf.waf.score ge 60` |
| `contains` | String | Substring match (case-sensitive) | `http.request.uri.path contains "/wp-admin"` |
| `matches` / `~` | String | RE2 regex match | `http.user_agent matches "(?i)curl"` |
| `in` | String, Integer, IP | Value in set | `ip.src.country in {"US" "CA"}` |
| `wildcard` | String | Glob-style (case-insensitive `*`) | `http.request.uri.path wildcard "/api/*"` |
| `strict wildcard` | String | Glob-style (case-sensitive) | `http.host strict wildcard "*.example.com"` |

### `not` prefix

`not` negates any comparison:
```
not ip.src.country in {"US" "CA"}
not http.request.uri.path contains "/admin"
not cf.bot_management.verified_bot
```

---

## Logical Operators

| Operator | Description | Precedence |
|---|---|---|
| `not` | Negation | Highest |
| `and` | Logical AND | Middle |
| `or` | Logical OR | Lower |
| `xor` | Exclusive OR | Lower |

**Operator precedence** (high → low): `not` > `and` > `xor` > `or`

Use parentheses to override:
```
(http.host eq "a.com" or http.host eq "b.com") and http.request.method eq "POST"
```

---

## Grouping Symbols

- `(` `)` — Group expressions to control evaluation order
- `{` `}` — Define sets for `in` operator: `ip.src.country in {"US" "CA" "GB"}`

---

## Functions

### String Manipulation

**`lower(field)`** — Convert to lowercase
```
lower(http.user_agent) contains "mozilla"
lower(http.request.uri.path) eq "/admin"
```

**`upper(field)`** — Convert to uppercase

**`len(field)`** — Length of string or array
```
len(http.request.uri.path) gt 100
len(http.request.headers.names) gt 20
```

**`substring(field, start, end)`** — Extract substring (0-indexed, exclusive end)
```
substring(http.request.uri.path, 0, 5) eq "/api/"
```

**`concat(val1, val2, ...)`** — Concatenate strings (useful in rewrite rules)
```
concat("/new", http.request.uri.path)
```

**`regex_replace(field, pattern, replacement)`** — Replace using RE2 regex
```
regex_replace(http.request.uri.path, "^/old/", "/new/")
```

**`url_decode(field)`** — URL-decode a string
```
url_decode(http.request.uri.path) contains "/../"
```

**`to_string(field)`** — Convert non-string to string
```
to_string(http.response.code) eq "200"
```

---

### Array Functions

**`any(array[*] operator value)`** — True if ANY element satisfies condition
```
any(http.request.headers.names[*] eq "x-forwarded-for")
any(http.request.uri.args.values[*] contains "script>")
any(http.request.headers["accept"][*] contains "text/html")
```

**`all(array[*] operator value)`** — True if ALL elements satisfy condition
```
all(http.request.headers.names[*] ne "")
```

---

### Lookup / Encoding Functions

**`lookup_json_string(field, key)`** — Extract string from JSON field by key
**`lookup_json_integer(field, key)`** — Extract integer from JSON field by key

**`uuidv4()`** — Generate a UUID (useful in dynamic values for rewrite rules)

---

## Value Syntax Examples

### Strings

```
# Quoted string (must escape \ and ")
http.host eq "example.com"
http.request.uri.path eq "/foo\"bar"

# Raw string (no escaping needed)
http.request.uri.path eq r"/foo"bar"

# Multi-word (still uses quotes)
http.user_agent contains "Mozilla/5.0"
```

### Integers
```
cf.edge.server_port eq 443
cf.bot_management.score lt 30
http.response.code in {400 401 403 404}
```

### IP Addresses (never quoted)
```
ip.src eq 192.0.2.1
ip.src in {10.0.0.0/8 172.16.0.0/12}
ip.src.asnum eq 13335
```

### Sets
```
# Strings in set — space-separated, each quoted
ip.src.country in {"US" "CA" "GB" "AU"}
http.request.method in {"POST" "PUT" "PATCH"}

# Integers in set — no quotes
cf.edge.server_port in {80 443 8080 8443}

# IPs in set — no quotes
ip.src in {203.0.113.0/24 198.51.100.0/24}
```

### Booleans (no operator needed)
```
cf.bot_management.verified_bot
not cf.bot_management.verified_bot
cf.ip_metadata.type == "sinkhole"    ← WRONG
cf.ip_metadata.type eq "sinkhole"    ← CORRECT
```

---

## Regex (RE2 Syntax)

Cloudflare uses **RE2** regex engine. Supported features:

| Feature | Syntax | Example |
|---|---|---|
| Case-insensitive | `(?i)` prefix | `(?i)curl` |
| Anchors | `^`, `$` | `^/api/` |
| Character classes | `[a-z]`, `\d`, `\w`, `\s` | `\d+` |
| Quantifiers | `*`, `+`, `?`, `{n}`, `{n,m}` | `\d{1,3}` |
| Alternation | `|` | `GET|POST` |
| Groups (non-capturing) | `(?:...)` | `(?:foo|bar)` |
| Dot | `.` (any char except `\n`) | `.*` |

**NOT supported in RE2:**
- Lookaheads/lookbehinds: `(?=...)`, `(?!...)`, `(?<=...)`, `(?<!...)`
- Backreferences: `\1`
- Possessive quantifiers
- Atomic groups

---

## Common Expression Patterns

```
# Block specific countries
ip.src.country in {"CN" "RU" "KP"}

# Target admin paths
http.request.uri.path matches "^/admin(/.*)?$"

# Challenge low bot scores
cf.bot_management.score lt 30 and not cf.bot_management.verified_bot

# WAF score-based challenge
cf.waf.score lt 20

# API path exclusion
not http.request.uri.path matches "^/api/public/"

# Block specific user agents
lower(http.user_agent) matches "(?:sqlmap|nikto|masscan)"

# Large request bodies
len(http.request.body) gt 1000000

# Specific header required
not any(http.request.headers.names[*] eq "x-api-key")

# Enterprise zone scoping (required for account-level rules)
(http.host eq "example.com") and cf.zone.plan eq "ENT"

# POST to login endpoint
http.request.method eq "POST" and http.request.uri.path eq "/login"

# Sampling (5% of traffic)
len(cf.random_seed) % 20 eq 0
```
-e 

---

# Cloudflare Ruleset Engine — Phases Reference

## Request Phases (in execution order)

| Phase | Product | Common Actions |
|---|---|---|
| `http_request_sanitize` | WAF (sanitization) | `sanitize` |
| `http_request_transform` | Transform Rules (URL rewrite) | `rewrite` |
| `http_request_firewall_custom` | WAF Custom Rules | `block`, `challenge`, `managed_challenge`, `js_challenge`, `skip`, `log`, `rewrite` |
| `http_request_late_transform` | Transform Rules (headers, late) | `rewrite` |
| `http_request_firewall_managed` | WAF Managed Rules | `execute`, `skip` |
| `http_request_origin` | Origin Rules | `route` |
| `http_request_cache_settings` | Cache Rules | `set_cache_settings` |
| `http_config_settings` | Configuration Rules | `set_config` |
| `http_request_redirect` | URL Redirects (Single, Bulk) | `redirect` |
| `http_request_dynamic_redirect` | Dynamic URL Redirects | `redirect` |

## Response Phases

| Phase | Product | Common Actions |
|---|---|---|
| `http_response_headers_transform` | Transform Rules (response headers) | `rewrite` |
| `http_response_firewall_managed` | Response WAF | `execute` |
| `http_custom_errors` | Custom Error Rules | `serve_error` |
| `http_response_compression` | Compression Rules | `compress_response` |
| `http_log_custom_fields` | Logpush Custom Fields | `log_custom_field` |

## DDoS Phases

| Phase | Product | Common Actions |
|---|---|---|
| `ddos_l4` | L3/4 DDoS Protection | `execute` |
| `ddos_l7` | HTTP DDoS Protection | `execute` |

---

## Phase Scope Notes

- Phases run at **account** level first, then **zone** level
- Account-level entry point rulesets have `kind: "root"`
- Zone-level entry point rulesets have `kind: "zone"`
- Field values are **immutable within a phase** — rules in the same phase share the same field snapshot
- Fields can differ between phases (e.g., after URL rewrite, `http.request.uri.path` changes in later phases)

## Account-Level Rules Requirement

Rules in entry point rulesets **at the account level** must end with:
```
and cf.zone.plan eq "ENT"
```
...and any custom conditions must be wrapped in parentheses:
```
(http.host eq "example.com") and cf.zone.plan eq "ENT"
```
This ensures rules only apply to Enterprise zones.

---

## Product → Phase Quick Lookup

| If working with... | Use phase... |
|---|---|
| WAF Custom Rules | `http_request_firewall_custom` |
| WAF Managed Rules | `http_request_firewall_managed` |
| URL Rewrite (path/query) | `http_request_transform` |
| Request Header Modification | `http_request_late_transform` |
| Response Header Modification | `http_response_headers_transform` |
| Cache Rules | `http_request_cache_settings` |
| Redirect Rules | `http_request_redirect` |
| Origin Rules | `http_request_origin` |
| Configuration Rules | `http_config_settings` |
| DDoS L7 | `ddos_l7` |

---

## Skip Action — What Can Be Skipped

| skip `action_parameters` | Effect |
|---|---|
| `"ruleset": "current"` | Skip all remaining rules in current entry point ruleset |
| `"phases": ["http_request_firewall_managed"]` | Skip entire phase |
| `"rulesets": ["<id>"]` | Skip specific managed rulesets |
| `"rules": {"<rs_id>": ["<rule_id>"]}` | Skip specific rules in a managed ruleset |
| `"products": ["waf", "rateLimit", ...]` | Skip non-Ruleset-Engine products |

**Skippable non-engine products**: `"waf"`, `"rateLimit"`, `"securityLevel"`, `"hot"` (hotlink protection), `"bic"` (browser integrity check), `"uaBlock"`, `"zoneLockdown"`

---

## Override Priority

When deploying managed rulesets with overrides:

1. **Rule overrides** (highest priority)
2. **Tag/category overrides**  
3. **Ruleset overrides** (lowest priority)

Override order within the same level: **later entries override earlier entries**.
