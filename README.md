# Mobile Application Security: Static Analysis, MobSF, and the OWASP Mobile Top 10

Mobile applications have become a major part of everyday digital infrastructure. Banking, communication, employee portals, authentication, shopping, and even healthcare services now routinely operate through Mobile apps.

From a security perspective, this makes Mobile applications extremely interesting targets.

A Mobile application is not simply a web page wrapped inside a phone interface. It has its own package structure, operating system permissions, local storage, application components, and runtime behaviour. These additional layers create an attack surface that differs considerably from traditional web application testing.

This article explores the fundamentals of Mobile application security, the general Mobile penetration testing methodology, static and dynamic analysis, and common vulnerabilities based on the **OWASP Mobile Top 10**.

We will also perform a practical static analysis of Android and iOS application packages using **MobSF — Mobile Security Framework**. 🔍

---

## Understanding Mobile Application Packages

Before looking for vulnerabilities, it is important to understand what a Mobile application actually contains.

When developers build a Mobile application, the final output is generally distributed as a package.

Common examples include:

* APK files for Android applications
* IPA files for iOS applications

These packages contain much more than the application executable.

A typical Mobile application package may contain:

* Compiled application code
* Configuration files
* Images and graphical assets
* Fonts
* Local databases
* String resources
* Embedded libraries
* Application metadata

For a security tester, obtaining the application package is often the starting point of an assessment.

Once the package is available, it can be unpacked and inspected without necessarily executing the application.

---

## Manifest and Configuration Files

One of the most valuable files inside a Mobile application package is its configuration or **manifest file**.

On Android, this is commonly:

```text
AndroidManifest.xml
```

On iOS, similar configuration information is stored in:

```text
Info.plist
```

These files describe how the application interacts with the operating system.

They may contain information such as:

* Application name and version
* Requested permissions
* Application components
* Exported components
* Security-related configuration flags
* Network behaviour

From a penetration testing perspective, configuration files are extremely valuable.

A single insecure flag or unnecessarily exposed component can significantly expand the attack surface.

---

## The Mobile Application Sandbox

Modern Mobile operating systems use a **sandbox model** to isolate applications.

Each application generally runs inside its own isolated environment. By default, one application should not be able to directly read another application's private files or interact with its internal processes.

The sandbox acts as an important security boundary.

However, applications can weaken this isolation through insecure configuration.

For example:

* Exporting sensitive components
* Writing data to shared storage
* Requesting excessive permissions
* Exposing data providers
* Using insecure inter-component communication

Understanding the sandbox helps security testers distinguish expected operating system restrictions from actual application-level weaknesses.

---

## Mobile Application Components

Mobile applications are composed of multiple components rather than a single monolithic process.

On Android, common application components include:

* Activities
* Services
* Broadcast Receivers
* Content Providers

Each component serves a different purpose.

An **Activity**, for example, usually represents a user-facing screen.

A **Service** may perform background operations.

A **Broadcast Receiver** listens for system or application events.

A **Content Provider** can expose structured application data.

The important security consideration is whether a component is internal or **exported**.

An exported component may be accessible to other applications installed on the same device.

If a sensitive component is exported without proper access controls, another application may be able to invoke it directly.

This can potentially bypass the intended application workflow.

---

# Mobile Application Penetration Testing Methodology

A good penetration test should follow a structured and repeatable methodology.

Running automated tools and waiting for warnings is not sufficient.

A typical Mobile application penetration test can be divided into four major phases:

1. Reconnaissance
2. Static Analysis
3. Dynamic Analysis
4. Reporting

---

## 1. Reconnaissance

Reconnaissance involves gathering information about the target application before active testing begins.

A tester may investigate:

* What the application does
* Who uses the application
* Backend services used by the application
* Authentication mechanisms
* Third-party integrations
* Application package availability

The objective is to understand the application's context.

An employee portal, for example, has a different threat model from a public gaming application.

The more context available before testing, the easier it becomes to prioritise meaningful attack surfaces.

---

## 2. Static Analysis

Static analysis examines an application **without executing it**.

The application package is unpacked or decompiled and its contents are reviewed.

Typical static analysis activities include:

* Reviewing the manifest
* Inspecting application permissions
* Searching decompiled code
* Identifying hardcoded credentials
* Reviewing configuration files
* Searching for internal URLs
* Examining bundled databases
* Checking binary protections

Static analysis frequently produces useful findings very quickly.

A secret embedded inside an APK or IPA, for example, is distributed to every user who downloads the application.

If the package can be decompiled, the secret can potentially be recovered.

---

## 3. Dynamic Analysis

Dynamic analysis examines the behaviour of a **running application**.

Instead of only reading the application code, the tester observes what actually happens at runtime.

This may involve:

* Intercepting network traffic
* Inspecting local files
* Monitoring application logs
* Hooking functions
* Modifying runtime behaviour
* Interacting with exported components

Static and dynamic analysis complement each other.

A suspicious function identified during static analysis may need runtime testing to determine whether it is exploitable.

Similarly, sensitive information transmitted at runtime may not be immediately obvious from the decompiled source code.

---

## 4. Reporting

The final stage is reporting.

A useful security finding should normally explain:

* What the vulnerability is
* Where the vulnerability exists
* How it was identified
* How it can be reproduced
* What impact it creates
* How the issue should be remediated

Findings are commonly prioritised using severity levels such as:

* Critical
* High
* Medium
* Low

A technically valid vulnerability is significantly less useful if developers cannot understand or reproduce it.

---

# OWASP Mobile Top 10

The **OWASP Mobile Top 10** provides a recognised framework for categorising common Mobile application security risks.

Some important vulnerability categories include:

* Improper Credential Usage
* Inadequate Supply Chain Security
* Insecure Authentication and Authorisation
* Insufficient Input and Output Validation
* Insecure Communication
* Inadequate Privacy Controls
* Insufficient Binary Protections
* Security Misconfiguration
* Insecure Data Storage
* Insufficient Cryptography

Mapping findings to a recognised framework makes security reports easier to understand and communicate.

Instead of simply reporting that a password was found inside source code, the issue can be mapped to a recognised Mobile security category and discussed in terms of its broader risk.

---

# Static Analysis of Mobile Applications

Static analysis is normally one of the first technical stages of a Mobile application assessment.

The process starts with obtaining the application package.

Depending on the engagement, the package may be:

* Provided directly by the client
* Extracted from a device
* Obtained from an application store
* Supplied as part of a security lab

The application is then unpacked or decompiled.

A decompiler attempts to convert compiled application code into a more human-readable representation.

The recovered code will not always match the developer's original source code exactly.

However, it is often readable enough to understand application logic and identify sensitive values.

---

## Reviewing AndroidManifest.xml

For Android applications, the `AndroidManifest.xml` file is one of the first files worth inspecting.

Important areas include:

### Over-Requested Permissions

Applications should follow the **principle of least privilege**.

If an application only requires network access, requesting permissions for contacts, the camera, location, and microphone unnecessarily increases its attack surface.

If the application becomes compromised, an attacker may potentially inherit the permissions granted to it.

### Exported Components

Activities, services, receivers, and providers should be reviewed for unnecessary exposure.

An exported component may be invoked by another application.

Sensitive functionality should therefore require appropriate access controls.

### Insecure Configuration Flags

Certain manifest settings can weaken application security.

Examples include:

```text
android:debuggable="true"
```

and:

```text
android:allowBackup="true"
```

These flags are not automatically exploitable in every situation, but they deserve investigation during a security assessment.

---

## Reviewing Info.plist on iOS

For iOS applications, `Info.plist` contains important application configuration.

One particularly interesting area is:

```text
NSAppTransportSecurity
```

Apple's App Transport Security, or ATS, is designed to encourage secure network communication.

A configuration such as:

```xml
<key>NSAllowsArbitraryLoads</key>
<true/>
```

allows the application to make connections that would otherwise be restricted by ATS.

This may permit unencrypted HTTP communication.

From a security perspective, the configuration should be reviewed carefully because insecure network traffic can expose sensitive data to interception.

---

# Hunting for Hardcoded Secrets

Hardcoded secrets remain one of the most common Mobile application security findings.

Developers may accidentally embed:

* API keys
* Passwords
* Access tokens
* Encryption keys
* Database credentials
* Internal service URLs

These values may appear inside:

* Decompiled application code
* String resource files
* Configuration files
* Property lists
* Local databases
* Bundled assets

The problem is simple.

If a secret is shipped inside an application package, the secret should generally be considered recoverable.

Attackers do not require access to the original development repository.

They only need the distributed application package.

---

# MobSF: Mobile Security Framework

Manual analysis provides flexibility and depth, but it can be time-consuming.

**MobSF**, or Mobile Security Framework, automates a significant portion of the initial Mobile application analysis process.

MobSF can analyse both Android and iOS application packages.

It can identify areas such as:

* Dangerous permissions
* Manifest weaknesses
* Hardcoded secrets
* Insecure configuration
* Transport security issues
* Application components
* Binary properties

Automated scanners should not replace manual testing.

Instead, they provide a fast overview of the application's security posture.

The results can then guide deeper manual investigation.

---

# Dynamic Analysis Fundamentals

Some vulnerabilities only become visible while the application is running.

Dynamic analysis focuses on application behaviour.

---

## Traffic Interception

One of the first dynamic analysis techniques is intercepting application network traffic.

The application traffic can be routed through a proxy so that requests and responses can be inspected.

This may reveal:

* Sensitive information transmitted to backend APIs
* Authentication tokens
* Unexpected third-party connections
* Unencrypted HTTP traffic
* Weak session handling

Sensitive data transmitted without appropriate encryption can map to **OWASP M5: Insecure Communication**.

---

## SSL Pinning

Applications may implement **SSL pinning** to restrict which certificates they trust.

Normally, an application trusts certificates signed by recognised certificate authorities.

With certificate pinning, the application expects a specific certificate or public key.

When an interception proxy presents its own certificate, the application may reject the connection.

This makes traffic interception more difficult.

Tools such as **Objection** are commonly used during authorised Mobile application assessments to inspect runtime behaviour and test certificate pinning controls.

SSL pinning itself is not a vulnerability.

It is a defensive control that testers may need to evaluate during an authorised security assessment.

---

## Runtime Instrumentation

Runtime instrumentation involves attaching to a running application and observing or modifying its behaviour.

**Frida** is one of the most widely used frameworks for this purpose.

Runtime instrumentation can allow a tester to:

* Inspect classes and methods
* Hook functions
* Observe function arguments
* Modify return values
* Inspect data held in memory
* Test client-side security checks

For example, if an application relies entirely on a client-side Boolean value to determine whether authentication succeeded, runtime instrumentation may reveal whether that logic can be manipulated.

Objection itself is built on top of Frida.

For more specialised testing, custom Frida scripts can be used.

---

## Insecure Logging

Applications frequently generate logs for debugging.

During development, this can be useful.

Production applications, however, should avoid writing sensitive information to logs.

Potentially sensitive log entries include:

* Passwords
* Authentication tokens
* API responses
* Usernames
* Personal data

Debug logging that remains enabled in production can unintentionally expose information.

Reviewing application logs during runtime is therefore a useful part of dynamic analysis.

---

# Common Mobile Application Vulnerabilities

Several vulnerability classes repeatedly appear during Mobile security assessments.

---

## Insecure Data Storage

Applications often store information locally.

This may include:

* Session tokens
* User preferences
* Account information
* Cached API responses

Problems arise when sensitive information is stored in plain text or placed somewhere accessible to other applications.

Examples include:

* Plain-text credentials
* Unencrypted local databases
* Sensitive data in shared storage
* Cached authentication tokens

This maps to **OWASP M9: Insecure Data Storage**.

---

## Improper Platform Usage

Mobile operating systems provide security controls that applications are expected to use correctly.

Problems occur when developers misuse or bypass these controls.

One common example is excessive permissions.

An employee portal requesting access to the camera, microphone, contacts, and precise location should immediately raise questions unless those permissions are genuinely required.

Improperly configured inter-component communication can also expose sensitive data to other applications.

---

## Insecure Authentication and Session Management

Mobile applications can suffer from many of the same authentication problems as web applications.

Examples include:

* Weak session tokens
* Tokens that never expire
* Insecure token storage
* Missing re-authentication
* Client-side authentication checks

Biometric authentication also requires careful implementation.

If an application only trusts a local client-side response indicating that biometric authentication succeeded, runtime manipulation may potentially bypass the check.

Sensitive actions should not depend entirely on easily modified client-side state.

---

## Exposed Application Components

Exported application components can create significant attack surfaces.

Consider an application with an internal administrative Activity.

The intended application workflow may require authentication before the Activity is opened.

However, if the Activity itself is exported and has no access restrictions, another application may attempt to launch it directly.

The security problem is not simply that the Activity exists.

The problem is that the component trusts the application workflow instead of independently enforcing access control.

---

## Insufficient Binary Protections

Binary protections make reverse engineering and application tampering more difficult.

Common controls include:

* Code obfuscation
* Tamper detection
* Root detection
* Jailbreak detection

Obfuscation makes decompiled code harder to understand.

Tamper detection can identify modified application packages.

Root and jailbreak detection identify devices where normal operating system security restrictions have been weakened.

These controls do not make an application impossible to analyse.

However, their absence can significantly reduce the effort required by an attacker.

---

# Practical Static Analysis: Leaky Package

With the fundamentals covered, we can apply the same methodology to a deliberately vulnerable Mobile application package.

The target application belongs to a fictional organisation named **Helix Solutions**.

Two application packages are available:

```text
LeakyPackage.apk
LeakyPackage.ipa
```

The objective is to examine both packages through static analysis and identify security weaknesses introduced into the application bundle.

Rather than treating the scanner report as a list of answers, the focus is on understanding **why each finding matters and how it would be documented during a Mobile application assessment**. 🛡️

---

# Part 1: Android APK Analysis

## Step 1: Uploading the APK to MobSF

The first package analysed was:

```text
LeakyPackage.apk
```

After accessing the MobSF instance, the APK was uploaded through the **Upload & Analyze** interface.

MobSF automatically unpacked the application and generated a static analysis report.

The initial overview provided several useful pieces of information:

```text
Application: Helix Solutions
Package: com.tryhackme.leakypackage
Security Score: 40/100
Exported Activities: 1/2
```

The **40/100 security score** immediately suggests that the package contains multiple security concerns.

More importantly, MobSF reports that one of the application's two Activities is exported.

An exported Activity is not automatically vulnerable, but it should be investigated because other applications may be able to invoke it.

The report also provides access to:

```text
AndroidManifest.xml
Java Source
Smali Code
```

These sections allow us to move from automated findings into manual validation.

![MobSF Android Static Analysis Overview](Mobile/1.png)

The overview is useful for prioritisation. Instead of randomly searching thousands of decompiled files, we already know that permissions and component exposure deserve closer inspection.

---

## Step 2: Reviewing Application Permissions

The **Permissions** section of MobSF lists seven permission entries.

Five are classified as dangerous:

```text
ACCESS_FINE_LOCATION
CAMERA
READ_CONTACTS
READ_EXTERNAL_STORAGE
RECORD_AUDIO
```

The application is described as an internal employee portal.

That context matters.

Access to precise location, contacts, the microphone, and the camera should be justified by a clear business requirement.

If these capabilities are not necessary, the application violates the principle of least privilege.

The issue is not simply that Android displays a permission prompt.

Every additional permission potentially increases the impact of an application compromise.

For example, unnecessary microphone access means that a vulnerability allowing malicious code execution inside the application could have a considerably greater privacy impact.

This behaviour is consistent with **OWASP M8: Security Misconfiguration**.

---

## Step 3: Analysing the Android Manifest

The next area examined was:

```text
Security Analysis > Manifest Analysis
```

MobSF reported five manifest-related issues.

Two findings were particularly relevant.

The first was:

```text
android:debuggable="true"
```

The application was built with debugging enabled.

A debuggable production application may allow an attacker with appropriate device or ADB access to attach debugging tools and inspect application behaviour.

Potential security consequences include:

* Runtime inspection
* Heap analysis
* Method observation
* Sensitive data discovery

Debugging support is useful during development.

It should normally be disabled in a production release.

The second interesting finding involved an exported Activity:

```text
com.tryhackme.leakypackage.AdminPanelActivity
```

The raw manifest configuration showed:

```xml
<activity
    android:name="com.tryhackme.leakypackage.AdminPanelActivity"
    android:exported="true" />
```

Notice what is missing.

There is no permission requirement restricting access to the Activity.

This means the component itself does not declare an additional permission boundary before another application attempts to launch it.

![Android Manifest and Exported Activity Analysis](Mobile/2.png)

From a security perspective, the full component name is important:

```text
com.tryhackme.leakypackage.AdminPanelActivity
```

A tester would document the component and verify whether sensitive functionality inside the Activity independently enforces authentication and authorisation.

The intended application navigation flow should never be treated as a security boundary.

If the application assumes that users can only reach an administrative screen by clicking through authenticated screens first, an exported Activity may allow that assumption to be challenged.

---

## Step 4: Inspecting Decompiled Java for Hardcoded Secrets

After reviewing the manifest, the next step was:

```text
Security Analysis > Code Analysis
```

MobSF generated a warning indicating that application files may contain hardcoded sensitive information.

Two Java files were highlighted:

```text
DatabaseHelper.java
HelixConfig.java
```

We first inspected:

```text
HelixConfig.java
```

The decompiled source contained configuration constants similar to the following:

```java
private static final String API_KEY =
    "AIzaSyHX3mR9vKcT8nP2wY5dL0qJ7eZbFgVuN4o";

private static final String INTERNAL_API_URL =
    "http://internal.helixsolutions.local/api/v2";
```

This exposes two valuable pieces of application configuration.

The first is an API key:

```text
AIzaSyHX3mR9vKcT8nP2wY5dL0qJ7eZbFgVuN4o
```

The second reveals an internal API endpoint:

```text
http://internal.helixsolutions.local/api/v2
```

Hardcoding an API key inside application code creates a fundamental secret-management problem.

Once the APK is distributed, the code can be decompiled using publicly available tools.

The API key should therefore be treated as recoverable by anyone who obtains the package.

The internal URL also provides useful reconnaissance information by exposing internal naming conventions and backend architecture.

This finding maps to **OWASP M1: Improper Credential Usage**.

![Hardcoded API Key in HelixConfig.java](Mobile/3.png)

The key security lesson here is simple:

> A secret embedded inside a client application is no longer truly secret.

Even if the application interface never displays the key, decompilation can expose it.

---

### Database Credentials in DatabaseHelper.java

The second file identified by MobSF was:

```text
DatabaseHelper.java
```

The decompiled source contained several database configuration values:

```java
private static final String DB_HOST =
    "db.internal.helixsolutions.local";

private static final String DB_NAME =
    "helix_employee_portal";

private static final String DB_PASSWORD =
    "Helix@2024!DBroot";

private static final int DB_PORT = 5432;

private static final String DB_USER =
    "helix_admin";
```

The application also constructs a PostgreSQL JDBC connection string using these values.

This is considerably more serious than exposing a single internal hostname.

The package reveals:

```text
Database Host
Database Name
Database Username
Database Password
Database Port
```

The hardcoded database password is:

```text
Helix@2024!DBroot
```

![Hardcoded Database Credentials in DatabaseHelper.java](Mobile/4.png)

An attacker who extracts the package now possesses enough configuration information to attempt authentication against the database if the service becomes reachable.

Network segmentation may prevent an immediate connection from the public internet.

However, security assessments should avoid assuming that internal network controls make exposed credentials harmless.

The same credentials may become useful after:

* VPN compromise
* SSRF exploitation
* Internal host compromise
* Cloud network misconfiguration
* Credential reuse

Credentials should be stored and managed through appropriate server-side secret-management mechanisms rather than embedded inside a Mobile application.

---

### Android Findings Summary

The Android package revealed several notable security weaknesses:

| Finding                         | Security Concern                    |
| ------------------------------- | ----------------------------------- |
| Excessive dangerous permissions | Expanded application attack surface |
| `android:debuggable="true"`     | Runtime debugging enabled           |
| Exported AdminPanelActivity     | Potential direct component access   |
| Hardcoded API key               | Improper credential usage           |
| Internal API URL                | Internal infrastructure disclosure  |
| Hardcoded database credentials  | Backend credential exposure         |

One of the most important component findings was:

```text
AdminPanelActivity
```

The same manifest evidence examined earlier confirms that this Activity is exported without a component-specific permission restriction.

![Unprotected Exported AdminPanelActivity](Mobile/2.png)

Static analysis alone has already revealed application configuration, internal infrastructure details, and sensitive credentials.

No application execution was required.

---

# Part 2: iOS IPA Analysis

## Step 5: Uploading the IPA to MobSF

The second application package was:

```text
LeakyPackage.ipa
```

The IPA was uploaded through the MobSF home page.

MobSF processes iOS applications through a different analysis pipeline, but the resulting report follows a similar structure.

The initial report showed:

```text
Application: LeakyPackage
Identifier: com.tryhackme.LeakyPackage
Security Score: 45/100
```

The **Decompiled Assets** section provides access to:

```text
View Info.plist
View Class Dump
Download IPA
```

For configuration analysis, `Info.plist` is the natural starting point.

---

## Step 6: Reviewing App Transport Security

The application's `Info.plist` file contains an `NSAppTransportSecurity` dictionary.

Inside the dictionary, the following configuration was identified:

```xml
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
</dict>
```

The important key is:

```text
NSAllowsArbitraryLoads
```

When set to `true`, this configuration broadly allows network connections that would otherwise be restricted by App Transport Security.

In practical terms, the application may communicate over unencrypted HTTP connections.

This weakens the transport security protections normally provided by the platform.

Potentially exposed data could include:

* Authentication tokens
* User information
* API requests
* Application metadata

The issue maps to:

```text
OWASP M5: Insecure Communication
OWASP M8: Security Misconfiguration
```

MobSF also identifies this behaviour under **Transport Security** as a high-severity finding.

![NSAllowsArbitraryLoads Enabled in Info.plist](Mobile/5.png)

The vulnerable setting can therefore be referenced precisely as:

```text
NSAllowsArbitraryLoads
```

During reporting, naming the exact configuration key makes the issue significantly easier for developers to reproduce and remediate.

---

## Step 7: Inspecting Bundled Property Lists

The next area examined was the application's bundled files.

MobSF identified a possible hardcoded secret inside:

```text
internal_config.plist
```

The property list contained the following value:

```text
HelixiOS_Secret_9mK2P!wX
```

The value was associated with:

```text
internal_secret
```

MobSF automatically parsed the bundled property list and surfaced the key-value pair under **Possible Hardcoded Secrets**.

![Sensitive Value in internal\_config.plist](Mobile/6.png)

This is another example of why client-side packages should not be trusted as secure secret storage.

The property list is bundled directly inside the IPA.

Once the application archive is unpacked, the file can be inspected.

The sensitive value is:

```text
HelixiOS_Secret_9mK2P!wX
```

Regardless of whether the value is intended for authentication, signing, or an internal application process, distributing it inside the production application means it should be considered exposed.

This behaviour maps to **OWASP M9: Insecure Data Storage**.

Secrets required for privileged backend operations should generally remain on trusted server-side infrastructure.

---

### iOS Findings Summary

The iOS package revealed two major issues:

| Finding                         | Security Concern                   |
| ------------------------------- | ---------------------------------- |
| `NSAllowsArbitraryLoads = true` | App Transport Security weakened    |
| Hardcoded `internal_secret`     | Sensitive value bundled inside IPA |

Although the IPA contained fewer findings than the Android package, both issues demonstrate how configuration and resource files can expose security weaknesses during static analysis.

---

# Why Static Analysis Matters

The Helix Solutions packages demonstrate an important principle in Mobile security.

A tester did not need to:

* Exploit a server
* Capture network traffic
* Bypass SSL pinning
* Attach Frida
* Execute the application

The findings were identified by examining the distributed packages.

The Android APK exposed:

```text
API credentials
Database credentials
Internal hostnames
Application component configuration
Dangerous permissions
```

The iOS IPA exposed:

```text
Insecure transport configuration
A bundled internal secret
```

This is why static analysis is normally performed early during a Mobile application assessment.

It can quickly reveal high-value information and provide direction for later dynamic testing.

For example, the exported `AdminPanelActivity` identified during static analysis could become a target for runtime component testing.

Similarly, the internal API URL could guide network traffic analysis.

Static analysis does not replace dynamic analysis.

It tells us **where to look next**.

---

# Key Takeaways

Mobile applications are structured packages containing code, configuration, resources, and assets.

Understanding the package structure makes security analysis systematic rather than random.

A typical Mobile penetration test follows four phases:

```text
Reconnaissance
Static Analysis
Dynamic Analysis
Reporting
```

The OWASP Mobile Top 10 provides a recognised framework for categorising Mobile application security findings.

During static analysis, testers commonly review:

```text
AndroidManifest.xml
Info.plist
Application Permissions
Exported Components
Decompiler Output
Bundled Configuration Files
Local Databases
Hardcoded Strings
```

MobSF can automate a large portion of the initial analysis and quickly identify suspicious areas.

However, automated findings still require manual validation and context.

A dangerous permission may be justified.

An exported Activity may contain its own authorisation checks.

A hardcoded value may be a public identifier rather than a privileged secret.

The role of the security tester is to investigate the finding and determine its actual impact.

The Leaky Package analysis demonstrated several common Mobile security issues:

```text
Over-requested permissions
Debugging enabled in production
Unprotected exported components
Hardcoded API keys
Hardcoded database credentials
Internal infrastructure disclosure
Insecure transport configuration
Sensitive values bundled inside application packages
```

The most important lesson is that **client-side application packages should always be treated as attacker-controlled environments**.

If sensitive information is shipped inside an APK or IPA, a determined analyst can probably find it. 🔐

Static analysis gives us the ability to pull an application apart, understand its security posture, and identify weaknesses before the application even runs.

And in Mobile application security, that is often where the investigation begins.
