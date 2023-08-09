* Drivers
  - [minidriver](/open-eid/minidriver) - Windows CNG/CAPI middleware for Smart Cards
    - Labels: Windows
    - [![Build Status](https://ci.appveyor.com/api/projects/status/github/open-eid/minidriver?branch=master&svg=true)](https://ci.appveyor.com/project/open-eid/minidriver) [![GitHub release](https://img.shields.io/github/release/open-eid/minidriver.svg)](https://github.com/open-eid/minidriver/releases/latest)
  - [esteid-ctk-tokend](/open-eid/esteid-ctk-tokend) - macOS middleware for Smart Cards
    - Labels: macOS
    - [![Build Status](https://github.com/open-eid/esteid-ctk-tokend/workflows/CI/badge.svg?branch=master)](https://github.com/open-eid/esteid-ctk-tokend/actions) [![GitHub release](https://img.shields.io/github/release/open-eid/esteid-ctk-tokend.svg)](https://github.com/open-eid/esteid-ctk-tokend/releases/latest)
  - [OpenSC](/opensc/opensc) - Middleware for Smart Cards
    - Labels: Windows, macOS, Linux
* Libraries
  - [libdigidocpp](/open-eid/libdigidocpp) - C++ library for create and verfiy digital signatures
    - Labels: Windows, macOS, Linux
    - Depends: Windows [minidriver](/open-eid/minidriver), macOS/Linux [OpenSC](/opensc/opensc), [SiVa](/open-eid/SiVa)
    - [![Build Status](https://github.com/open-eid/libdigidocpp/workflows/CI/badge.svg?branch=master)](https://github.com/open-eid/libdigidocpp/actions)
[![Coverity Scan Build Status](https://scan.coverity.com/projects/727/badge.svg)](https://scan.coverity.com/projects/727) [![GitHub release](https://img.shields.io/github/release/open-eid/libdigidocpp.svg)](https://github.com/open-eid/libdigidocpp/releases/latest)
  - [digidoc4j](/open-eid/digidoc4j) - Java library for create and verify digital signatures
    - Labels: Windows, macOS, Linux
    - [![Digidoc4j CI with Maven](https://github.com/open-eid/digidoc4j/actions/workflows/digidoc4j-verify.yml/badge.svg?branch=master)](https://github.com/open-eid/digidoc4j/actions/workflows/digidoc4j-verify.yml) [![GitHub release](https://img.shields.io/github/v/release/open-eid/digidoc4j.svg)](https://github.com/open-eid/digidoc4j/releases/latest)
  - [cdoc4j](/open-eid/cdoc4j) - Java library for working with CDOC documents
    - Labels: Windows, macOS, Linux
    - [![Cdoc4j CI with Maven](https://github.com/open-eid/cdoc4j/actions/workflows/cdoc4j-verify.yml/badge.svg?branch=master)](https://github.com/open-eid/cdoc4j/actions/workflows/cdoc4j-verify.yml) [![GitHub release](https://img.shields.io/github/v/release/open-eid/cdoc4j.svg)](https://github.com/open-eid/cdoc4j/releases/latest)
* Desktop applications
  - [updater](/open-eid/updater) - Windows, macOS updater for components
    - Labels: Windows, macOS
    - [![Build Status](https://github.com/open-eid/updater/workflows/CI/badge.svg?branch=master)](https://github.com/open-eid/updater/actions) [![GitHub release](https://img.shields.io/github/release/open-eid/updater.svg)](https://github.com/open-eid/updater/releases/latest)
  - [DigiDoc4 Client](/open-eid/DigiDoc4-Client) - desktop application for handling digitally signed documents, encryption/decryption and managing ID-card’s PIN/PUK codes
    - Labels: Windows, macOS, Linux
    - [![Build Status](https://github.com/open-eid/DigiDoc4-Client/workflows/CI/badge.svg?branch=master)](https://github.com/open-eid/DigiDoc4-Client/actions) [![Coverity Scan Build Status](https://scan.coverity.com/projects/14382/badge.svg)](https://scan.coverity.com/projects/14382) [![GitHub release](https://img.shields.io/github/release/open-eid/DigiDoc4-Client.svg)](https://github.com/open-eid/DigiDoc4-Client/releases/latest)
  - [MOPP-iOS](/open-eid/MOPP-iOS) - iOS application for handling digitally signed documents, encryption/decryption and managing ID-card’s PIN/PUK codes
    - Labels: iOS
    - [![Build Status](https://github.com/open-eid/MOPP-ios/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/open-eid/mopp-ios/actions) [![GitHub release](https://img.shields.io/github/v/release/open-eid/mopp-ios.svg)](https://github.com/open-eid/mopp-ios/releases/latest)
  - [MOPP-Android](/open-eid/MOPP-Android) - Android application for handling digitally signed documents, encryption/decryption and managing ID-card’s PIN/PUK codes
    - Labels: Android
    - [![Build Status](https://github.com/open-eid/MOPP-Android/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/open-eid/MOPP-Android/actions) [![Coverity Scan Build Status](https://scan.coverity.com/projects/22320/badge.svg)](https://scan.coverity.com/projects/22320) [![GitHub release](https://img.shields.io/github/v/release/open-eid/MOPP-Android.svg)](https://github.com/open-eid/MOPP-Android/releases/latest)
* Plugins/Extensions
  - [firefox-pkcs11-loader](/open-eid/firefox-pkcs11-loader) - Configures PKCS11 driver on Firefox startup
    - Labels: Windows, macOS, Linux
    - [![Build Status](https://github.com/open-eid/firefox-pkcs11-loader/workflows/CI/badge.svg?branch=master)](https://github.com/open-eid/firefox-pkcs11-loader/actions)
 [![GitHub release](https://img.shields.io/github/release/open-eid/firefox-pkcs11-loader.svg)](https://github.com/open-eid/firefox-pkcs11-loader/releases/latest)
* Installers
  - [windows-installer](/open-eid/windows-installer) - Windows installer bundle for required components
    - Labels: Windows
    - [![GitHub release](https://img.shields.io/github/release/open-eid/windows-installer.svg)](https://github.com/open-eid/windows-installer/releases/latest)
  - [osx-installer](/open-eid/osx-installer) - macOS installer bundle for required components
    - Labels: macOS
    - [![GitHub release](https://img.shields.io/github/release/open-eid/osx-installer.svg)](https://github.com/open-eid/osx-installer/releases/latest)
  - [linux-installer](/open-eid/linux-installer) - Ubuntu installer bundle for required components
    - Labels: Linux
    - [![Build Status](https://github.com/open-eid/linux-installer/workflows/CI/badge.svg?branch=master)](https://github.com/open-eid/linux-installer/actions) [![GitHub release](https://img.shields.io/github/release/open-eid/linux-installer.svg)](https://github.com/open-eid/linux-installer/releases/latest)
* Services
  - [SiVa](/open-eid/SiVa) - web service for validating digitally signed documents
    - [![SiVa CI with Maven](https://github.com/open-eid/siva/actions/workflows/siva-verify.yml/badge.svg?branch=master)](https://github.com/open-eid/siva/actions/workflows/siva-verify.yml) [![Coverage Status](https://coveralls.io/repos/github/open-eid/SiVa/badge.svg?branch=develop)](https://coveralls.io/github/open-eid/SiVa?branch=develop) [![GitHub release](https://img.shields.io/github/release/open-eid/siva.svg)](https://github.com/open-eid/siva/releases/latest)
  - [SiGa](/open-eid/SiGa) - web service for creating, signing and validating digitally signed documents
    - [![GitHub release](https://img.shields.io/github/release/open-eid/siga.svg)](https://github.com/open-eid/siga/releases/latest)