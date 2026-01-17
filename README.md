# Oxide Resource Identifier (ORI) Specification

**Version**: 0.9.0-pre  
**License**: CC-BY-SA-4.0  
**Status**: Pre-release / Candidate

---

## Abstract

ORI is a URI-superset syntax for declarative resource operations. It extends standard URIs with options and macros while maintaining full backward compatibility. ORI provides a uniform interface for specifying not just resources, but how to fetch, process, and transform them.

---

## Design Principles

1. **URI Compatible**: Every URI is a valid ORI
2. **Declarative**: Operations in the identifier
3. **Composable**: Layer schemes for pipelines
4. **Self-Describing**: Metadata travels with the URI

---

## Conceptual Layers

ORI defines three distinct conceptual layers:

| Layer                    | Description                                                                                   | Example                                       |
| ------------------------ | --------------------------------------------------------------------------------------------- | --------------------------------------------- |
| **ORI Identifier**       | A single line of ORI syntax: a URI optionally extended with options                           | `https://example.com/data.json\|=timeout+30s` |
| **ORI File**             | A `.oxide` file containing multiple ORI identifiers with sections, variables, and inheritance | See File Format section                       |
| **ORI Evaluation Model** | The processing semantics that transform an ORI identifier into fetched/transformed resources  | See Processing Phases                         |

These layers are independent:

- An **ORI Identifier** can be used standalone (e.g., passed as a CLI argument)
- An **ORI File** organizes multiple identifiers for batch processing
- The **ORI Evaluation Model** applies to any identifier regardless of its source

---

## Non-Goals

ORI intentionally does not address the following:

1. **Workflow orchestration**: ORI specifies _what_ to fetch and _how_ to process it, not _when_ or in what order relative to other operations. Use workflow engines (Airflow, Make, etc.) for orchestration.

2. **API specification**: ORI is not a replacement for OpenAPI, GraphQL schemas, or API documentation. ORI references resources; it does not define them.

3. **Execution semantics**: ORI does not define how implementations should execute operations (parallel vs sequential, lazy vs eager). These are implementation decisions.

4. **Transport protocol**: ORI extends URI syntax but does not define new transport protocols. Scheme handlers are implementation-defined.

5. **Data modeling**: ORI describes how to fetch and transform resources, not how to model or store the resulting data.

---

## Syntax

```
SCHEME://TARGET|=OPTION|=KEY+VALUE|=KEY+V1+V2+V3
```

### Components

- **SCHEME**: URI scheme, potentially compound (e.g., `llm.http`, `ocr.file`)
- **TARGET**: Scheme-specific target (path, URL, query string)
- **|=**: Option delimiter (chosen for low collision probability)
- **Options**: Flags, key-value pairs, or value lists

### URI Compatibility

All valid URIs are valid ORIs. Options append after standard URI components:

```
https://example.com/path?query=value|=timeout+30s|=retry+3
└────────── valid URI ──────────────┘└─── ORI options ───┘
```

The `|=` delimiter: visually distinct, rare in URIs, unambiguous in shells.

---

## Options

### Syntax

```
|=flag                    # Boolean flag
|=key+value               # Single value
|=key+v1+v2+v3            # Value list (multiple + separated values)
```

Chain multiple options:

```
|=flag1|=flag2|=key+value
```

### Processing Order

**Options execute left to right.** This is a fundamental rule of ORI processing.

Each option operates on the output of the previous option. This enables predictable pipelines:

```oxide
http://archive.org/data.tar.gz|=extract+tar|=glob+**/*.json|=transform+jq+'.data'
#                              ↓            ↓               ↓
#                         1. Extract    2. Filter       3. Transform
```

Order matters: you cannot glob inside an archive without extracting first.

### Processing Phases

ORI processing occurs in distinct phases. This ensures predictable behavior for variable expansion, option inheritance, and conditional evaluation.

| Phase                 | Description                             | Operations Performed                                                                                                            |
| --------------------- | --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **1. Parse-Time**     | Syntax parsing and structural expansion | - Parse ORI syntax (delimiters, quoting)<br>- Expand macros (e.g., `suffix`)                                                    |
| **2. Pre-Execution**  | Static configuration resolution         | - Resolve variables (`${VAR}`)<br>- Apply option inheritance (section defaults)<br>- Merge duplicate options (rightmost wins)   |
| **3. Execution-Time** | Dynamic evaluation and processing       | - Evaluate conditional options (`\|=if+...`)<br>- Fetch resource (scheme handler)<br>- Apply options (left-to-right processing) |

### Quoted Values

Values containing spaces or special characters must be single-quoted:

```
|=prompt+'extract key concepts'
|=transform+jq+'.items[] | select(.active)'
|=query+'SELECT * FROM users WHERE name = "test"'
```

Quoting rules:

- Single quotes (`'`) delimit values with spaces or special characters
- Single quotes within a quoted value must be percent-encoded (`%27`)
- Unquoted values cannot contain spaces

### Standard Options

| Option          | Description                     | Example                                   |
| --------------- | ------------------------------- | ----------------------------------------- |
| `timeout`       | Operation timeout               | `\|=timeout+30s`                          |
| `retry`         | Retry attempts                  | `\|=retry+3`                              |
| `retry_delay`   | Delay between retries           | `\|=retry_delay+5s`                       |
| `retry_backoff` | Backoff multiplier              | `\|=retry_backoff+2`                      |
| `header`        | HTTP header                     | `\|=header+Authorization+Bearer token`    |
| `auth`          | Basic auth                      | `\|=auth+user+pass`                       |
| `api_key`       | API keys (supports multiple)    | `\|=api_key+key1+key2`                    |
| `format`        | Output format                   | `\|=format+json`                          |
| `glob`          | Pattern matching                | `\|=glob+**/*.txt`                        |
| `glob_ft`       | File type filter                | `\|=glob_ft+md+html`                      |
| `extract`       | Archive extraction              | `\|=extract+tar`                          |
| `stream`        | Real-time processing            | `\|=stream`                               |
| `cache`         | Cache control with TTL          | `\|=cache+ttl+3600`                       |
| `transform`     | Inline data transformation      | `\|=transform+jq+'.items[]'`              |
| `hash`          | Cryptographic hash verification | `\|=hash+sha256+abc123...`                |
| `sig`           | Signature verification          | `\|=sig+pgp+https://example.com/file.sig` |
| `method`        | HTTP method                     | `\|=method+POST`                          |
| `body`          | Request body (@ for file ref)   | `\|=body+data` or `\|=body@file.json`     |
| `min_size`      | Minimum file size filter        | `\|=min_size+10MB`                        |
| `max_size`      | Maximum file size filter        | `\|=max_size+1GB`                         |
| `secret_ref`    | Secret vault reference          | `\|=secret_ref+vault://path/to/secret`    |

### Scheme-Specific Options

Compound schemes (e.g., `llm.http`, `docker.registry`) may define additional options beyond those listed above. Common examples include:

| Scheme Prefix | Option        | Description                                     |
| ------------- | ------------- | ----------------------------------------------- |
| `llm.*`       | `prompt`      | Natural language instruction for LLM processing |
| `llm.*`       | `summarize`   | Request summarization of content                |
| `llm.*`       | `depth`       | Search/analysis depth level                     |
| `llm.*`       | `max_sources` | Maximum number of sources to consult            |
| `docker.*`    | `arch`        | Target architecture(s)                          |
| `docker.*`    | `platform`    | Target platform specification                   |

Implementations SHOULD document scheme-specific options they support. Unknown scheme-specific options follow the same forward-compatibility rules as unknown standard options (ignore with optional warning).

### Extended Option Reference

#### Cache Control

The `cache` option controls caching behavior for fetched resources:

```oxide
|=cache+ttl+3600        # Cache for 1 hour (3600 seconds)
|=cache+ttl+1h          # Same, using duration literal
|=cache+no-cache        # Bypass cache, always fetch fresh
|=cache+must-revalidate # Use cache but revalidate with origin
```

| Directive         | Value Required | Behavior                                                         |
| ----------------- | -------------- | ---------------------------------------------------------------- |
| `ttl`             | Yes (duration) | Cache resource for specified duration                            |
| `no-cache`        | No             | Skip cache, fetch from origin                                    |
| `must-revalidate` | No             | Use cached copy but verify with origin (e.g., If-Modified-Since) |

Cache keys SHOULD include the full ORI including options that affect the response.

#### Transform

The `transform` option applies inline transformations to fetched content:

```oxide
|=transform+jq+'.items[] | select(.active)'
|=transform+xpath+'//div[@class="content"]'
|=transform+jsonpath+'$.results[*].name'
|=transform+regex+'<title>(.*?)</title>'
```

| Type       | Input Format | Description                            |
| ---------- | ------------ | -------------------------------------- |
| `jq`       | JSON         | jq filter expression                   |
| `xpath`    | XML/HTML     | XPath 1.0 expression                   |
| `jsonpath` | JSON         | JSONPath expression                    |
| `regex`    | Text         | Regular expression with capture groups |

Transform expressions containing spaces or special characters MUST be quoted.

#### Stream

The `stream` option enables streaming/chunked processing:

```oxide
http://large-file.example.com/data.jsonl|=stream|=transform+jq+'.event'
```

When `|=stream` is present:

- Implementation SHOULD process content incrementally
- Memory usage SHOULD remain bounded regardless of resource size
- Transform operations SHOULD operate on chunks/lines rather than full content

### Conditional Options

Dynamic behavior based on conditions:

```
|=if+condition+option
|=if+condition+key+value
```

Conditional options allow ORIs to adapt based on runtime conditions. If the condition evaluates to true, the specified option is applied.

```oxide
# Only retry if the resource exists
http://api.example.com/data|=if+exists+retry+3

# Apply timeout only in production environment
http://api.example.com/data|=if+env_prod+timeout+5s

# Multiple conditional options
http://api.example.com/data|=if+env_prod+timeout+5s|=if+env_dev+timeout+60s
```

#### Condition Semantics

Conditions are identifiers evaluated at runtime. The following rules apply:

1. **Conditions are boolean**: A condition evaluates to true or false
2. **Unknown conditions evaluate to false**: Implementations MUST NOT error on unrecognized conditions
3. **Conditions are not values**: `|=if+condition+option` gates `option`, it does not pass `condition` as a value
4. **Each conditional gates one option**: To conditionally apply multiple options, use multiple `|=if` clauses
5. **Conditions are read-only**: Conditions MAY only observe state, never mutate it. Evaluating a condition MUST NOT have side effects

#### Standard Conditions

Implementations SHOULD recognize these common conditions:

| Condition  | True when                              |
| ---------- | -------------------------------------- |
| `exists`   | The resource exists (HEAD returns 2xx) |
| `env_prod` | Environment is production              |
| `env_dev`  | Environment is development             |
| `env_test` | Environment is test                    |
| `online`   | Network connectivity is available      |
| `offline`  | Network connectivity is unavailable    |

Custom conditions are permitted. Implementations SHOULD document supported conditions.

---

## Variables

Variables enable reusable values within ORI files through definition and expansion.

### Variable Definition

```
|=var+name+value
```

Defines a variable `name` with the specified `value`.

### Variable Expansion

Variables are expanded using `${name}` syntax in targets and option values:

```oxide
# Define variables
|=var+base_url+https://api.example.com
|=var+version+v2

# Use in targets
${base_url}/${version}/users|=timeout+30s
${base_url}/${version}/posts|=timeout+30s
```

### Scope and Precedence

Variables are scoped to the file in which they are defined and follow these rules:

1. **File scope**: Variables are available to all subsequent ORIs after their definition
2. **Section headers do not create new scopes**: A variable defined in one section is available in later sections
3. **Redefinition overwrites**: If a variable is defined multiple times, the last definition wins
4. **Environment variables take precedence**: Environment variables override file-defined variables of the same name
5. **Undefined variables**: Expanding an undefined variable that is not set in the environment is an error

#### Precedence Order (highest to lowest)

1. Environment variables
2. File-defined variables (last definition wins)

```oxide
|=var+API_URL+https://default.example.com
|=var+API_URL+https://override.example.com  # This wins

# But if API_URL is set in environment, that takes precedence
${API_URL}/endpoint
```

### Environment Variables

Environment variables use the same `${NAME}` syntax and take precedence over file-defined variables:

```oxide
# Uses environment variable if set, otherwise file variable
|=var+API_KEY+default_key
http://api.example.com/|=api_key+${API_KEY}
```

---

## Protocol-Agnostic Globbing

Universal globbing across all URI schemes:

```oxide
http://mirror.org/packages/|=glob+gcc*|=glob_ft+tar.gz
ftp://archive.org/data/2024/|=glob+**/*.csv
s3://bucket/logs/|=glob+2024-01-*/*.json
```

### Glob Patterns

| Pattern | Matches                         |
| ------- | ------------------------------- |
| `*`     | Any characters except `/`       |
| `**`    | Recursive (crosses directories) |
| `?`     | Single character                |
| `[abc]` | Character class                 |
| `{a,b}` | Brace expansion                 |

### Brace Expansion vs File Type Filter

| Syntax              | Requires       | Expansion Point          |
| ------------------- | -------------- | ------------------------ |
| `*.{md,txt}`        | Server support | Server-side (in URI)     |
| `\|=glob_ft+md+txt` | Client support | Client-side (post-fetch) |

Use brace expansion when the server supports it (filesystem, some APIs). Use `|=glob_ft` for universal client-side filtering across any scheme.

### Implementation Notes

Glob behavior depends on scheme:

- **file://**: Native OS glob
- **http/https**: Requires directory listing or API support
- **ftp**: FTP LIST + client-side matching
- **s3**: S3 ListObjects API

If glob unsupported: error, treat literally, or skip with warning.

### Examples

```oxide
# Package mirror - download all GCC tarballs
http://mirror.kernel.org/gnu/gcc/|=glob+gcc-*|=glob_ft+tar.xz

# Web scraping - get all API docs
https://docs.example.com/|=glob+api/**/*.html|=glob_ft+html

# Backup - all configs from FTP
ftp://backup.example.com/configs/|=glob+**/*.{conf,ini,yaml}

# Mixed - glob + process
http://archive.org/papers/|=glob+2024/**/*.pdf|=extract+text|=format+markdown
```

### Processing Order

As defined in the Options section, options execute **left to right**:

```oxide
# 1. Fetch → 2. Extract → 3. Glob → 4. Filter
http://mirror.org/gcc.tar.xz|=extract+tar|=glob+**/*.h|=glob_ft+h+hpp
```

---

## Compound Schemes

Dot notation for layered processing:

```
llm.http://example.com/|=prompt+analyze
ocr.file:///scan.pdf|=lang+en
auth.json.http://api.com/data|=token+abc
```

Read right-to-left: `llm.http` = fetch via HTTP, then process with LLM.

Compound schemes are evaluated **right-to-left** as processing layers. The rightmost component is the base transport scheme, and subsequent components to the left act as processing layers or modifiers on the result of the previous layer.

```
layer2.layer1.base://target
└────┘ └────┘ └──┘
  3      2     1  (Evaluation Order)
```

---

## Macros

Macros are parse-time expansions that turn a single ORI line into multiple effective ORIs (currently only suffix expansion is defined).

### Suffix Expansion

The `suffix` option expands a base URI into multiple URIs by appending path suffixes:

```oxide
https://docs.example.com/|=suffix+api.html|=suffix+guide.html
```

Expands to:

```
https://docs.example.com/
https://docs.example.com/api.html
https://docs.example.com/guide.html
```

#### Syntax

```
|=suffix+path           # Append path to base URI
|=suffix_root+false     # Exclude the base URI from expansion
```

#### Behavior

1. **Multiple suffixes**: Each `|=suffix` option adds one expansion
2. **Base inclusion**: By default, the base URI is included in the expansion
3. **Path joining**: Suffixes are joined with `/` if the base doesn't end with one
4. **Option inheritance**: Other options on the line apply to all expanded URIs

#### Examples

```oxide
# Documentation pages - fetches 4 URLs
https://docs.example.com/|=suffix+index.html|=suffix+api.html|=suffix+guide.html|=timeout+30s

# Without base URI - fetches only the suffixed paths
https://api.example.com/v2/|=suffix+users|=suffix+posts|=suffix+comments|=suffix_root+false

# Combined with variables
|=var+base+https://cdn.example.com/assets
${base}/|=suffix+main.css|=suffix+main.js|=suffix+logo.png
```

#### Expansion Order

Suffixes are expanded in the order they appear, left to right. The base URI (if included) comes first.

---

## File Format

ORI identifiers can be organized in structured text files for batch processing.

### Structure

```oxide
# Comment lines start with #

[Section Name]
https://example.com/file1.txt
https://example.com/file2.txt|=timeout+60s

[Another Section]
ftp://server.com/data/*.zip|=retry+3
```

### Sections

- Section headers: `[Section Name]`
- Optional, used for organization only
- No semantic meaning defined by ORI (application-specific)

### Option Inheritance

Sections can define default options that apply to all ORIs within that section:

```oxide
[API Endpoints]
|=timeout+30s|=retry+3|=api_key+${API_KEY}

https://api.example.com/users
https://api.example.com/posts
https://api.example.com/comments
```

All three URIs inherit `timeout+30s`, `retry+3`, and `api_key+${API_KEY}`.

Options specified on individual ORIs override inherited options:

```oxide
[API Endpoints]
|=timeout+30s

https://api.example.com/users
https://api.example.com/slow-endpoint|=timeout+120s  # Overrides to 120s
```

#### Precedence Rule

Effective options are computed by merging in this order (later sources override earlier):

```
Section defaults → Line options (left to right)
```

For the same option key, the rightmost occurrence wins:

```oxide
[Section]
|=timeout+30s|=retry+3

https://example.com/api|=timeout+60s|=timeout+90s
# Effective: timeout=90s, retry=3
```

This rule applies after variable expansion but before conditional evaluation.

### Line Continuation

Use backslash for multi-line ORIs:

```oxide
https://api.example.com/endpoint\
?param1=value1\
&param2=value2\
|=timeout+30s\
|=retry+3
```

### Multiline Targets

Use triple quotes for multiline targets (useful for search queries, prompts, etc.):

```oxide
llm.search:"""
Comprehensive analysis of transformer
attention mechanisms in modern NLP,
including comparisons of different
architectural variants.
"""|=max_sources+50|=timeout+600s
```

Syntax:

- Opening: `SCHEME:"""` on one line
- Content: Multiple lines of text
- Closing: `"""` alone on a line, optionally followed by options
- Options: Appear after closing `"""`

---

## Archive Operations

Extract archives during fetch:

```oxide
http://mirror.org/gcc-13.tar.xz|=extract+tar
ftp://archive.org/data.json.gz|=extract+gzip
```

Supports: `tar`, `gzip`, `bzip2`, `xz`, `zip`, `7z`

### Combining with Glob

```oxide
# Extract, THEN filter
http://archive.tar.xz|=extract+tar|=glob+**/*.h|=glob_ft+h+hpp
```

Per the processing order rule (see Options section):

1. Fetch archive
2. Extract → directory tree
3. Glob pattern matching
4. File type filtering

---

## Integrity Checking

ORI supports cryptographic verification of resources using signatures and hashes.

### Hash Verification

```oxide
https://example.com/file.tar.gz|=hash+sha256+abc123def456...
```

The `hash` option specifies the algorithm and expected hash value. Implementations MUST verify the hash after fetching and before processing.

Supported algorithms: `md5`, `sha1`, `sha256`, `sha384`, `sha512`

### Signature Verification

```oxide
https://example.com/file.tar.gz|=sig+pgp+https://example.com/file.tar.gz.sig
```

The `sig` option specifies the signature type and location of the signature file.

### Multiple Hashes

For defense in depth, multiple hashes can be specified:

```oxide
https://example.com/file.tar.gz|=hash+sha256+abc123...|=hash+sha512+def456...
```

All specified hashes MUST match for the resource to be accepted.

---

## Secrets and Credentials

Inline credential passing (use with caution):

```oxide
# API keys
http://api.example.com/v1/|=api_key+sk_live_abc123

# Multiple keys for rotation
http://api.example.com/v1/|=api_key+key1+key2|=retry+3

# Basic auth
http://api.com/data|=auth+user+pass

# Bearer token
http://api.com/data|=header+Authorization+Bearer token
```

### Security

**Warning**: Credentials are plaintext. Use:

- File permissions (`chmod 600`)
- Environment variables: `|=api_key+${API_KEY}`
- `.gitignore` for credential files
- Secret vaults with reference URIs

---

---

## Extension Guidelines

ORI is designed to be extended. When creating custom schemes or options:

### Custom Schemes

1. **Namespace wisely**: Use reverse-domain notation for organization-specific schemes

   ```
   com.myorg.customscheme://target
   ```

2. **Compound for composition**: Use dot notation to layer semantics

   ```
   ai.vision.http://example.com/image.jpg
   ```

3. **Document clearly**: Specify what the scheme does and what options it accepts

4. **Fallback gracefully**: Unknown schemes can be ignored or treated as opaque strings

### Custom Options

1. **Use descriptive names**: `max_retries` not `mr`
2. **Include units**: `timeout+30s` not `timeout+30`
3. **Namespace if needed**: `myapp.option+value`
4. **Document types**: String, int, boolean, list

### Reserved Namespaces

To ensure future compatibility, the following option namespaces are reserved for official specification use and MUST NOT be used for custom extensions:

- `core.*`
- `sys.*`
- `impl.*`

---

## ABNF Grammar

### ORI Line Syntax

```abnf
ori-line      = uri [ options ]
uri           = scheme ":" target
scheme        = simple-scheme / compound-scheme
simple-scheme = ALPHA *( ALPHA / DIGIT / "+" / "-" / "." )
compound-scheme = simple-scheme *( "." simple-scheme )
target        = *( unreserved / pct-encoded / sub-delims / ":" / "@" / "/" / "?" / "#" )
              / multiline-target

multiline-target = '"""' *CHAR '"""'

options       = 1*( "|=" option )
option        = option-flag / option-kv / option-conditional / option-var
option-flag   = key
option-kv     = key "+" value *( "+" value )
option-conditional = "if" "+" condition "+" key [ "+" value ]
option-var    = "var" "+" varname "+" value
key           = 1*( ALPHA / DIGIT / "-" / "_" / "." )
varname       = 1*( ALPHA / DIGIT / "_" )
value         = unquoted-value / quoted-value
unquoted-value = 1*( unreserved / pct-encoded / sub-delims / env-var )
quoted-value  = "'" *( %x20-26 / %x28-7E / env-var ) "'"  ; Single-quoted, allows spaces
condition     = 1*( ALPHA / DIGIT / "_" )

env-var       = "${" 1*( ALPHA / DIGIT / "_" ) "}"
unreserved    = ALPHA / DIGIT / "-" / "." / "_" / "~"
pct-encoded   = "%" HEXDIG HEXDIG
sub-delims    = "!" / "$" / "&" / "'" / "(" / ")" / "*" / "," / ";" / "="
```

### File Format Syntax

```abnf
oxide-file    = *( line LF )
line          = blank-line / comment-line / section-header / variable-def / continued-line / ori-line

blank-line    = *WSP
comment-line  = *WSP "#" *CHAR
section-header = "[" section-name "]" [ section-options ]
section-name  = 1*( ALPHA / DIGIT / SP / "-" / "_" / ":" )
section-options = options

variable-def  = "|=" option-var

continued-line = partial-line "\" LF line
partial-line  = *CHAR

LF            = %x0A
WSP           = SP / HTAB
SP            = %x20
HTAB          = %x09
```

### Duration Literals

```abnf
duration      = 1*DIGIT duration-unit
duration-unit = "ms" / "s" / "m" / "h" / "d"
                ; milliseconds, seconds, minutes, hours, days
```

Duration literals are used in options like `timeout`, `retry_delay`, and `cache+ttl`:

| Unit | Meaning      | Example |
| ---- | ------------ | ------- |
| `ms` | Milliseconds | `500ms` |
| `s`  | Seconds      | `30s`   |
| `m`  | Minutes      | `5m`    |
| `h`  | Hours        | `1h`    |
| `d`  | Days         | `7d`    |

Bare integers without units are interpreted as seconds for backward compatibility.

### Standard Option Types

```abnf
; Integrity checking
hash-option   = "hash" "+" hash-algo "+" hash-value
hash-algo     = "md5" / "sha1" / "sha256" / "sha384" / "sha512"
hash-value    = 1*HEXDIG
sig-option    = "sig" "+" sig-type "+" sig-uri
sig-type      = "pgp" / "gpg" / "minisign" / "cosign"
sig-uri       = uri

; Streaming and caching
stream-option = "stream"
cache-option  = "cache" "+" cache-directive [ "+" cache-value ]
cache-directive = "ttl" / "no-cache" / "must-revalidate"
cache-value   = duration / 1*DIGIT

; Transforms
transform-option = "transform" "+" transform-type "+" transform-expr
transform-type = "jq" / "xpath" / "jsonpath" / "regex"
transform-expr = quoted-value

; Macros
suffix-option = "suffix" "+" path-segment
suffix-root-option = "suffix_root" "+" ( "true" / "false" )
path-segment = 1*( unreserved / pct-encoded / "@" / "!" / "$" / "&" / "'" / "(" / ")" / "*" / "+" / "," / ";" / "=" )

; HTTP options
method-option = "method" "+" http-method
http-method = "GET" / "POST" / "PUT" / "DELETE" / "PATCH" / "HEAD" / "OPTIONS"
body-option = "body" "+" value / "body@" file-path
file-path = 1*( unreserved / pct-encoded / "/" / "." )

; Size filters
size-option = ( "min_size" / "max_size" ) "+" size-value
size-value = 1*DIGIT [ size-unit ]
size-unit = "B" / "KB" / "MB" / "GB" / "TB"
```

---

## Security Considerations

### Option Injection

Implementations MUST sanitize option values to prevent injection attacks. Option values should be validated against expected types and ranges before use.

### Credential Security

**Critical**: ORI supports inline credentials for convenience, but this has security implications:

1. **File permissions**: `.oxide` files with credentials MUST be restricted (`chmod 600`)
2. **Never commit**: Add `.oxide` files with credentials to `.gitignore`
3. **Environment variables**: Prefer `${ENV_VAR}` over hardcoded secrets
4. **Audit logging**: Log all credential usage for security monitoring
5. **Rotation**: Use multiple keys with `|=api_key+key1+key2` for safe rotation

**Best practice**: Use a dedicated secrets manager and reference credentials by ID:

```oxide
# Good: reference to secret vault
http://api.example.com/v1/|=secret_ref+vault://prod/api_key

# Acceptable: environment variable
http://api.example.com/v1/|=api_key+${API_KEY}

# Avoid: hardcoded in file (unless encrypted)
http://api.example.com/v1/|=api_key+sk_live_abc123xyz
```

### File Access

For `file://` URIs with globs:

1. **Restrict base paths**: Only allow access to specified directories
2. **Validate expansions**: Ensure glob results don't escape allowed paths
3. **Limit recursion**: Cap `**` recursion depth
4. **Size limits**: Enforce maximum file sizes

### Capability Disclosure

Implementations SHOULD expose a **Capability Manifest** that details supported schemes, options, and conditions. This allows users and tooling to validate ORIs before execution.

```json
{
  "schemes": ["http", "https", "file", "s3"],
  "options": ["timeout", "retry", "glob", "transform"],
  "conditions": ["exists", "env_prod", "online"]
}
```

This transparency helps avoid runtime errors due to environment mismatches.

### Compound Scheme Risks

Compound schemes (e.g., `llm.http://`) may grant elevated capabilities. Implementations SHOULD:

1. **Require explicit permission** for compound schemes that combine capabilities
2. **Sandbox execution** of automated processing (LLM, OCR, etc.)
3. **Rate limit** expensive operations
4. **Audit log** all compound scheme invocations

---

## Error Handling

This section defines required and recommended error behavior for ORI implementations.

### Forward Compatibility

Implementations SHOULD ignore unknown option keys (those not defined in this specification or by the specific scheme/handler) to support forward-compatible extensions. This allows ORI files written for newer spec versions to be processed by older implementations without errors.

Unknown options MUST NOT cause parsing to fail. Implementations MAY log a warning but MUST continue processing.

**Important**: Unknown options are discarded before execution and do not participate in conditionals. A conditional option `\|=if+cond+unknown_opt` is effectively a no-op if `unknown_opt` is not recognized, even if `cond` is true.

### Error Classes

| Error Class         | Severity  | Description                                                            |
| ------------------- | --------- | ---------------------------------------------------------------------- |
| Parse error         | Fatal     | Malformed ORI syntax (unclosed quotes, invalid characters)             |
| Undefined variable  | Fatal     | Reference to undefined variable not in environment                     |
| Unknown scheme      | Warning   | Scheme has no registered handler                                       |
| Unknown option      | Ignore    | Option not recognized by implementation                                |
| Unsupported feature | Warning   | Feature not implemented (e.g., glob on HTTP without directory listing) |
| Fetch failure       | Retryable | Network error, timeout, or HTTP error status                           |
| Integrity failure   | Fatal     | Hash or signature verification failed                                  |

### Required Behavior (MUST)

Implementations MUST:

1. **Reject parse errors**: Malformed ORIs must not be silently ignored
2. **Fail on undefined variables**: Expanding `${UNDEFINED}` when the variable is not set is an error
3. **Fail on integrity mismatch**: If `|=hash` or `|=sig` is specified and verification fails, the resource MUST be rejected
4. **Report errors with context**: Error messages must include the line number and ORI that caused the failure

### Recommended Behavior (SHOULD)

Implementations SHOULD:

1. **Warn on unknown schemes**: Log a warning but allow the ORI to be passed through or skipped
2. **Ignore unknown options**: Unknown options should be silently ignored to allow forward compatibility
3. **Warn on unsupported features**: If a feature like HTTP glob is not supported, warn and skip rather than fail
4. **Provide dry-run mode**: Allow users to validate ORI files without executing fetches

### Lenient vs Strict Mode

Implementations MAY offer configurable strictness:

| Mode    | Unknown Option | Unknown Scheme | Parse Warning |
| ------- | -------------- | -------------- | ------------- |
| Strict  | Error          | Error          | Error         |
| Normal  | Ignore         | Warning        | Warning       |
| Lenient | Ignore         | Ignore         | Ignore        |

The default SHOULD be Normal mode.

---

## Theoretical Use Cases

_These examples illustrate potential applications of ORI._

### Package Mirror Sync

```oxide
[GCC Releases]
http://mirror.kernel.org/gnu/gcc/|=glob+gcc-*|=glob_ft+tar.xz|=extract+tar
```

### Multi-Site Web Scraping

```oxide
[Documentation]
https://docs.python.org/3/|=glob+library/**/*.html
https://docs.rust-lang.org/|=glob+std/**/*.html
```

### LLM-Powered Research

```oxide
[Research: Transformers]
llm.search:attention mechanisms in transformers|=depth+deep|=max_sources+20
llm.arxiv://1706.03762|=summarize|=extract+methods+results
llm.http://jalammar.github.io/illustrated-transformer/|=prompt+extract key diagrams
```

### Authenticated Data Pipeline

```oxide
[Private APIs]
http://api.internal.com/data|=api_key+${INTERNAL_API_KEY}|=format+json
http://api.partner.com/feed|=auth+user+${PARTNER_PASSWORD}|=retry+5
```

### Archive Processing

```oxide
[Linux Kernel Sources]
http://kernel.org/pub/linux/kernel/v6.x/|=glob+linux-6.*.tar.xz|=extract+tar|=glob+**/*.{c,h}
```

### Multi-Protocol Batch

```oxide
[Backup Sources]
file:///local/configs/**/*.{conf,yaml}
ftp://backup.example.com/daily/|=glob+2024-01-*|=glob_ft+tar.gz|=extract+tar
s3://backups/|=glob+database-*|=glob_ft+sql.gz|=extract+gzip
```

### Reproducible ML Dataset

```oxide
# dataset.oxide - Reproducible ML training data manifest

[Raw Data]
# Public datasets
https://data.gov/machine-learning/train.csv|=hash+sha256+abc123
https://kaggle.com/datasets/sample/test.csv|=hash+sha256+def456

# Private data with auth
https://internal.company.com/data/|=glob+2024-*/*.parquet|=api_key+${DATA_API_KEY}

[Preprocessing]
# Download and extract augmentation data
http://augmentation-data.org/images.tar.gz|=extract+tar|=glob+**/*.jpg|=glob_ft+jpg+jpeg

[Model Weights]
# Pretrained models with fallback mirrors
https://cdn.huggingface.co/models/bert-base.tar.gz|=extract+tar|=retry+3
https://mirror.tensorflow.org/models/bert-base.tar.gz|=extract+tar|=retry+3
```

### Software Deployment Pipeline

```oxide
# deploy.oxide - Infrastructure as ORI

[Build Artifacts]
# Download latest release
https://github.com/myorg/myapp/releases/latest/|=glob+myapp-*.tar.gz|=extract+tar

[Dependencies]
# Package manager repos with glob filtering
http://mirror.centos.org/centos/8/BaseOS/x86_64/os/Packages/|=glob+python3*|=glob_ft+rpm
http://mirror.centos.org/centos/8/AppStream/x86_64/os/Packages/|=glob+postgres*|=glob_ft+rpm

[Configuration]
# Pull configs from secret manager
vault://prod/app-config|=format+yaml
vault://prod/database-creds|=format+env

[Deployment]
# Deploy via API with credentials
https://k8s.company.com/api/v1/deployments|=api_key+${K8S_TOKEN}|=method+POST|=body@build/manifest.yaml
```

### Academic Research Aggregation

```oxide
# research.oxide - Multi-source research collection

[Papers: Transformers]
# ArXiv with LLM summarization
llm.arxiv://1706.03762|=summarize|=extract+methods+results+discussion
llm.arxiv://2001.08361|=summarize|=extract+methods+results+discussion
llm.arxiv://2005.14165|=summarize|=extract+methods+results+discussion

[Web Resources]
# Blog posts with content extraction
llm.http://jalammar.github.io/illustrated-transformer/|=prompt+extract key concepts and diagrams
llm.http://nlp.seas.harvard.edu/annotated-transformer/|=prompt+summarize implementation details

[Code Repositories]
# GitHub analysis
llm.github://huggingface/transformers|=glob+src/**/*.py|=prompt+identify core attention implementations
llm.github://google-research/bert|=glob+**/*.py|=prompt+compare with huggingface implementation

[Literature Review]
# Automated deep search
llm.search.exhaustive:"""
Comparative analysis of attention mechanisms
in transformer architectures, focusing on
computational efficiency and performance
across different tasks
"""|=max_sources+100|=depth+5|=format+markdown
```

### Media Archive Backup

```oxide
# backup.oxide - Comprehensive backup manifest

[Photos]
# Local photos with year-based organization
file:///home/user/Photos/|=glob+{2020,2021,2022,2023,2024}/**/*.{jpg,jpeg,png,heic}

[Videos]
# Large video files with size filtering
file:///home/user/Videos/|=glob+**/*.{mp4,mov,avi}|=min_size+10MB

[Cloud Sync]
# S3 buckets with pattern matching
s3://my-bucket/documents/|=glob+**/*.{pdf,docx,xlsx}|=api_key+${AWS_ACCESS_KEY}+${AWS_SECRET_KEY}

# Dropbox selective sync
dropbox://Camera Uploads/|=glob+2024-*/*.jpg|=oauth_token+${DROPBOX_TOKEN}

[External Drives]
# Network attached storage
smb://nas.local/backup/|=glob+**/*.tar.gz|=auth+user+${NAS_PASSWORD}

# External USB drives (when mounted)
file:///media/usb-backup/|=glob+incremental-*.tar.gz|=if+exists+retry+3
```

### Package Mirror Synchronization

```oxide
# mirror.oxide - Linux package mirror sync

[CentOS 8 Base]
http://mirror.centos.org/centos/8/BaseOS/x86_64/os/Packages/|=glob+*|=glob_ft+rpm|=retry+5|=retry_delay+10s

[CentOS 8 AppStream]
http://mirror.centos.org/centos/8/AppStream/x86_64/os/Packages/|=glob+*|=glob_ft+rpm|=retry+5|=retry_delay+10s

[Debian Packages]
http://deb.debian.org/debian/pool/main/|=glob+**/*.deb|=retry+5

[PyPI Mirror]
# Python packages with hash verification
https://pypi.org/simple/|=glob+*/|=format+json|=extract+downloads|=hash+sha256+verify

[NPM Registry]
# JavaScript packages
https://registry.npmjs.org/|=glob+*/-/*.tgz|=cache+ttl+3600

[Container Images]
# Docker registry with multiple architectures
docker://docker.io/library/|=glob+ubuntu:*|=arch+amd64+arm64
docker://docker.io/library/|=glob+python:3.*|=arch+amd64+arm64
```

### Documentation Aggregation

```oxide
# docs.oxide - Technical documentation collection

[Python Docs]
https://docs.python.org/3/|=glob+library/**/*.html|=glob_ft+html
https://docs.python.org/3/|=glob+reference/**/*.html|=glob_ft+html

[API References]
# OpenAPI specs with conversion
https://api.example.com/openapi.json|=format+openapi|=transform+jq+'.paths'
https://api.partner.com/swagger.yaml|=format+swagger|=transform+jq+'.definitions'

[Man Pages]
# Unix documentation
http://man7.org/linux/man-pages/|=glob+man*/**/*.html|=extract+text

[Internal Wiki]
# Confluence export with auth
https://wiki.company.com/rest/api/content/|=api_key+${CONFLUENCE_TOKEN}|=glob+*|=format+markdown

[Video Tutorials]
# YouTube playlist with transcription
llm.youtube://playlist?list=PLxxx|=stream|=summarize|=extract+key_points
```

---

## Implementation Checklist

For implementers building ORI support:

### Core Features (MUST)

- [ ] Parse `SCHEME://TARGET` URIs
- [ ] Parse `|=option` syntax
- [ ] Support boolean flags: `|=flag`
- [ ] Support key-value pairs: `|=key+value`
- [ ] Support value lists: `|=key+v1+v2+v3`
- [ ] Handle line continuation with `\`
- [ ] Support comments starting with `#`
- [ ] Maintain URI backward compatibility

### Common Conventional Options (Non-Normative)

- [ ] `|=timeout+DURATION` - Request timeout
- [ ] `|=retry+N` - Retry attempts
- [ ] `|=retry_delay+DURATION` - Retry delay
- [ ] `|=retry_backoff+N` - Backoff multiplier
- [ ] `|=format+TYPE` - Output format
- [ ] Option inheritance in sections
- [ ] Integrity checking: `|=hash+algo+value`, `|=sig+type+uri`

### Extended Features (Non-Normative)

- [ ] Compound schemes: `prefix.base://target`
- [ ] Suffix macro: `|=suffix+path`
- [ ] Multiline targets: `scheme:"""..."""`
- [ ] Section headers: `[Section Name]`
- [ ] Environment variables: `${ENV_VAR}` expansion
- [ ] Glob patterns: `|=glob+pattern`
- [ ] File type filtering: `|=glob_ft+ext1+ext2`
- [ ] Archive extraction: `|=extract+format`
- [ ] API authentication: `|=api_key+key`
- [ ] Variable substitution: `|=var+name+value`
- [ ] Conditional options: `|=if+condition+option`
- [ ] Streaming: `|=stream`
- [ ] Caching: `|=cache+ttl+seconds`
- [ ] Transforms: `|=transform+type+expr`

### Security (Strongly suggested where applicable)

- [ ] Validate and sanitize all option values
- [ ] Restrict file:// glob to allowed directories
- [ ] Implement path traversal protection
- [ ] Support credential masking in logs
- [ ] Provide warnings for inline credentials
- [ ] Implement rate limiting for expensive operations

### Quality (Obviously optional but reccomended)

- [ ] Comprehensive error messages
- [ ] Progress reporting for batch operations
- [ ] Caching of fetched resources
- [ ] Parallel fetching support
- [ ] Dry-run mode for testing
- [ ] Verbose/debug logging

---

## Contributing

ORI is an open specification. Contributions welcome:

1. **Syntax proposals**: Open an issue with use cases
2. **Implementation**: Build ORI support in your favorite tool
3. **Documentation**: Improve examples and clarity
4. **Testing**: Report edge cases and ambiguities

Repository: `https://github.com/bonzupii/ori-spec`

---

## License

**CC-BY-SA-4.0** (Creative Commons Attribution-ShareAlike 4.0 International)

Copyright © 2026 Bonzupii

You are free to:

- **Share**: Copy and redistribute this specification in any medium or format
- **Adapt**: Remix, transform, and build upon this specification for any purpose, including commercial

Under the following terms:

- **Attribution**: You must give appropriate credit, provide a link to the license, and indicate if changes were made
- **ShareAlike**: If you remix, transform, or build upon this specification, you must distribute your contributions under the same license

**Implementations are not derivatives.** Software that implements ORI (parsers, fetchers, tools) is not considered a derivative work of this specification and may be licensed under any terms.

Full license text: <https://creativecommons.org/licenses/by-sa/4.0/legalcode>

---

## Acknowledgments

ORI emerged accidentally while building OxideLM, a prototype knowledge graph system that may or may not ever come to fruition. The problem was simple: URIs identify resources, but not how to fetch, process, or transform them. Rather than scattering that configuration across scripts and config files, it made sense to keep it with the identifier itself.

This specification documents that solution. It may be useful for other applications.

If nothing else comes of OxideLM, at least this did.

---

## References

- **RFC 3986**: Uniform Resource Identifier (URI): Generic Syntax
- **RFC 6570**: URI Template
- **IEEE Std 1003.1**: POSIX (glob patterns)
- **OWASP**: Security guidelines for credential handling

---

**End of Specification**
