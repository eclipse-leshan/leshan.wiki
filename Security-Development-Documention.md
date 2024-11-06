# Leshan Sandbox

Here some tools used to check configuration of Leshan sandbox hosted at https://leshan.eclipseprojects.io following security standard.

| Tools | Score  | Links | Comments |
| - | - | - | - |
| Mozilla Observatory | :heavy_check_mark:  **A+** (06 Nov 2024 ) <br/> ![Mozilla HTTP Observatory Grade](https://img.shields.io/mozilla-observatory/grade-score/leshan.eclipseprojects.io?label=score&link=https%3A%2F%2Fobservatory.mozilla.org%2Fanalyze%2Fleshan.eclipseprojects.io) |https://observatory.mozilla.org/analyze/leshan.eclipseprojects.io |  |
| SSL Labs |:heavy_check_mark:  **A+** (06 Nov 2024)  |https://www.ssllabs.com/ssltest/analyze?d=leshan.eclipseprojects.io|  |
| Security Headers | :heavy_check_mark:  **A** (06 Nov 2024) |https://securityheaders.com/?q=https%3A%2F%2Fleshan.eclipseprojects.io%2F | There is a [shields.io badge](https://shields.io/badges/security-headers-dont-follow-redirects) for it but there is currently an issue with it [securityheaders-bugs#110](https://github.com/securityheaders/securityheaders-bugs/issues/110). |
| Immuniweb SSL Tests | :heavy_check_mark:  **A+** (06 Nov 2024) | https://www.immuniweb.com/ssl/leshan.eclipseprojects.io/EnXfNTsb/| |
| Immuniweb Website Tests | :heavy_check_mark:  **C** (06 Nov 2024) |https://www.immuniweb.com/websec/leshan.eclipseprojects.io/dJuBr5PI/ | Mainly because we are using Vue 2.7.16 with no more update ... see [#1665](https://github.com/eclipse-leshan/leshan/issues/1665#issuecomment-2437847924)|

