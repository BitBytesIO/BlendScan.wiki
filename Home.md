Welcome to the BlendScan wiki!
# BlendScan Wiki - Comprehensive Documentation

## Table of Contents

- [Overview](#overview)
- [Installation Guide](#installation-guide)
- [Security Architecture](#security-architecture)
- [Threat Detection System](#threat-detection-system)
- [User Interface Guide](#user-interface-guide)
- [Security Rules Reference](#security-rules-reference)
- [Technical Implementation](#technical-implementation)
- [Configuration Options](#configuration-options)
- [Troubleshooting](#troubleshooting)
- [Development Guide](#development-guide)
- [Security Best Practices](#security-best-practices)
- [FAQ](#faq)

## Overview

BlendScan is a comprehensive security addon for Blender designed to protect users from malicious `.blend` files and embedded Python scripts. The addon provides real-time threat detection, automated protection mechanisms, and detailed security analysis.

### Key Components

1. **Security Analyzer** (`analyzer.py`) - Core threat detection engine
2. **Security Interface** (`__init__.py`) - User interface and protection mechanisms
3. **Rule Engine** - Pattern-based threat detection system
4. **Monitoring System** - Real-time script surveillance
5. **Protection Layer** - Auto-run blocking and secure execution

### Threat Landscape

Malicious Blender files can contain:
- **Embedded Python Scripts** - Hidden in text blocks, custom properties, drivers
- **Auto-executing Code** - Runs automatically when file opens
- **Obfuscated Payloads** - Base64/hex encoded malicious content
- **System Commands** - Direct OS access for data theft or destruction
- **Network Communications** - Data exfiltration or C&C communication

## Installation Guide

### Prerequisites

- **Blender 4.4.3+** (tested versions)
- **Python 3.10+** (included with Blender)
- **Operating Systems**: Windows 10/11, macOS 10.15+, Linux (Ubuntu 20.04+)

### Installation Methods

#### Method 1: Standard Addon Installation

1. **Download Release**
   ```bash
   # Clone the repository
   git clone https://gitlab.com/kents00/blendscan.git
   # Or download ZIP from GitLab releases
   ```

2. **Install in Blender**
   - Open Blender
   - Go to `Edit > Preferences > Add-ons`
   - Click `Install...`
   - Select BlendScan ZIP file
   - Enable "Security: BlendScan"

3. **Verify Installation**
   - Check Text Editor > Properties > BlendScan tab
   - Console should show: "BlendScan addon registered"

#### Method 2: Development Installation

```bash
# Clone repository
git clone https://gitlab.com/kents00/blendscan.git
cd blendscan

# Linux/Mac - Symlink to Blender addons
ln -s $(pwd) ~/.config/blender/4.4/scripts/addons/blendscan

# Windows - Copy to Blender directory
# %APPDATA%\Blender Foundation\Blender\4.4\scripts\addons\blendscan
```

#### Method 3: Portable Installation

```bash
# For portable Blender installations
cp -r blendscan/ /path/to/blender/4.4/scripts/addons/
```

### Post-Installation Setup

1. **Auto-Run Disabled** - BlendScan automatically disables "Auto Run Python Scripts"
2. **Keymap Override** - Ctrl+P now uses secure script execution
3. **Monitoring Active** - Real-time script monitoring starts immediately
4. **Initial Scan** - Automatic security check of current file

## Security Architecture

### Protection Layers

#### Layer 1: Auto-Run Prevention
```python
# Automatically disabled on addon registration
bpy.context.preferences.filepaths.use_scripts_auto_execute = False
```

**Features:**
- Immediate disabling of auto-execution
- Warning when manually re-enabled
- Persistent protection across sessions

#### Layer 2: Script Execution Control
```python
# Ctrl+P override for secure execution
class SECURITY_OT_SecureRunScript(bpy.types.Operator):
    def execute(self, context):
        # 1. Analyze script before execution
        # 2. Block high-risk scripts
        # 3. Show security warnings
        # 4. Execute only safe scripts
```

**Features:**
- Pre-execution security analysis
- Risk-based blocking (CRITICAL/HIGH blocked)
- User warnings for MEDIUM risk
- Bypass option for advanced users

#### Layer 3: Real-time Monitoring
```python
def continuous_monitoring():
    # Monitor text blocks every 2 seconds
    # Detect new/modified scripts
    # Immediate analysis of changes
    # Auto-threat detection
```

**Features:**
- 2-second monitoring intervals
- Hash-based change detection
- Immediate threat analysis
- Background protection

#### Layer 4: File Load Protection
```python
@persistent
def security_check_on_load(dummy):
    # Analyze entire file on load
    # Check all embedded scripts
    # Show threat warnings
    # Emergency shutdown if critical
```

**Features:**
- Comprehensive file analysis
- Multi-source script detection
- 10-second countdown warnings
- Automatic Blender closure for critical threats

### Threat Detection Engine

#### Pattern-Based Detection
BlendScan uses 50+ security rules across categories:

1. **Critical Threats**
   - Base64/Hex decoding
   - System command execution
   - Dynamic code execution
   - Network communications

2. **High Threats**
   - File system manipulation
   - Credential harvesting
   - Registry access
   - Memory manipulation

3. **Medium Threats**
   - Obfuscation patterns
   - Timer operations
   - Process manipulation
   - Addon installations

4. **Blender-Specific**
   - Driver namespace manipulation
   - Event handler registration
   - Custom property scripts
   - Node script injection

#### AST Analysis
```python
def _analyze_ast_enhanced(self, tree: ast.AST):
    # Parse Python syntax tree
    # Detect function calls
    # Analyze imports
    # Check string literals
    # Calculate complexity
```

## Threat Detection System

### Detection Sources

#### 1. Text Blocks
```python
# Standard text blocks in Blender
for text in bpy.data.texts:
    content = text.as_string()
    if self._is_python_script(content):
        # Analyze for threats
```

**Detection Methods:**
- Python syntax analysis
- Pattern matching
- Import analysis
- String literal examination

#### 2. Embedded Scripts
```python
# Base64 encoded scripts
base64_pattern = r'[A-Za-z0-9+/]{40,}={0,2}'
decoded = base64.b64decode(match).decode('utf-8')

# Hex encoded scripts
hex_pattern = r'[0-9a-fA-F]{80,}'
decoded = bytes.fromhex(match).decode('utf-8')
```

**Supported Encodings:**
- Base64 standard/URL-safe
- Hexadecimal strings
- Unicode escape sequences
- Character manipulation (chr/ord)

#### 3. Node Scripts
```python
# Geometry nodes with script nodes
for node_group in bpy.data.node_groups:
    for node in node_group.nodes:
        if hasattr(node, 'script'):
            # Analyze node script content
```

**Node Types:**
- Geometry nodes with Python scripts
- Shader nodes with expressions
- Node input properties
- Custom node implementations

#### 4. Driver Expressions
```python
# Animation drivers with code
for obj in bpy.data.objects:
    if obj.animation_data and obj.animation_data.drivers:
        for driver in obj.animation_data.drivers:
            expr = driver.driver.expression
            # Analyze driver expression
```

**Driver Checks:**
- Mathematical expressions
- Python function calls
- Variable manipulation
- Namespace access

#### 5. Custom Properties
```python
# Properties on objects, bones, materials
def check_custom_props(item):
    for key in item.keys():
        if key.startswith('_'):  # Custom property
            value = str(item[key])
            # Check for embedded scripts
```

**Property Locations:**
- Object properties
- Bone properties
- Material properties
- Scene properties
- Mesh data properties

#### 6. Event Handlers
```python
# Registered event handlers
handler_types = [
    ('load_post', bpy.app.handlers.load_post),
    ('save_pre', bpy.app.handlers.save_pre),
    ('frame_change', bpy.app.handlers.frame_change_post),
    ('render_pre', bpy.app.handlers.render_pre)
]
```

**Handler Analysis:**
- Function source inspection
- Registration pattern detection
- Persistence mechanism identification
- Auto-execution vectors

### Risk Assessment System

#### Risk Levels

**CRITICAL** - Immediate threat, blocks execution
```
- Base64/hex decoding with large payloads
- System command execution (os.system, subprocess)
- Dynamic code execution (eval, exec, compile)
- Code object creation (marshal.loads, pickle.loads)
```

**HIGH** - Serious threat, warns user
```
- Network communications (requests, urllib, socket)
- File system manipulation (file deletion, directory ops)
- Credential harvesting (getpass, keyring access)
- Registry manipulation (winreg operations)
- Memory manipulation (ctypes, mmap)
```

**MEDIUM** - Potential threat, logs warning
```
- Large encoded strings
- Timer/sleep operations
- Process manipulation
- Addon registration
- Obfuscation patterns
```

**LOW** - Minor concern, informational
```
- Basic string operations
- Standard Blender API usage
- Simple mathematical expressions
- Basic file operations
```

#### Scoring Algorithm
```python
def _calculate_overall_risk(self, results):
    risk_factors = []

    # Auto-run setting
    if results['auto_run_status']['enabled']:
        risk_factors.append('HIGH')

    # Script analysis
    for script in results['embedded_scripts']:
        risk_factors.append(script['risk_level'])

    # Driver analysis
    for driver in results['drivers_analysis']:
        risk_factors.append(driver['risk_level'])

    # Return highest risk level
    return max(risk_factors, default='LOW')
```

## User Interface Guide

### Text Editor Panel

#### Location
- Open **Text Editor** workspace
- Navigate to **Properties Panel** (N key)
- Find **BlendScan** tab

#### Panel Sections

**Auto-Run Status**
```
┌─ Auto-Run Status ────────────────┐
│ ✓ Auto-Run Scripts: DISABLED     │
│ Safe - Scripts require manual    │
│ execution                        │
│ [Disable Auto-Run (Recommended)] │
└──────────────────────────────────┘
```

**Current Script Analysis**
```
┌─ Script: script.py ──────────────┐
│ [Analyze Script]                 │
│ [Run Script (Secure)]            │
│ [Run Script (Unsecured)] ⚠️      │
│ [Bypass All Security] ❌         │
│                                  │
│ ℹ️ Ctrl+P now uses secure exec   │
└──────────────────────────────────┘
```

**Global Security Controls**
```
┌─ Global Security ────────────────┐
│ [Scan All Scripts]               │
│ ✓ Monitoring Active              │
└──────────────────────────────────┘
```

### Button Functions

#### Analyze Script
- **Function**: Analyzes current text block for security issues
- **Output**: Console report with detailed findings
- **Usage**: Click to scan without executing

**Example Output:**
```
=== Security Analysis: malicious.py ===
Risk Level: CRITICAL
Issues Found: 3
  Line 15: Base64 Decoding (CRITICAL)
    Malicious payload detected in base64 string
    Code: decoded = base64.b64decode(payload)
  Line 23: System Command Execution (CRITICAL)
    Direct system command execution detected
    Code: os.system(f"rm -rf {user_home}")
```

#### Run Script (Secure)
- **Function**: Executes script with security analysis
- **Behavior**:
  - CRITICAL/HIGH: Blocks execution, shows warning
  - MEDIUM: Shows warning, allows execution
  - LOW: Executes normally
- **Override**: Replaces default Ctrl+P behavior

#### Run Script (Unsecured)
- **Function**: Original Blender script execution
- **Warning**: No security checks performed
- **Use Case**: When security analysis interferes with legitimate scripts

#### Bypass All Security
- **Function**: Emergency bypass for advanced users
- **Requirements**: Must confirm understanding of risks
- **Warning Dialog**: Explains potential consequences

**Bypass Dialog:**
```
┌─ SECURITY BYPASS WARNING ────────┐
│ ⚠️ You are about to run a script  │
│ that contains potentially         │
│ malicious code!                   │
│                                   │
│ This could:                       │
│ • Damage your system              │
│ • Steal your data                 │
│ • Install malware                 │
│ • Delete files                    │
│                                   │
│ ☐ I understand the risks          │
│ [Cancel] [Execute Anyway]         │
└───────────────────────────────────┘
```

#### Scan All Scripts
- **Function**: Comprehensive file analysis
- **Scope**: All scripts in current blend file
- **Output**: Detailed console report

#### Toggle Auto-Run
- **Function**: Enable/disable auto-run setting
- **Warning**: Shows security risk when enabling
- **Recommendation**: Keep disabled for security

### Security Dialogs

#### Threat Warning Dialog
```
┌─ SECURITY THREAT DETECTED ───────┐
│ ⚠️ Blender will close in 10 sec   │
│                                   │
│ Risk Level: CRITICAL              │
│                                   │
│ • Malicious Scripts Found:        │
│   - script.py                     │
│     - Base64 Decoding             │
│     - System Command Execution    │
│                                   │
│ Security Recommendations:         │
│ • Remove suspicious scripts       │
│ • Only open trusted files         │
│ • Scan with antivirus             │
│                                   │
│ This file contains potentially    │
│ malicious code! Blender will      │
│ close automatically for your      │
│ protection.                       │
│                                   │
│ Click OK to close immediately     │
└───────────────────────────────────┘
```

**Countdown Behavior:**
- 10-second automatic countdown
- Updates every second
- Automatic Blender closure at zero
- OK button for immediate closure

### Console Output

#### Startup Messages
```
BlendScan addon registered - running initial security check...
BlendScan: Auto Run Python Scripts has been DISABLED for security
BlendScan: Keymap override added for Ctrl+P
BlendScan: Continuous monitoring started
Security analysis complete - no threats detected
```

#### Script Analysis Messages
```
BlendScan: Analyzing script 'test.py' before execution...
BlendScan: Script 'test.py' passed security check - executing...
BlendScan: Script execution completed: test.py
```

#### Threat Detection Messages
```
BLOCKING SCRIPT EXECUTION: malicious.py
Risk Level: CRITICAL
Security Issues:
  - Line 15: Base64 Decoding (CRITICAL): Malicious payload detected
    Code: decoded = base64.b64decode(suspicious_string)
  - Line 23: System Command Execution (CRITICAL): Direct OS access
    Code: os.system("rm -rf /")
```

#### Monitoring Messages
```
Text changes detected - security analysis triggered
CRITICAL THREAT DETECTED in text block: new_script.py
Risk Level: CRITICAL
BlendScan: Continuous monitoring active
```

## Security Rules Reference

### Critical Risk Patterns

#### Base64 Obfuscation
```python
BlenderSecurityRule(
    "Base64 Decoding",
    r"base64\.(?:b64decode|decode|decodebytes|standard_b64decode|urlsafe_b64decode)\s*\(",
    "CRITICAL",
    "Base64 decoding detected - strong indicator of malicious intent",
    "OBFUSCATION"
)
```

**Detected Patterns:**
- `base64.b64decode()`
- `base64.decode()`
- `base64.decodebytes()`
- `base64.standard_b64decode()`
- `base64.urlsafe_b64decode()`

**Why Critical:**
- Malware often uses base64 to hide payloads
- Legitimate scripts rarely need base64 decoding
- Common obfuscation technique

#### System Command Execution
```python
BlenderSecurityRule(
    "System Command Execution",
    r"(?:os\.system|subprocess\.(?:call|run|Popen|check_output|check_call))\s*\(",
    "CRITICAL",
    "System command execution - can run external programs",
    "SYSTEM"
)
```

**Detected Patterns:**
- `os.system()`
- `subprocess.call()`
- `subprocess.run()`
- `subprocess.Popen()`
- `subprocess.check_output()`

**Risks:**
- Direct system access
- Can execute any command
- File system manipulation
- Network operations

#### Dynamic Code Execution
```python
BlenderSecurityRule(
    "Dynamic Code Execution",
    r"(?:eval|exec|compile)\s*\(",
    "CRITICAL",
    "Dynamic code execution - can run arbitrary malicious code",
    "EXECUTION"
)
```

**Detected Functions:**
- `eval()` - Evaluates string as expression
- `exec()` - Executes string as code
- `compile()` - Compiles string to code object

**Attack Vectors:**
- Code injection
- Runtime payload execution
- Obfuscated malware

### High Risk Patterns

#### Network Communications
```python
BlenderSecurityRule(
    "HTTP Requests",
    r"(?:requests\.(?:get|post|put|delete|head|options)|urllib\.(?:request|urlopen))",
    "HIGH",
    "HTTP requests detected - potential data exfiltration",
    "NETWORK"
)
```

**Common Libraries:**
- `requests` - HTTP library
- `urllib` - URL handling
- `socket` - Low-level networking
- `ftplib` - FTP protocol
- `smtplib` - Email sending

**Threats:**
- Data exfiltration
- C&C communication
- Remote payload download
- Information gathering

#### File System Operations
```python
BlenderSecurityRule(
    "File Deletion",
    r"(?:os\.(?:remove|unlink|rmdir|removedirs)|shutil\.(?:rmtree|move))\s*\(",
    "HIGH",
    "File deletion operations - can destroy data",
    "FILESYSTEM"
)
```

**Dangerous Operations:**
- File deletion (`os.remove()`)
- Directory removal (`shutil.rmtree()`)
- File moving (`shutil.move()`)
- Bulk operations (`os.removedirs()`)

### Medium Risk Patterns

#### Obfuscation Techniques
```python
BlenderSecurityRule(
    "Large Hexadecimal String",
    r"['\"][0-9a-fA-F]{100,}['\"]",
    "MEDIUM",
    "Large hexadecimal string - possible encoded payload",
    "OBFUSCATION"
)
```

**Detection Targets:**
- Large hex strings (100+ chars)
- Unicode escape sequences
- Character manipulation functions
- String concatenation chains

#### Timer Operations
```python
BlenderSecurityRule(
    "Sleep Operations",
    r"time\.sleep\s*\(",
    "LOW",
    "Sleep operations - possible evasion technique",
    "EVASION"
)
```

**Evasion Techniques:**
- Delayed execution
- Analysis avoidance
- Timing-based attacks
- Sandbox detection

### Blender-Specific Rules

#### Driver Manipulation
```python
BlenderSecurityRule(
    "Driver Namespace Manipulation",
    r"bpy\.app\.driver_namespace",
    "HIGH",
    "Driver namespace manipulation - scripts can hide in drivers",
    "BLENDER"
)
```

**Blender Threats:**
- Driver expression injection
- Namespace pollution
- Persistent script execution
- Hidden malware

#### Event Handler Registration
```python
BlenderSecurityRule(
    "Event Handler Registration",
    r"bpy\.app\.handlers\.(?:load_post|load_pre|save_post|save_pre|frame_change)\.append",
    "HIGH",
    "Event handler registration - persistent script execution",
    "BLENDER"
)
```

**Handler Types:**
- `load_post` - After file load
- `save_pre` - Before file save
- `frame_change` - Every frame
- `render_pre` - Before rendering

**Persistence Risks:**
- Auto-execution on events
- Difficult to detect
- Survives file operations
- Cross-file infection

## Technical Implementation

### Core Architecture

#### BlenderSecurityAnalyzer Class
```python
class BlenderSecurityAnalyzer:
    def __init__(self):
        self.security_rules = self._load_blender_security_rules()
        self.suspicious_imports = {...}
        self.obfuscation_indicators = [...]

    def analyze_blend_file_security(self, context) -> Dict:
        # Main analysis entry point
        # Returns comprehensive security report
```

**Key Methods:**
- `analyze_script()` - Single script analysis
- `_detect_and_analyze_all_scripts()` - Multi-source detection
- `_analyze_ast_enhanced()` - AST-based analysis
- `_calculate_overall_risk()` - Risk assessment

#### Security Rule Engine
```python
class BlenderSecurityRule:
    def __init__(self, name, pattern, severity, description, category):
        self.name = name
        self.pattern = re.compile(pattern, re.IGNORECASE | re.MULTILINE)
        self.severity = severity  # 'LOW', 'MEDIUM', 'HIGH', 'CRITICAL'
        self.description = description
        self.category = category
```

**Rule Categories:**
- `OBFUSCATION` - Code hiding techniques
- `SYSTEM` - OS-level operations
- `NETWORK` - Network communications
- `EXECUTION` - Dynamic code execution
- `FILESYSTEM` - File operations
- `BLENDER` - Blender-specific threats

#### Text Monitoring System
```python
class TextMonitor:
    def __init__(self):
        self.known_texts = {}  # Hash tracking

    def check_for_changes(self):
        # Compare current texts with known hashes
        # Detect new/modified scripts
        # Trigger immediate analysis
```

**Monitoring Features:**
- SHA256 hash tracking
- 2-second update intervals
- Immediate threat analysis
- Background operation

### Analysis Pipeline

#### 1. Pattern Matching
```python
def analyze_script(self, script_content, filename):
    lines = script_content.split('\n')
    for i, line in enumerate(lines, 1):
        for rule in self.security_rules:
            matches = rule.pattern.findall(line)
            if matches:
                # Record security issue
```

#### 2. AST Analysis
```python
def _analyze_ast_enhanced(self, tree):
    for node in ast.walk(tree):
        if isinstance(node, ast.Import):
            # Track imports
        elif isinstance(node, ast.Call):
            # Track function calls
        elif isinstance(node, ast.Str):
            # Analyze string literals
```

#### 3. Risk Calculation
```python
def _calculate_overall_risk(self, results):
    risk_factors = []

    # Collect all risk levels
    for script in results['embedded_scripts']:
        risk_factors.append(script['risk_level'])

    # Return highest risk
    if 'CRITICAL' in risk_factors:
        return 'CRITICAL'
    # ... etc
```

### Protection Mechanisms

#### Auto-Run Prevention
```python
def disable_auto_run_scripts():
    global original_auto_run_setting
    original_auto_run_setting = bpy.context.preferences.filepaths.use_scripts_auto_execute

    if original_auto_run_setting:
        bpy.context.preferences.filepaths.use_scripts_auto_execute = False
        print("BlendScan: Auto Run Python Scripts has been DISABLED")
```

#### Keymap Override
```python
class SecurityKeymapHelper:
    @staticmethod
    def add_keymap():
        wm = bpy.context.window_manager
        kc = wm.keyconfigs.addon
        km = kc.keymaps.get('Text')

        # Override Ctrl+P
        kmi = km.keymap_items.new(
            'security.secure_run_script',
            type='P',
            value='PRESS',
            ctrl=True
        )
```

#### Event Handlers
```python
@persistent
def security_check_on_load(dummy):
    # Triggered on file load
    bpy.app.timers.register(lambda: run_security_analysis(), first_interval=0.5)

@persistent
def security_check_on_save(dummy):
    # Triggered on file save
    bpy.app.timers.register(lambda: run_security_analysis(), first_interval=0.1)
```

### Data Structures

#### Analysis Results
```python
{
    'auto_run_status': {
        'enabled': bool,
        'risk_level': str,
        'recommendation': str
    },
    'embedded_scripts': [
        {
            'filename': str,
            'risk_level': str,
            'issues': [
                {
                    'type': str,
                    'severity': str,
                    'description': str,
                    'line': int,
                    'code': str
                }
            ],
            'location': str,
            'source_type': str
        }
    ],
    'drivers_analysis': [...],
    'custom_properties': [...],
    'overall_risk': str,
    'recommendations': [str]
}
```

#### Security Issue Structure
```python
{
    'type': 'Base64 Decoding',
    'severity': 'CRITICAL',
    'description': 'Base64 decoding detected - strong indicator of malicious intent',
    'category': 'OBFUSCATION',
    'line': 15,
    'code': 'decoded = base64.b64decode(payload)',
    'matches': ['b64decode']
}
```

## Configuration Options

### Addon Preferences

#### Auto-Run Control
```python
# Disable auto-run on addon enable
disable_auto_run_scripts()

# Toggle auto-run setting
class SECURITY_OT_ToggleAutoRun(bpy.types.Operator):
    def execute(self, context):
        current = context.preferences.filepaths.use_scripts_auto_execute
        context.preferences.filepaths.use_scripts_auto_execute = not current
```

#### Monitoring Intervals
```python
# Continuous monitoring every 2 seconds
bpy.app.timers.register(continuous_monitoring, first_interval=2.0)

# File load analysis delay
bpy.app.timers.register(lambda: run_security_analysis(), first_interval=0.5)
```

#### Security Thresholds
```python
# Risk levels that block execution
BLOCKING_RISK_LEVELS = ['HIGH', 'CRITICAL']

# Risk levels that show warnings
WARNING_RISK_LEVELS = ['MEDIUM', 'HIGH', 'CRITICAL']

# Countdown time for critical threats
THREAT_COUNTDOWN_SECONDS = 10
```

### Custom Security Rules

#### Adding New Rules
```python
# Add to _load_blender_security_rules()
BlenderSecurityRule(
    "Custom Malware Pattern",
    r"suspicious_function\s*\(",
    "HIGH",
    "Custom description of threat",
    "CUSTOM"
)
```

#### Rule Categories
- `OBFUSCATION` - Code hiding
- `SYSTEM` - OS operations
- `NETWORK` - Network activity
- `EXECUTION` - Code execution
- `FILESYSTEM` - File operations
- `BLENDER` - Blender-specific
- `CUSTOM` - User-defined

#### Regular Expression Patterns
```python
# Pattern examples
r"base64\.b64decode\s*\("  # Function call
r"['\"][0-9a-fA-F]{100,}['\"]"  # Hex strings
r"(?:eval|exec|compile)\s*\("  # Multiple functions
r"https?://[^\s'\"\)]+"  # URL patterns
```

### Monitoring Configuration

#### Text Block Monitoring
```python
def continuous_monitoring():
    # Check every 2 seconds
    # Monitor text changes
    # Immediate analysis
    return 2.0  # Next check interval
```

#### Event Handler Monitoring
```python
# Register handlers for file operations
bpy.app.handlers.load_post.append(security_check_on_load)
bpy.app.handlers.save_pre.append(security_check_on_save)
```

#### Performance Tuning
```python
# Adjust monitoring frequency
MONITORING_INTERVAL = 2.0  # seconds

# Limit analysis scope
MAX_SCRIPT_SIZE = 1000000  # bytes
MAX_ANALYSIS_TIME = 5.0    # seconds
```

## Troubleshooting

### Common Issues

#### Installation Problems

**Issue**: Addon not appearing in preferences
```
Solution:
1. Check Blender version (4.4.3+ required)
2. Verify file structure:
   blendscan/
   ├── __init__.py
   ├── analyzer.py
   └── README.md
3. Restart Blender after installation
```

**Issue**: Import errors on activation
```
Error: "ModuleNotFoundError: No module named 'analyzer'"
Solution:
1. Ensure analyzer.py is in same directory as __init__.py
2. Check file permissions (read access required)
3. Re-download addon if files corrupted
```

#### Runtime Issues

**Issue**: Ctrl+P not intercepted
```
Symptoms: Original script execution instead of secure execution
Solution:
1. Check keymap registration in console
2. Disable conflicting addons
3. Re-register addon:
   - Disable BlendScan
   - Restart Blender
   - Re-enable BlendScan
```

**Issue**: Monitoring not active
```
Symptoms: "Monitoring Inactive" in panel
Solution:
1. Check console for timer errors
2. Restart monitoring:
   - Go to BlendScan panel
   - Click "Start Monitoring"
3. If persistent, restart Blender
```

**Issue**: False positives blocking legitimate scripts
```
Symptoms: Safe scripts marked as CRITICAL
Solution:
1. Review specific security issues in console
2. Use "Run Script (Unsecured)" for known-safe scripts
3. Use "Bypass All Security" for temporary override
4. Report false positive for rule adjustment
```

#### Performance Issues

**Issue**: Blender freezing during analysis
```
Symptoms: UI unresponsive during security scans
Cause: Large scripts or complex analysis
Solution:
1. Reduce monitoring frequency
2. Exclude large non-script text blocks
3. Use manual analysis instead of continuous monitoring
```

**Issue**: Slow startup with large files
```
Symptoms: Long delay when opening .blend files
Cause: Comprehensive security analysis
Solution:
1. Disable auto-analysis on load
2. Use manual security checks
3. Split large files into smaller components
```

### Debug Information

#### Console Logging
```python
# Enable debug output
print(f"BlendScan: Analyzing {len(scripts)} scripts")
print(f"Risk assessment: {risk_level}")
print(f"Issues found: {len(issues)}")
```

#### Log File Location
```
# Blender console output
# Windows: Blender console window
# Mac/Linux: Terminal where Blender started
# Or: Help > Toggle System Console
```

#### Common Error Messages

**"Security check error: 'NoneType' object has no attribute 'texts'"**
```
Cause: Accessing bpy.data during restricted context
Solution: Error is handled automatically, monitoring resumes
```

**"Error showing security dialog: No module named 'security'"**
```
Cause: Operator registration issue
Solution: Restart Blender, re-enable addon
```

**"Continuous monitoring error: Timer not registered"**
```
Cause: Timer system conflict
Solution: Restart Blender, check for addon conflicts
```

### Advanced Troubleshooting

#### Manual Security Check
```python
# In Blender Python console
import bpy
from blendscan.analyzer import BlenderSecurityAnalyzer

analyzer = BlenderSecurityAnalyzer()
results = analyzer.analyze_blend_file_security(bpy.context)
print(results)
```

#### Keymap Debugging
```python
# Check keymap registration
wm = bpy.context.window_manager
kc = wm.keyconfigs.addon
km = kc.keymaps.get('Text')

for kmi in km.keymap_items:
    if kmi.type == 'P' and kmi.ctrl:
        print(f"Ctrl+P mapped to: {kmi.idname}")
```

#### Timer Status Check
```python
# Check if monitoring timer is registered
import bpy
from blendscan import continuous_monitoring

is_registered = bpy.app.timers.is_registered(continuous_monitoring)
print(f"Monitoring active: {is_registered}")
```

## Development Guide

### Setting Up Development Environment

#### Repository Setup
```bash
# Clone repository
git clone https://gitlab.com/kents00/blendscan.git
cd blendscan

# Create development branch
git checkout -b feature/new-security-rule

# Set up symbolic link for development
ln -s $(pwd) ~/.config/blender/4.4/scripts/addons/blendscan
```

#### Development Tools
```python
# Addon reload during development
import importlib
import blendscan
importlib.reload(blendscan)

# Quick script testing
from blendscan.analyzer import BlenderSecurityAnalyzer
analyzer = BlenderSecurityAnalyzer()
result = analyzer.analyze_script(test_script, "test.py")
```

### Adding Security Rules

#### Rule Development Process
1. **Identify Threat Pattern**
   - Research malware techniques
   - Analyze suspicious scripts
   - Document attack vectors

2. **Create Regular Expression**
   ```python
   # Pattern for new threat
   pattern = r"malicious_function\s*\("

   # Test pattern
   import re
   test_cases = [
       "malicious_function()",
       "malicious_function (args)",
       "obj.malicious_function()"
   ]

   regex = re.compile(pattern, re.IGNORECASE)
   for case in test_cases:
       print(f"{case}: {bool(regex.search(case))}")
   ```

3. **Add Rule to Analyzer**
   ```python
   # In _load_blender_security_rules()
   BlenderSecurityRule(
       "New Threat Type",
       r"malicious_function\s*\(",
       "HIGH",  # Severity level
       "Description of the threat and why it's dangerous",
       "CUSTOM"  # Category
   )
   ```

4. **Test Rule**
   ```python
   # Create test script
   test_script = """
   import malicious_module
   malicious_function()
   """

   # Analyze with new rule
   analyzer = BlenderSecurityAnalyzer()
   result = analyzer.analyze_script(test_script, "test.py")
   print(result['issues'])
   ```

#### Rule Categories and Severity Guidelines

**CRITICAL** - Immediate execution blocking
- Direct system access
- Code injection vectors
- Clear malicious intent
- No legitimate use cases

**HIGH** - Strong warning, potential blocking
- Network operations
- File system manipulation
- Credential access
- System modification

**MEDIUM** - Warning with analysis
- Obfuscation techniques
- Suspicious patterns
- Potential attack vectors
- Requires context

**LOW** - Informational logging
- Best practice violations
- Minor security concerns
- Educational warnings
- Style issues

### Code Architecture

#### Core Classes

**BlenderSecurityAnalyzer**
```python
class BlenderSecurityAnalyzer:
    def __init__(self):
        # Initialize rules and patterns

    def analyze_blend_file_security(self, context):
        # Main analysis entry point

    def analyze_script(self, content, filename):
        # Single script analysis

    def _detect_and_analyze_all_scripts(self, context):
        # Multi-source script detection
```

**BlenderSecurityRule**
```python
class BlenderSecurityRule:
    def __init__(self, name, pattern, severity, description, category):
        # Rule definition

    # Properties:
    # - name: Human-readable rule name
    # - pattern: Compiled regex pattern
    # - severity: Risk level (LOW/MEDIUM/HIGH/CRITICAL)
    # - description: Explanation of threat
    # - category: Threat classification
```

**TextMonitor**
```python
class TextMonitor:
    def __init__(self):
        # Initialize text tracking

    def check_for_changes(self):
        # Detect text modifications

    def analyze_single_text(self, text):
        # Immediate threat analysis
```

#### Operator Classes

**SECURITY_OT_SecureRunScript**
- Secure script execution with analysis
- Risk-based blocking
- User warnings and confirmations

**SECURITY_OT_CountdownWarning**
- Critical threat warning dialog
- 10-second countdown
- Emergency Blender closure

**SECURITY_OT_AnalyzeCurrentText**
- Manual script analysis
- Detailed console output
- Risk assessment reporting

### Testing Framework

#### Unit Tests
```python
import unittest
from blendscan.analyzer import BlenderSecurityAnalyzer

class TestSecurityRules(unittest.TestCase):
    def setUp(self):
        self.analyzer = BlenderSecurityAnalyzer()

    def test_base64_detection(self):
        malicious_script = """
        import base64
        payload = "suspicious_data"
        decoded = base64.b64decode(payload)
        """

        result = self.analyzer.analyze_script(malicious_script, "test.py")
        self.assertEqual(result['risk_level'], 'CRITICAL')
        self.assertTrue(any('Base64' in issue['type'] for issue in result['issues']))

    def test_legitimate_script(self):
        safe_script = """
        import bpy
        obj = bpy.context.active_object
        obj.location = (0, 0, 0)
        """

        result = self.analyzer.analyze_script(safe_script, "safe.py")
        self.assertEqual(result['risk_level'], 'LOW')
```

#### Integration Tests
```python
def test_full_blend_analysis():
    # Create test .blend file with scripts
    # Run full security analysis
    # Verify threat detection
    pass

def test_monitoring_system():
    # Add malicious script to text block
    # Verify monitoring detects change
    # Confirm threat analysis triggered
    pass
```

### Contributing Guidelines

#### Code Style
```python
# Follow PEP 8 style guidelines
# Use descriptive variable names
# Add docstrings to functions
# Comment complex logic

def analyze_script(self, script_content: str, filename: str = "unknown") -> Dict:
    """
    Analyze a script for security threats.

    Args:
        script_content: Python code to analyze
        filename: Name of script file for reporting

    Returns:
        Dictionary containing analysis results and threat assessment
    """
```

#### Documentation
- Update WIKI.md for new features
- Add docstrings to new functions
- Comment security rules with examples
- Document threat patterns

#### Testing Requirements
- Add unit tests for new rules
- Test false positive rates
- Verify legitimate script compatibility
- Performance impact assessment

#### Submission Process
1. Fork repository
2. Create feature branch
3. Implement changes with tests
4. Update documentation
5. Submit merge request
6. Address review feedback

## Security Best Practices

### For Users

#### File Handling
1. **Source Verification**
   - Only open .blend files from trusted sources
   - Verify file origin and authenticity
   - Use antivirus scanning before opening

2. **Blender Configuration**
   - Keep "Auto Run Python Scripts" disabled
   - Use BlendScan for all script execution
   - Regular security scans of opened files

3. **System Protection**
   - Use updated antivirus software
   - Run Blender in sandboxed environment for untrusted files
   - Regular system backups
   - Keep Blender updated to latest version

#### Workshop/Educational Use
1. **Classroom Safety**
   - Install BlendScan on all workstations
   - Disable auto-run on all installations
   - Monitor student script execution
   - Regular security awareness training

2. **File Sharing**
   - Scan shared files before distribution
   - Use version control for script tracking
   - Document script sources and purposes
   - Implement file sharing policies

### For Developers

#### Secure Coding
1. **Script Development**
   - Avoid unnecessary system calls
   - Use Blender API instead of OS operations
   - Clear documentation of external dependencies
   - Code review for security issues

2. **Addon Development**
   - Follow Blender addon guidelines
   - Minimal permission requirements
   - Secure update mechanisms
   - User consent for sensitive operations

#### Distribution
1. **Code Signing**
   - Sign addon packages
   - Verify distribution integrity
   - Use official Blender addon channels
   - Provide source code access

2. **Documentation**
   - Clear installation instructions
   - Security considerations section
   - Known limitation disclosure
   - Contact information for security reports

### For Organizations

#### Policy Implementation
1. **Security Policies**
   - Mandatory BlendScan installation
   - File source verification procedures
   - Incident response protocols
   - Regular security training

2. **Technical Controls**
   - Network monitoring for suspicious activity
   - Endpoint protection on workstations
   - Regular security assessments
   - Backup and recovery procedures

#### Compliance
1. **Industry Standards**
   - Follow industry security guidelines
   - Regular compliance audits
   - Documentation of security measures
   - Third-party security assessments

2. **Risk Management**
   - Security risk assessments
   - Threat modeling for workflows
   - Business continuity planning
   - Insurance considerations

## FAQ

### General Questions

**Q: What is BlendScan?**
A: BlendScan is a security addon for Blender that protects users from malicious .blend files and embedded Python scripts through real-time threat detection and automated protection mechanisms.

**Q: Why do I need BlendScan?**
A: Malicious .blend files can contain embedded Python scripts that execute automatically, potentially stealing data, installing malware, or damaging your system. BlendScan prevents this by analyzing scripts before execution.

**Q: Is BlendScan free?**
A: Yes, BlendScan is open source and free to use under the GNU General Public License v3.0.

### Installation Questions

**Q: Which Blender versions are supported?**
A: BlendScan requires Blender 4.4.3 or later. It's tested on the latest stable versions.

**Q: Can I use BlendScan with other security software?**
A: Yes, BlendScan is designed to work alongside antivirus software and other security tools. It provides Blender-specific protection that general security software cannot offer.

**Q: Does BlendScan slow down Blender?**
A: BlendScan has minimal performance impact. It runs monitoring checks every 2 seconds and only analyzes scripts when necessary. Most users won't notice any slowdown.

### Security Questions

**Q: Can BlendScan detect all malicious scripts?**
A: BlendScan uses advanced pattern recognition and AST analysis to detect most known threats, but no security tool can guarantee 100% protection. Always exercise caution with files from unknown sources.

**Q: What happens if BlendScan blocks a legitimate script?**
A: You can use the "Run Script (Unsecured)" button or "Bypass All Security" option for legitimate scripts that trigger false positives. Please report false positives to help improve detection.

**Q: Does BlendScan send data to external servers?**
A: No, BlendScan performs all analysis locally on your computer. No data is transmitted to external servers.

### Usage Questions

**Q: How do I know if BlendScan is working?**
A: Check the BlendScan panel in the Text Editor. You should see "Auto-Run Scripts: DISABLED" and "Monitoring Active". The console will also show startup messages.

**Q: Can I disable BlendScan temporarily?**
A: Yes, you can disable the addon in Preferences > Add-ons. However, this removes all protection, so only do this if absolutely necessary.

**Q: What should I do if I encounter a malicious file?**
A: If BlendScan detects a threat, don't open the file. Report the malicious file to appropriate authorities and scan your system with antivirus software if you suspect infection.

### Technical Questions

**Q: How does script analysis work?**
A: BlendScan uses multiple analysis methods: pattern matching with 50+ security rules, Python AST parsing, and Blender-specific threat detection. It checks text blocks, drivers, custom properties, and node scripts.

**Q: Can I add custom security rules?**
A: Yes, developers can add custom rules by modifying the `_load_blender_security_rules()` function in `analyzer.py`. Follow the development guide for details.

**Q: What programming knowledge is needed to use BlendScan?**
A: No programming knowledge is required for basic use. BlendScan works automatically once installed. Advanced features like custom rules require Python knowledge.

### Troubleshooting Questions

**Q: BlendScan isn't intercepting Ctrl+P. What's wrong?**
A: Check if other addons are conflicting with keymap registration. Try disabling other addons temporarily. If the issue persists, restart Blender and re-enable BlendScan.

**Q: I'm getting false positives on safe scripts. How can I fix this?**
A: Use the "Run Script (Unsecured)" button for known-safe scripts. For frequently used safe scripts, consider reporting false positives so rules can be improved.

**Q: The monitoring shows as "Inactive". How do I restart it?**
A: Click the "Start Monitoring" button in the BlendScan panel. If it doesn't work, restart Blender. Check the console for error messages.

### Advanced Questions

**Q: Can BlendScan protect against zero-day exploits?**
A: BlendScan can detect many attack patterns even in new malware, but protection against unknown zero-day exploits cannot be guaranteed. Use defense-in-depth strategies.

**Q: Is BlendScan suitable for enterprise use?**
A: Yes, BlendScan is suitable for organizations. Consider implementing additional security policies, regular training, and centralized monitoring for enterprise deployments.

**Q: How can I contribute to BlendScan development?**
A: Contributions are welcome! You can report bugs, suggest features, add security rules, or submit code improvements through the GitLab repository.

---

*This wiki is maintained by the BlendScan development team. For questions not covered here, please check the GitLab issues or start a discussion.*
