# Leshan Sandbox

The sandbox run over Debian stable and [unattended-upgrades](https://wiki.debian.org/UnattendedUpgrades) is used to keep the OS up to date allowing reboot if needed at 2:00.

We also have Jenkins [jobs which check for dependency vulnerabilities :detective: ](https://ci.eclipse.org/leshan/job/leshan-weekly/).

For Security concerning Leshan Library, see our [Security Policy :scroll: ](https://github.com/eclipse-leshan/leshan/security/policy).

Eclipse foundation provides [upguard](https://www.upguard.com/) tooling to enforce sandbox security. (login at https://cyber-risk.upguard.com/)

The sandbox does not handle any sensitive data or doesn't have any specific right or privilege to access to eclipse foundation resource. 

Here some tools used to check configuration of Leshan sandbox hosted at https://leshan.eclipseprojects.io to try to follow security standard.

| Tools | Score  | Links | Comments |
| - | - | - | - |
| Mozilla Observatory | :heavy_check_mark:  **A+** (06 Nov 2024 ) <br/> ![Mozilla HTTP Observatory Grade](https://img.shields.io/mozilla-observatory/grade-score/leshan.eclipseprojects.io?label=score&link=https%3A%2F%2Fobservatory.mozilla.org%2Fanalyze%2Fleshan.eclipseprojects.io) |https://observatory.mozilla.org/analyze/leshan.eclipseprojects.io |  |
| SSL Labs |:heavy_check_mark:  **A+** (06 Nov 2024)  |https://www.ssllabs.com/ssltest/analyze?d=leshan.eclipseprojects.io|  |
| Security Headers | :heavy_check_mark:  **A** (06 Nov 2024) |https://securityheaders.com/?q=https%3A%2F%2Fleshan.eclipseprojects.io%2F | There is a [shields.io badge](https://shields.io/badges/security-headers-dont-follow-redirects) for it but there is currently an issue with it [securityheaders-bugs#110](https://github.com/securityheaders/securityheaders-bugs/issues/110). |
| Immuniweb SSL Tests | :heavy_check_mark:  **A+** (06 Nov 2024) | https://www.immuniweb.com/ssl/leshan.eclipseprojects.io/EnXfNTsb/| |
| Immuniweb Website Tests | :x:  **C** (06 Nov 2024) |https://www.immuniweb.com/websec/leshan.eclipseprojects.io/dJuBr5PI/ | Mainly because we are using Vue 2.7.16 which reaches End of Life ... see need to work on it [#1665](https://github.com/eclipse-leshan/leshan/issues/1665#issuecomment-2437847924)|

This can also be used : https://www.hardenize.com/report/leshan.eclipseprojects.io 

We should also use same kind of tools for enhance SSH Security. (We don't know if there is good safe one)

Here is a list of possible improvements : 

| Criticity |  Improvement | Component | Comments |
| - | - | - | -|
|:x:|  [Move to Vue3](https://github.com/eclipse-leshan/leshan/issues/1665#issuecomment-2437847924)| Leshan Server Demo (code) | Not so easy task ...|
|:warning:| [Use DNS CAA](https://blog.qualys.com/product-tech/2017/03/13/caa-mandated-by-cabrowser-forum) | DNS configuration | Up to eclipse foundation to fix it |
|:warning:| [CSP remove 'unsafe-eval'](https://developer.mozilla.org/en-US/docs/Web/Security/Practical_implementation_guides/CSP) |Leshan Server Demo + Sandbox Apache config | We need to investigate but should be done after vue3 migration. |
|:warning: | [Activate OCSP STAPLING](https://www.digicert.com/kb/enabling-ocsp-stapling.htm) | Sandbox Apache Config | If possible we should activate it|
|:information_source: |Server does not have cipher preference|Sandbox Apache Config | Current SSL config is generated from [moz://a SSL Configuration Generator:intermediate](https://ssl-config.mozilla.org/#server=apache&version=2.4.60&config=intermediate&openssl=1.1.1w&guideline=5.7) and [`SSLHonorCipherOrder`](https://httpd.apache.org/docs/2.4/mod/mod_ssl.html#sslhonorcipherorder) is `off`, so we don't know if we should follow that advice and set it to `on`?|
|:information_source:|HSTS Preload | Sanbox Apache Config | We should probably activate it. |
|:information_source:|X-XSS-Protection|Sandbox Apache Config | This is deprecated should we remove it ? |
|:information_source:|No Web application firewall |Sandbox Apache Config | We don't know if we need to [configure that kind of tool](https://www.linuxbabe.com/security/modsecurity-apache-debian-ubuntu) ? Overkill for our usecase ?  |
|:information_source:|Privacy Policy (GPDR) | ? | We don't know really how to fix, is there a standard way to expose this kind of policy ?|
|:information_source: |TLS 1.3 EARLY DATA (0-RTT) | Sandbox | We need to investigate. |
|:information_source: | Extended Validation (EV) certificate | Sandbox | We think we don't need that... |