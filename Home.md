* Drivers
  - [minidriver](/open-eid/minidriver) - Windows CNG/CAPI middleware for Smart Cards
    - Labels: Windows
    - [![Build Status](https://ci.appveyor.com/api/projects/status/github/open-eid/minidriver?branch=master&svg=true)](https://ci.appveyor.com/project/open-eid/minidriver) [![GitHub release](https://img.shields.io/github/release/open-eid/minidriver.svg)](https://github.com/open-eid/minidriver/releases/latest)
  - [esteid-pkcs11](/open-eid/esteid-pkcs11) - macOS middleware for Smart Cards
    - Status: Discontinued use [OpenSC](/OpenSC/OpenSC)
    - Labels: macOS
    - [![Build Status](https://travis-ci.org/open-eid/esteid-pkcs11.svg?branch=master)](https://travis-ci.org/open-eid/esteid-pkcs11) [![GitHub release](https://img.shields.io/github/release/open-eid/esteid-pkcs11.svg)](https://github.com/open-eid/esteid-pkcs11/releases/latest)
  - [esteid-tokend](/open-eid/esteid-tokend) - macOS middleware for Smart Cards
    - Status: Discontinued use [esteid-ctk-tokend](/open-eid/esteid-ctk-tokend)
    - Labels: macOS
    - [![Build Status](https://travis-ci.org/open-eid/esteid-tokend.svg?branch=master)](https://travis-ci.org/open-eid/esteid-tokend) [![GitHub release](https://img.shields.io/github/release/open-eid/esteid-tokend.svg)](https://github.com/open-eid/esteid-tokend/releases/latest)
  - [esteid-ctk-tokend](/open-eid/esteid-ctk-tokend) - macOS middleware for Smart Cards
    - Labels: macOS
    - [![Build Status](https://travis-ci.org/open-eid/esteid-ctk-tokend.svg?branch=master)](https://travis-ci.org/open-eid/esteid-ctk-tokend) [![GitHub release](https://img.shields.io/github/release/open-eid/esteid-ctk-tokend.svg)](https://github.com/open-eid/esteid-ctk-tokend/releases/latest)
  - [OpenSC](/opensc/opensc) - Middleware for Smart Cards
    - Labels: Windows, macOS, Linux
* Libraries
  - [libdigidoc](/open-eid/libdigidoc) - C library for create and verfiy digital signatures
    - Status: Deprecated use [libdigidocpp](/open-eid/libdigidocpp) for new developments
    - Labels: Windows, macOS, Linux
    - [![Build Status](https://travis-ci.org/open-eid/libdigidoc.svg?branch=master)](https://travis-ci.org/open-eid/libdigidoc) [![Coverity Scan Build Status](https://scan.coverity.com/projects/724/badge.svg)](https://scan.coverity.com/projects/724) [![GitHub release](https://img.shields.io/github/release/open-eid/libdigidoc.svg)](https://github.com/open-eid/libdigidoc/releases/latest)
  - [libdigidocpp](/open-eid/libdigidocpp) - C++ library for create and verfiy digital signatures
    - Labels: Windows, macOS, Linux
    - Depends: [libdigidoc](/open-eid/libdigidoc), Windows [minidriver](/open-eid/minidriver), macOS/Linux [OpenSC](/opensc/opensc), [SiVa](/open-eid/SiVa)
    - [![Build Status](https://travis-ci.org/open-eid/libdigidocpp.svg?branch=master)](https://travis-ci.org/open-eid/libdigidocpp) [![Build Status](https://ci.appveyor.com/api/projects/status/github/open-eid/libdigidocpp?branch=master&svg=true)](https://ci.appveyor.com/project/open-eid/libdigidocpp)
[![Coverity Scan Build Status](https://scan.coverity.com/projects/727/badge.svg)](https://scan.coverity.com/projects/727) [![GitHub release](https://img.shields.io/github/release/open-eid/libdigidocpp.svg)](https://github.com/open-eid/libdigidocpp/releases/latest)
  - [jdigidoc](/open-eid/jdigidoc) - Java library for create and verfiy digital signatures
    - Status: Deprecated use [Digidoc4j](/open-eid/Digidoc4j) for new developments
    - Labels: Windows, macOS, Linux
    - [![Build Status](https://travis-ci.org/open-eid/jdigidoc.png?branch=master)](https://travis-ci.org/open-eid/jdigidoc)
[![Coverity status](https://scan.coverity.com/projects/931/badge.svg?flat=1)](https://scan.coverity.com/projects/931/) [![GitHub release](https://img.shields.io/github/release/open-eid/jdigidoc.svg)](https://github.com/open-eid/jdigidoc/releases/latest)
  - [digidoc4j](/open-eid/digidoc4j) - Java library for create and verfiy digital signatures
    - Labels: Windows, macOS, Linux
  - [ndigidoc](/open-eid/ndigidoc) - C# library for encrypt and decrypt documents
    - Status: Discontinued
    - Labels: Windows
    - [![Build Status](https://ci.appveyor.com/api/projects/status/github/open-eid/ndigidoc?branch=master&svg=true)](https://ci.appveyor.com/project/veikosinivee/ndigidoc)
[![Coverity status](https://scan.coverity.com/projects/4073/badge.svg?flat=1)](https://scan.coverity.com/projects/4073/)
* Desktop applications
  - [qdigidoc](/open-eid/qdigidoc) - GUI application for create and verfiy digital signatures
    - Labels: Windows, macOS, Linux
    - Depends: [libdigidocpp](/open-eid/libdigidocpp), Windows [minidriver](/open-eid/minidriver), macOS/Linux [OpenSC](/opensc/opensc)
    - [![Build Status](https://travis-ci.org/open-eid/qdigidoc.svg?branch=master)](https://travis-ci.org/open-eid/qdigidoc) [![Build Status](https://ci.appveyor.com/api/projects/status/github/open-eid/qdigidoc?branch=master&svg=true)](https://ci.appveyor.com/project/open-eid/qdigidoc)
[![Coverity Scan Build Status](https://scan.coverity.com/projects/725/badge.svg)](https://scan.coverity.com/projects/725) [![GitHub release](https://img.shields.io/github/release/open-eid/qdigidoc.svg)](https://github.com/open-eid/qdigidoc/releases/latest)
  - [qesteidutil](/open-eid/qesteidutil) - GUI application for managing EstEID card PIN-s and Certificates
    - Labels: Windows, macOS, Linux
    - [![Build Status](https://travis-ci.org/open-eid/qesteidutil.svg?branch=master)](https://travis-ci.org/open-eid/qesteidutil) 
[![Build Status](https://ci.appveyor.com/api/projects/status/github/open-eid/qesteidutil?branch=master&svg=true)](https://ci.appveyor.com/project/open-eid/qesteidutil)
[![Coverity Scan Build Status](https://scan.coverity.com/projects/737/badge.svg)](https://scan.coverity.com/projects/737) [![GitHub release](https://img.shields.io/github/release/open-eid/qesteidutil.svg)](https://github.com/open-eid/qesteidutil/releases/latest)
  - [updater](/open-eid/updater) - Windows, macOS updater for components
    - Labels: Windows, macOS
    - [![Build Status](https://travis-ci.org/open-eid/updater.svg?branch=master)](https://travis-ci.org/open-eid/updater)
[![Build Status](https://ci.appveyor.com/api/projects/status/github/open-eid/updater?branch=master&svg=true)](https://ci.appveyor.com/project/open-eid/updater) [![GitHub release](https://img.shields.io/github/release/open-eid/updater.svg)](https://github.com/open-eid/updater/releases/latest)
* Plugins/Extensions
  - [firefox-pkcs11-loader](/open-eid/firefox-pkcs11-loader) - Configures PKCS11 driver on Firefox startup
    - Labels: Windows, macOS, Linux
    - [![Build Status](https://travis-ci.org/open-eid/firefox-pkcs11-loader.svg?branch=master)](https://travis-ci.org/open-eid/firefox-pkcs11-loader) [![Build Status](https://ci.appveyor.com/api/projects/status/github/open-eid/firefox-pkcs11-loader?branch=master&svg=true)](https://ci.appveyor.com/project/open-eid/firefox-pkcs11-loader)
 [![GitHub release](https://img.shields.io/github/release/open-eid/firefox-pkcs11-loader.svg)](https://github.com/open-eid/firefox-pkcs11-loader/releases/latest)
  - [hwcrypto.js](/open-eid/hwcrypto.js) - Helper javascript for unified browser plugins/extensions access
    - Labels: Windows, macOS, Linux
    - [![Bower version](https://badge.fury.io/bo/hwcrypto.svg)](http://bower.io/search/?q=hwcrypto)
[![Build Status](https://travis-ci.org/open-eid/hwcrypto.js.svg?branch=master)](https://travis-ci.org/open-eid/hwcrypto.js)
  - [browser-token-signing](/open-eid/browser-token-signing) - NPAPI (Used in Safari, Firefox removed support), BHO (Used in IE)
    - Labels: Windows, macOS
    - [![Build Status](https://travis-ci.org/open-eid/browser-token-signing.svg?branch=master)](https://travis-ci.org/open-eid/browser-token-signing) [![Build Status](https://ci.appveyor.com/api/projects/status/github/open-eid/browser-token-signing?branch=master&svg=true)](https://ci.appveyor.com/project/open-eid/browser-token-signing)
[![Coverity Scan Build Status](https://scan.coverity.com/projects/3355/badge.svg)](https://scan.coverity.com/projects/3355) [![GitHub release](https://img.shields.io/github/release/open-eid/browser-token-signing.svg)](https://github.com/open-eid/browser-token-signing/releases/latest)
  - [chrome-token-signing](/open-eid/chrome-token-signing) - Firefox and Safari signing extension and native messaging host
    - Labels: Windows, macOS, Linux
    - [![Build Status](https://travis-ci.org/open-eid/chrome-token-signing.svg?branch=master)](https://travis-ci.org/open-eid/chrome-token-signing)
[![Build Status](https://ci.appveyor.com/api/projects/status/github/open-eid/chrome-token-signing?branch=master&svg=true)](https://ci.appveyor.com/project/open-eid/chrome-token-signing)
[![Coverity Scan Build Status](https://scan.coverity.com/projects/2449/badge.svg)](https://scan.coverity.com/projects/2449) [![GitHub release](https://img.shields.io/github/release/open-eid/chrome-token-signing.svg)](https://github.com/open-eid/chrome-token-signing/releases/latest)
  - [edge-token-signing](/open-eid/edge-token-signing) - Edge signing extension and native messaging host
    - Labels: Windows
    - [![Build Status](https://ci.appveyor.com/api/projects/status/github/open-eid/edge-token-signing?branch=master&svg=true)](https://ci.appveyor.com/project/open-eid/edge-token-signing) [![GitHub release](https://img.shields.io/github/release/open-eid/edge-token-signing.svg)](https://github.com/open-eid/edge-token-signing/releases/latest)
* Installers
  - [windows-installer](/open-eid/windows-installer) - Windows installer bundle for required components
    - Labels: Windows
    - [![GitHub release](https://img.shields.io/github/release/open-eid/windows-installer.svg)](https://github.com/open-eid/windows-installer/releases/latest)
  - [osx-installer](/open-eid/osx-installer) - macOS installer bundle for required components
    - Labels: macOS
    - [![GitHub release](https://img.shields.io/github/release/open-eid/osx-installer.svg)](https://github.com/open-eid/osx-installer/releases/latest)
  - [linux-installer](/open-eid/linux-installer) - Ubuntu installer bundle for required components
    - Labels: Linux
    - [![Build Status](https://travis-ci.org/open-eid/linux-installer.svg?branch=master)](https://travis-ci.org/open-eid/linux-installer) [![GitHub release](https://img.shields.io/github/release/open-eid/linux-installer.svg)](https://github.com/open-eid/linux-installer/releases/latest)
* Services
  - [pdf-validator](/open-eid/pdf-validator)
    - [![Build Status](https://travis-ci.org/open-eid/pdf-validator.svg)](https://travis-ci.org/open-eid/pdf-validator)
  - [SiVa](/open-eid/SiVa)
    - [![Build Status](https://travis-ci.org/open-eid/SiVa.svg?branch=develop)](https://travis-ci.org/open-eid/SiVa) [![Coverage Status](https://coveralls.io/repos/github/open-eid/SiVa/badge.svg?branch=develop)](https://coveralls.io/github/open-eid/SiVa?branch=develop)