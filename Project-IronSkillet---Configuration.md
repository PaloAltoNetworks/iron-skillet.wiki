1.  [Project IronSkillet](index.html)
2.  [Project IronSkillet - Configuration
    Templates](Project-IronSkillet---Configuration-Templates_31421113.html)
3.  [Configuration Snippets](Configuration-Snippets_35659935.html)

<span id="title-text"> Project IronSkillet : PAN-0S - v8.0 and v8.1 </span>
===========================================================================

Created by <span class="author"> Scott Shoaf</span>, last modified on
May 10, 2018

 

The configuration snippet descriptions and the associated GitHub
repository link for each xml snippet.

 

Instructions for Loading Templates

<span
class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon"></span>

This document provides details about what's in each template element but
does not provide application support or instruction for loading and
using the templates. The
<a href="https://github.com/PaloAltoNetworks/iron-skillet/wiki" class="external-link">Iron-Skillet GitHub repository wiki</a>
for this project does contain a short list of methods for loading
templates in Panorama or a PAN-OS device.

For Non-Panorama Device Only

<span
class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon"></span>

This document and associated config links, xpaths references, and load
order are specific to non-Panorama device configuration. A companion
document is used to cover the Panorama PANOS configuration

<span style="color: rgb(255,0,0);"> </span><span
style="color: rgb(255,0,0);"> </span>

------------------------------------------------------------------------

<span style="color: rgb(255,0,0);"> </span>

-   [GENERAL DEVICE
    CONFIGURATION](#PAN-0S-v8.0andv8.1-GENERALDEVICECONFIGURATION)
    -   [Security-related Device
        Settings](#PAN-0S-v8.0andv8.1-Security-relatedDeviceSettings)
    -   [System Configuration](#PAN-0S-v8.0andv8.1-SystemConfiguration)
-   [LOGGING](#PAN-0S-v8.0andv8.1-LOGGING)
-   [REFERENCED OBJECTS](#PAN-0S-v8.0andv8.1-REFERENCEDOBJECTS)
    -   [Address Object](#PAN-0S-v8.0andv8.1-AddressObject)
    -   [External Dynamic
        Lists](#PAN-0S-v8.0andv8.1-ExternalDynamicLists)
    -   [Tags](#PAN-0S-v8.0andv8.1-Tags)
-   [SECURITY PROFILES AND
    GROUPS](#PAN-0S-v8.0andv8.1-SECURITYPROFILESANDGROUPS)
    -   [Custom URL Category](#PAN-0S-v8.0andv8.1-CustomURLCategory)
    -   [File Blocking](#PAN-0S-v8.0andv8.1-FileBlocking)
    -   [Anti-Spyware ](#PAN-0S-v8.0andv8.1-Anti-Spyware)
    -   [URL Filtering](#PAN-0S-v8.0andv8.1-URLFiltering)
    -   [Anti-Virus](#PAN-0S-v8.0andv8.1-Anti-Virus)
    -   [Vulnerability
        Protection](#PAN-0S-v8.0andv8.1-VulnerabilityProtection)
    -   [Wildfire Analysis](#PAN-0S-v8.0andv8.1-WildfireAnalysis)
    -   [Security Profile
        Groups](#PAN-0S-v8.0andv8.1-SecurityProfileGroups)
-   [SECURITY RULES](#PAN-0S-v8.0andv8.1-SECURITYRULES)
    -   [Recommended Block
        Rules](#PAN-0S-v8.0andv8.1-RecommendedBlockRules)
    -   [ Default Security
        Rules](#PAN-0S-v8.0andv8.1-DefaultSecurityRules)
-   [DECRYPTION](#PAN-0S-v8.0andv8.1-DECRYPTION)
    -   [Profiles](#PAN-0S-v8.0andv8.1-Profiles)
    -   [Decryption Rules](#PAN-0S-v8.0andv8.1-DecryptionRules)
-   [ ZONE PROTECTION](#PAN-0S-v8.0andv8.1-ZONEPROTECTION)
    -   [Profile](#PAN-0S-v8.0andv8.1-Profile)
-   [REPORTS](#PAN-0S-v8.0andv8.1-REPORTS)
    -   [Reports](#PAN-0S-v8.0andv8.1-Reports)
    -   [Report Groups](#PAN-0S-v8.0andv8.1-ReportGroups)
    -   [Email Scheduler](#PAN-0S-v8.0andv8.1-EmailScheduler)

 

------------------------------------------------------------------------

<span style="color: rgb(255,0,0);">  
</span>

<span style="color: rgb(0,0,0);">GENERAL DEVICE CONFIGURATION</span>
--------------------------------------------------------------------

<span style="color: rgb(0,0,0);">This section provides templated
configurations for general device settings.</span>

### <span style="color: rgb(0,0,0);">Security-related Device Settings</span>

<a href="https://github.com/PaloAltoNetworks/iron-skillet/blob/master/panos_version_08.0/xml-config-snippets/device_setting.xml" class="external-link">device_setting.xml</a>

<span style="color: rgb(0,0,0);">General device settings that effect
security posture. Found in Device &gt; Setup in the GUI.</span>

-   -   -   <span style="color: rgb(0,0,0);">X-Forwarded-For: To ensure
            that attackers can’t read and exploit the XFF values in web
            request packets that exit the firewall.Wildfire: set optimal
            file size limits for Wildfire uploads and show verdict
            responses for grayware, malware and phishing</span>
            -   <span style="color: rgb(72,82,90);">Enable the firewall
                to use XFF values in policies and in the source user
                fields of logs</span>
            -   <span style="color: rgb(72,82,90);">Remove XFF values
                from outgoing web requests.</span>

<!-- -->

-   -   -   <span style="color: rgb(0,0,0);">Session rematch: the
            firewall will go through all the existing sessions and apply
            the new security policy to any matching traffic</span>
        -   <span style="color: rgb(0,0,0);">Notify User: user should be
            notified when web-application is blocked; enables the
            application response page</span>
        -   <span style="color: rgb(0,0,0);">Log Suppression: disabled
            to ensure unique log entries even if similar session
            types</span>

### <span style="color: rgb(0,0,0);">System Configuration</span>

<a href="https://github.com/PaloAltoNetworks/iron-skillet/blob/master/panos_version_08.0/xml-config-snippets/device_system.xml" class="external-link">device_system.xml</a>

<span style="color: rgb(0,0,0);">System configuration settings for
dynamic updates and network services (eg. DNS, NTP). </span>

-   -   -   <span style="color: rgb(0,0,0);">Update schedule settings:
            Turn on all telemetry settings; recommended dynamic updates
            schedule for threats, AV, and Wildfire</span>
        -   <span style="color: rgb(0,0,0);">Use SNMPv3</span>
        -   <span style="color: rgb(0,0,0);">Set default DNS and NTP
            values</span>
        -   <span style="color: rgb(0,0,0);">Set timezone to UTC</span>

<span style="color: rgb(0,0,0);">LOGGING</span>
-----------------------------------------------

<span style="color: rgb(0,0,0);">Logging best practice configurations
for logging output and forwarding profiles.</span>

 

Configure Logging profiles before Security Rules

<span
class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon"></span>

The template creates a log forwarding profile call default. This profile
is referenced in the template security rules and should be configured
before the security rules.

Logging can be Deployment Dependent

<span
class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon"></span>

The destination in the logging profile is templated to a syslog server.
This can vary based on actual deployment scenarios.

 

<a href="https://github.com/PaloAltoNetworks/iron-skillet/blob/master/panos_version_08.0/xml-config-snippets/log_settings_profiles.xml" class="external-link">log_settings_profiles.xml</a>

Log forward profile referenced in security rules to determine where to
forward log related events.

-   -   Forward all log activity to syslog (see the reference syslog
        configuration in shared\_log\_settings.xml)
    -   Email malicious and phishing Wildfire verdicts to the address in
        the email profile  (see shared\_log\_settings.xml)

 

<a href="https://github.com/PaloAltoNetworks/iron-skillet/blob/master/panos_version_08.0/xml-config-snippets/shared_log_settings.xml" class="external-link">shared_log_settings.xml</a>

Device event logging including sample profiles for email and syslog
forwarding.

-   -   <span style="color: rgb(0,0,0);">Reference syslog profile that
        can be edited for a specific IP address and UDP/TCP port</span>
    -   <span style="color: rgb(0,0,0);">Reference email profile that
        can be edited for specific email domain and user
        information</span>
    -   <span style="color: rgb(0,0,0);">System, configuration, user,
        HIP, and correlation log forwarding to syslog</span>
    -   <span style="color: rgb(0,0,0);">Email critical system events to
        the email profile</span>

<span style="color: rgb(0,0,0);">  
</span>

Email Alerts - When to Use

<span
class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon"></span>

The purpose of select email alert forwarding is ensure not to under
alert or over alert yet provide critical messages for key events. Under
alerting reduces visibility to key events while over alerting creates
too much noise in the system.

<span style="color: rgb(0,0,0);">REFERENCED OBJECTS</span>
----------------------------------------------------------

<span style="color: rgb(0,0,0);">Address, External Dynamic List (EDL),
and tag objects that are referenced in security rules by name.</span>

### <span style="color: rgb(0,0,0);">Address Object</span>

<a href="https://github.com/PaloAltoNetworks/iron-skillet/blob/master/panos_version_08.0/xml-config-snippets/address.xml" class="external-link">address.xml</a>

Address object used to reference named addresses.

-   -   -   <span style="color: rgb(3,47,98);">Sinkhole-IPv4</span>: IP
            address used in security rule to block sinkhole traffic
        -   <span style="color: rgb(3,47,98);">Sinkhole-IPv6</span>: IP
            address used in security rule to block sinkhole traffic

### <span style="font-size: 16.0px;font-weight: bold;">External Dynamic Lists</span>

<a href="https://github.com/PaloAltoNetworks/iron-skillet/blob/master/panos_version_08.0/xml-config-snippets/external_list.xml" class="external-link">external_list.xml</a><span
style="color: rgb(0,0,0);"> </span>

<span style="color: rgb(0,0,0);">Used for the firewall to pull in
external elements such as IP, URL, or domain used in security
rules</span>

-   -   <span style="color: rgb(0,0,0);">Team Cymru Bogon Lists - IPv4
        and IPv6 bogon IPs that should not be forwarded </span>

<span style="color: rgb(0,51,102);">  
</span>

Remove Private Bogons

<span
class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon"></span>

<span style="color: rgb(0,51,102);">Any private or other Bogon address
that must be routed across the device must be added as exceptions in the
external dynamic list object. These should be direction dependent and
used in the respective outbound or inbound security rule.</span>

### <span style="color: rgb(0,0,0);">Tags</span>

<a href="https://github.com/PaloAltoNetworks/iron-skillet/blob/master/panos_version_08.0/xml-config-snippets/tag.xml" class="external-link">tag.xml</a><span
style="color: rgb(0,0,0);"> </span>

<span style="color: rgb(0,0,0);">Tags used in security rules and related
objects.</span>

-   -   -   <span style="color: rgb(0,0,0);">Inbound - inbound (untrust
            to trust) elements</span>
        -   <span style="color: rgb(0,0,0);">Outbound - outbound (trust
            to untrust) elements</span>
        -   <span style="color: rgb(0,0,0);">Internal - internal (trust)
            segmentation elements</span>

<span style="color: rgb(0,0,0);">SECURITY PROFILES AND GROUPS</span>
--------------------------------------------------------------------

<span style="color: rgb(0,0,0);">The key elements for security posture
are security profiles and the security rules. The templates ensure best
practice profiles and profile groups are available and can be referenced
in any security rules. The template security rules focus on 'top of the
list' block rules to reduce the attack surface.</span>

 

Profiles and Subscriptions

<span
class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon"></span>

All of the template security profiles other than file blocking require
Threat Prevention, URL Filtering, and Wildfire subscriptions. Ensure
that the device is properly licensed before applying these
configurations.

### <span style="color: rgb(0,0,0);">Custom URL Category</span>

<a href="https://github.com/PaloAltoNetworks/iron-skillet/blob/master/panos_version_08.0/xml-config-snippets/profiles_custom_url_category.xml" class="external-link">profiles_custom_url_category.xml</a>

<span style="color: rgb(0,0,0);">Placeholder for custom url categories
used in security rules and url profiles. Using these categories prevents
the need to modify the default template.</span>

-   -   -   <span style="color: rgb(0,0,0);">Black-List: placeholder to
            be used in block rules and objects to override default
            template behavior</span>
        -   <span style="color: rgb(0,0,0);">White-List: placeholder to
            be used in permit rules and objects to override default
            template behavior</span>
        -   <span style="color: rgb(0,0,0);">Custom-No-Decrypt: to be
            used in the decryption no-decrypt rule to specify URLs that
            should not be decrypted</span>

### File Blocking

<a href="https://github.com/PaloAltoNetworks/iron-skillet/blob/master/panos_version_08.0/xml-config-snippets/profiles_file_blocking.xml" class="external-link">profiles_file_blocking.xml</a>

Security profile for actions specific to file blocking (FB).

 

File Blocking File Types

<span
class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon"></span>

The Block file type recommendation is based on common malicious file
types with minimal impact in a Day 1 deployment. Although PE is
considered the highest risk file type it is also used for legitimate
purposes so blocking PE files will be deployment specific and not
included in the template.

-   -   -   Day 1 Block file types: 7z, bat, chm, class, cpl, dll, hlp,
            hta, jar, ocx, pif, scr, torrent, vbe, wsf
        -   The profiles will alert on all other file types for logging
            purposes

<span style="color: rgb(0,0,0);"> </span>

Profiles:

-   -   -   Outbound-FB: For outbound (trust to untrust) security rules
        -   Inbound-FB: For inbound (untrust to trust) security rules
        -   Internal-FB: For internal network segmentation rules
        -   Alert-Only-FB: No file blocking, only alerts for logging
            purposes
        -   Exception-FB: For exception requirements in security rules
            to avoid modifying the default template profiles

### <span style="color: rgb(0,0,0);">Anti-Spyware </span>

<a href="https://github.com/PaloAltoNetworks/iron-skillet/blob/master/panos_version_08.0/xml-config-snippets/profiles_spyware.xml" class="external-link">profiles_spyware.xml</a>

Security profile for actions specific to anti-spyware (AS).

 

Sinkhole Addresses

<span
class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon"></span>

The profiles use IPv4 and IPv6 addresses for DNS sinkholes. IPv4 is
currently provided by Palo Alto Networks. IPv6 is a bogon address.

 

<span style="color: rgb(0,0,0);">Profiles:</span>

-   -   -   <span style="color: rgb(0,0,0);">**Outbound-AS**: For
            outbound (trust to untrust) security rules</span>
            -   Block severity = Critical, High, Medium
            -   Default severity = Low, Informational
            -   DNS Sinkhole for IPv4 and IPv6
            -   <span style="color: rgb(0,51,102);">Single packet
                capture for Critical, High, Medium severity</span>  
                  
        -   <span style="color: rgb(0,0,0);">**Inbound-AS**: For inbound
            (untrust to trust) security rules</span>
            -   Block severity = Critical, High, Medium
            -   Default severity = Low, Informational
            -   DNS Sinkhole for IPv4 and IPv6
            -   <span style="color: rgb(0,51,102);">Single packet
                capture for Critical, High, Medium severity</span>

<!-- -->

-   -   -   <span style="color: rgb(0,0,0);">**Internal-AS**: For
            internal network segmentation rules</span>
            -   Block severity = Critical, High
            -   Default severity = Medium, Low, Informational
            -   DNS Sinkhole for IPv4 and IPv6
            -   Single packet capture <span
                style="color: rgb(0,51,102);">for Critical, High, Medium
                severity</span>

<!-- -->

-   -   -   <span style="color: rgb(0,0,0);">**Alert-Only-AS**: No
            blocking, only alerts for logging purposes</span>
            -   Alert all severities and DNS sinkhole
            -   No packet capture

<!-- -->

-   -   -   <span style="color: rgb(0,0,0);">**Exception-AS**: For
            exception requirements in security rules to avoid modifying
            the default template profiles</span>

### URL Filtering

<a href="https://github.com/PaloAltoNetworks/iron-skillet/blob/master/panos_version_08.0/xml-config-snippets/profiles_url_filtering.xml" class="external-link">profiles_url_filtering.xml</a>

Security profile for actions specific to URL filtering (URL).

 

Only Block Categories will be shown

<span
class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon"></span>

All URL categories will be set to Alert at a minimum for logging
purposes. The profile descriptions will include the Block categories in
the description.

 

<span style="color: rgb(0,0,0);">Profiles:</span>

-   -   -   <span style="color: rgb(0,0,0);">**Outbound-URL**: For
            outbound (trust to untrust) security rules</span>
            -   URL Categories
            -   Site Access: Block command-and-control, malware,
                phishing, hacking, Black List (custom URL category)
            -   User Credential Submission: Block all categories
            -   Alert category = includes White List (custom URL
                category)
            -   URL Filtering Settings: HTTP Header Logging (user agent,
                referer, X-Forwarded-For)  
                  

<!-- -->

-   -   -   <span style="color: rgb(0,0,0);">**Alert-Only-URL**: No
             blocking, only alerts for logging purposes</span>
            -   Alert all categories including custom categories Black
                List and White List  
                  

<!-- -->

-   -   -   <span style="color: rgb(0,0,0);">**Exception-URL**: For
            exception requirements in security rules to avoid modifying
            the default template profiles</span>
            -   <span style="color: rgb(0,0,0);">URL Categories</span>
            -   <span style="color: rgb(0,0,0);">Site Access: Block
                command-and-control, malware, phishing, hacking, Black
                List (custom URL category)</span>
            -   <span style="color: rgb(0,0,0);">User Credential
                Submission: Block all categories</span>
            -   <span style="color: rgb(0,0,0);">Alert category =
                includes White List (custom URL category)</span>
            -   <span style="color: rgb(0,0,0);">URL Filtering Settings:
                HTTP Header Logging (user agent, referer,
                X-Forwarded-For)</span>

### Anti-Virus

<a href="https://github.com/PaloAltoNetworks/iron-skillet/blob/master/panos_version_08.0/xml-config-snippets/profiles_virus.xml" class="external-link">profiles_virus.xml</a>

<span style="color: rgb(0,0,0);">Security profile for actions specific
to AntiVirus (AV).</span>

<span style="color: rgb(0,0,0);"> </span>

<span style="color: rgb(0,0,0);">Profiles:</span>

-   -   -   <span style="color: rgb(0,0,0);">Outbound-AV: For outbound
            (trust to untrust) security rules</span>
        -   <span style="color: rgb(0,0,0);">Inbound-AV: For inbound
            (untrust to trust) security rules</span>
        -   <span style="color: rgb(0,0,0);">Internal-AV: For internal
            network segmentation rules</span>
        -   <span style="color: rgb(0,0,0);">Alert-Only-AV: No blocking,
            only alerts for logging purposes</span>
        -   <span style="color: rgb(0,0,0);">Exception-AV: For exception
            requirements in security rules to avoid modifying the
            default template profiles</span>

 

Email Response Codes with SMTP not IMAP or POP3

<span
class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon"></span>

Reset-both is used for SMTP, IMAP, and POP3. SMTP '541' response
messages are returned to notify that the session was blocked. IMAP and
POP3 do not have the same response model. In live deployments, instead
of DoS concerns with retries, the endpoints typically stop resending
after a small number of sends with timeouts.

 

### <span style="font-size: 16.0px;font-weight: bold;">Vulnerability Protection</span>

<a href="https://github.com/PaloAltoNetworks/iron-skillet/blob/master/panos_version_08.0/xml-config-snippets/profiles_vulnerability.xml" class="external-link">profiles_vulnerability.xml</a>

<span style="color: rgb(0,0,0);">Profiles:</span>

-   -   -   <span style="color: rgb(0,0,0);">**Outbound-VP**: For
            outbound (trust to untrust) security rules</span>
            -   Block severity = Critical, High, Medium
            -   Alert severity = Low, Informational
            -   <span style="color: rgb(0,51,102);">Single packet
                capture for Critical, High, Medium severity</span>

<!-- -->

-   -   -   <span style="color: rgb(0,0,0);">**Inbound-VP**: For inbound
            (untrust to trust) security rules</span>
            -   Block severity = Critical, High, Medium
            -   Alert severity = Low, Informational
            -   Single packet capture <span
                style="color: rgb(0,51,102);">for Critical, High, Medium
                severity</span>

<!-- -->

-   -   -   <span style="color: rgb(0,0,0);">**Internal-VP**: For
            internal network segmentation rules</span>
            -   Block severity = Critical, High
            -   Alert severity = Medium, Low, Informational
            -   Single packet capture <span
                style="color: rgb(0,51,102);">for Critical, High, Medium
                severity</span>

<!-- -->

-   -   -   <span style="color: rgb(0,0,0);">**Alert-Only-VP**: No
            blocking, only alerts for logging purposes</span>
            -   Alert all severities
            -   No packet capture

<!-- -->

-   -   -   <span style="color: rgb(0,0,0);">**Exception-VP:** For
            exception requirements in security rules to avoid modifying
            the default template profiles </span>

### Wildfire Analysis

<a href="https://github.com/PaloAltoNetworks/iron-skillet/blob/master/panos_version_08.0/xml-config-snippets/profiles_wildfire_analysis.xml" class="external-link">profiles_wildfire_analysis.xml</a><span
style="color: rgb(0,0,0);"> </span>

<span style="color: rgb(0,0,0);">Security profile for actions specific
to Wildfire upload and analysis (WF).</span>

Public Cloud is the default

<span
class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon"></span>

<span style="color: rgb(0,0,0);">All template profiles are configured to
upload all file types in any direction to the public cloud for
analysis.</span>

<span style="color: rgb(0,0,0);">  
</span>

<span style="color: rgb(0,0,0);">Profiles:</span>

-   -   -   <span style="color: rgb(0,0,0);">Outbound-WF: For outbound
            (trust to untrust) security rules</span>
        -   <span style="color: rgb(0,0,0);">Inbound-WF: For inbound
            (untrust to trust) security rules</span>
        -   <span style="color: rgb(0,0,0);">Internal-WF: For internal
            network segmentation rules</span>
        -   <span style="color: rgb(0,0,0);">Alert-Only-WF: No blocking,
            only alerts for logging purposes</span>
        -   <span style="color: rgb(0,0,0);">Exception-WF: For exception
            requirements in security rules to avoid modifying the
            default template profiles</span>

### Security Profile Groups

<a href="https://github.com/PaloAltoNetworks/iron-skillet/blob/master/panos_version_08.0/xml-config-snippets/profile_group.xml" class="external-link">profile_group.xml</a>

<span style="color: rgb(0,0,0);"> Security profile groups based on use
case</span>

-   -   -   <span style="color: rgb(0,0,0);">Inbound: For rules
            associated to inbound (untrust to trust) sessions</span>
        -   <span style="color: rgb(0,0,0);">Outbound: For rules
            associated to outbound (trust to untrust) sessions</span>
        -   <span style="color: rgb(0,0,0);">Internal: For rules
            associated to trust-domain network segmentation</span>
        -   <span style="color: rgb(0,0,0);">Alert Only: Provides
            visibility and logging without a blocking posture</span>

<span style="color: rgb(0,0,0);">SECURITY RULES</span>
------------------------------------------------------

### <span style="color: rgb(0,0,0);font-size: medium;">**Recommended Block Rules**</span>

<span
style="color: rgb(0,0,0);font-size: medium;"> </span><a href="https://github.com/PaloAltoNetworks/iron-skillet/blob/master/panos_version_08.0/xml-config-snippets/rulebase_security.xml" class="external-link">rulebase_security.xml</a>

<span style="color: rgb(0,0,0);">Recommended block rules for optimal
security posture with associated default log-forwarding profile</span>

-   -   -   <span style="color: rgb(0,0,0);">Outbound Block Rule: Block
            destination IP address match based on the Palo Alto Networks
            predefined externals dynamic lists</span>
        -   <span style="color: rgb(0,0,0);">Inbound Block Rule: Block
            source IP address match based on the Palo Alto Networks
            predefined externals dynamic lists  
            </span>
        -   <span style="color: rgb(0,0,0);">DNS Sinkhole Block: Block
            sessions redirected to defined sinkhole addresses using the
            address objects (address.xml)</span>
        -   <span style="color: rgb(0,0,0);">Inbound/Outbound Bogon
            Block Rules: Prevent bogon addresses from being forwarded;
            uses Team Cymru Bogon EDL</span>

 

Check Bogons before enabling the Bogon block rule

<span
class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon"></span>

The bogon rules are disabled in the template and should only be
activated once determined that all bogons should be blocked. Exceptions
may be private address space that may be allowed to cross device
boundaries.

Security Rules in the template are block only

<span
class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon"></span>

The template only uses block rules. Allow rules are zone, direction and
use case dependent. Additional templating work will provide recommended
use case case security rules.

### <span style="color: rgb(0,0,0);"> <span style="color: rgb(0,0,0);">Default Security Rules</span></span>

<a href="https://github.com/PaloAltoNetworks/iron-skillet/blob/master/panos_version_08.0/xml-config-snippets/rulebase_default_security_rules.xml" class="external-link">rulebase_default_security_rules.xml</a>

Configuration for the default interzone and intrazone default rules

-   -   -   -   Intrazone: Enable logging at session-end using the
                default logging profile; Use the Internal security
                profile-group
            -   Interzone: Enable logging at session-end using the
                default logging profile

<span style="color: rgb(0,0,0);">DECRYPTION</span>
--------------------------------------------------

### <span style="color: rgb(0,0,0);">Profiles</span>

<a href="https://github.com/PaloAltoNetworks/iron-skillet/blob/master/panos_version_08.0/xml-config-snippets/profiles_decryption.xml" class="external-link">profiles_decryption.xml</a>

<span style="color: rgb(0,0,0);">Recommended\_Decryption\_Profile.
Referenced by the default decryption rule.</span>

<span style="color: rgb(0,0,0);"> </span>

-   -   -   <span style="color: rgb(0,0,0);">SSL Forward Proxy</span>
            -   **Server Cert Verification**: Block sessions with
                expired certs, Block sessions with untrusted issuers,
                Block sessions with unknown cert status
            -   **Unsupported Mode Checks**: Block sessions with
                unsupported versions, Blocks sessions with unsupported
                cipher suites

<span style="color: rgb(0,0,0);"> </span>

-   -   -   <span style="color: rgb(0,0,0);">SSL No Proxy</span>
            -   **Server Cert Verification**: Block sessions with
                expired certs, Block sessions with untrusted issuers

<span style="color: rgb(0,0,0);"> </span>

-   -   -   <span style="color: rgb(0,0,0);">SSH Proxy</span>
            -   **Unsupported Mode Checks**: Block sessions with
                unsupported versions, Block sessions with unsupported
                algorithms

<span style="color: rgb(0,0,0);"> </span>

-   -   -   <span style="color: rgb(0,0,0);">SSL Protocol
            Settings:</span>
            -   <span style="color: rgb(0,0,0);">Minimum Version:
                TLSv1.2; Any TLSv1.1 errors can help find outdated TLS
                endpoints</span>
            -   <span style="color: rgb(0,0,0);">Key Exchange
                Algorithms: RSA not recommended and unchecked</span>
            -   <span style="color: rgb(0,0,0);">Encryption Algorithms:
                3DES and RC4 not recommended and unavailable when
                TLSv1.2 is the min version</span>
            -   <span style="color: rgb(0,0,0);">Authentication
                Algorithms:MD5 not recommended and unavailable when
                TLSv1.2 is the min version</span>

### <span style="color: rgb(0,0,0);">Decryption Rules</span>

<a href="https://github.com/PaloAltoNetworks/iron-skillet/blob/master/panos_version_08.0/xml-config-snippets/rulebase_decryption.xml" class="external-link">rulebase_decryption.xml</a>

Recommended SSL decryption pre-rules for no-decryption.

-   -   -   NO decrypt rule for select URL categories; Initially
            disabled in the Day 1 template until SSL decryption to be
            enabled

<!-- -->

-   -   -   NO decrypt rule used to validate SSL communications based on
            the <a href="https://github.com/PaloAltoNetworks/iron-skillet/blob/master/version-08.0/xml-config-snippets/profiles_decryption.xml" class="external-link">Recommended Decrypt profile</a>

 ZONE PROTECTION
----------------

### Profile

<a href="https://github.com/PaloAltoNetworks/iron-skillet/blob/master/panos_version_08.0/xml-config-snippets/zone_protection_profile.xml" class="external-link">zone_protection_profile.xml</a>

<span style="color: rgb(0,0,0);">Recommended\_Zone\_Protection profile
for standard, non-volumetric best practices. This profile should be
attached to all interfaces within the network.</span>

<span style="color: rgb(0,0,0);">Recon Protection: Default values
enabled in alert-only mode; active blocking posture requires network
tuning</span>

<span style="color: rgb(0,0,0);">Packet Based Attack Protection</span>

-   -   -   <span style="color: rgb(0,0,0);">IP Drop: Spoofed IP
            Address, Malformed</span>
        -   <span style="color: rgb(0,0,0);">TCP Drop: Remove TCP
            timestamp, No TCP Fast Open, Multipath TCP (MPTCP) Options =
            Global</span>

<span style="color: rgb(0,0,0);">REPORTS</span>
-----------------------------------------------

### Reports

<a href="https://github.com/PaloAltoNetworks/iron-skillet/blob/master/panos_version_08.0/xml-config-snippets/reports_simple.xml" class="external-link">reports_simple.xml</a>

Series of reports to look for traffic anomalies, where to apply or
remove rules, etc. Reports are grouped by topic per the report group
section below.

 

Zones and Subnets in Report Queries

<span
class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon"></span>

The repo contains a separate folder for custom reports that use a
placeholder zone called 'internet' for match conditions in reports. This
value MUST be changed to match the actual public zone used in a live
network. Additional zones and/or subnets to be used or excluded in the
reports would be added in the query values.

### Report Groups

<a href="https://github.com/PaloAltoNetworks/iron-skillet/blob/master/panos_version_08.0/xml-config-snippets/report_group_simple.xml" class="external-link">report_group_simple.xml</a>

Report groups allow you to create sets of reports that the system can
compile and send as a single aggregate PDF report with an optional title
page and all the constituent reports included.

Template report groups include:

**Simple <a href="/pages/createpage.action?spaceKey=PIS&amp;title=part+of+the+base+Day+One+template&amp;linkCreation=true&amp;fromPageId=35916690" class="createlink">(</a>included
in Day One template)**

-   -   -   -   Possible Compromise: malicious sites and verdicts,
                sinkhole sessions

**Custom**

-   -   -   User Group Activity (eg. Employee, Student, Teacher):
            user-id centric reports grouped by user type
        -   Inbound/Outbound/Internal Rule Tuning: Used rules, app
            ports, unknown apps, geo information
        -   Inbound/Outbound/Internal Threat Tuning: Allowed threats
            traversing the device
        -   File Blocking Tuning: View of upload/download files and
            types with associated rule
        -   URL Tuning: Views by categories, especially questionable and
            unknown categories
        -   Inbound/Outbound/Internal Threats Blocked: Threat reports
            specific to blocking posture; complement to threat tuning
        -   Non-Working Traffic: View of dropped, incomplete, or
            insufficient data sessions 

### Email Scheduler

<a href="https://github.com/PaloAltoNetworks/iron-skillet/blob/master/panos_version_08.0/xml-config-snippets/email_scheduler_simple.xml" class="external-link">email_scheduler_simple.xml</a>

Schedule and email recipients for each report group. The template uses a
sample email profile configured in shared\_log\_settings. 
