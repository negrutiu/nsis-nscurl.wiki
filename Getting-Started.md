## Getting Started

This wiki page explains the first steps you need to take to use NScurl extension in your installers.

You probably work with the official NSIS distribution, in which case you can [jump to the first section](#official-nsis-build).  
In case you're using an unofficial NSIS fork, [skip to the second section](#negruțiu-nsis-fork).  

------------------------------------------------------------------------

## [Official NSIS build](https://nsis.sourceforge.io)
* Download and install the [official NSIS package](https://nsis.sourceforge.io/Download)
* Download and unzip the [latest NScurl binaries](https://github.com/negrutiu/nsis-nscurl/releases/latest)
  * Optionally, you can clone the git repo and build NScurl yourself
* Use the [!AddPluginDir](https://nsis.sourceforge.io/Reference/!addplugindir) directive in your NSIS script to point the compiler to the NScurl binaries

**Example**:
```nsis
Target x86-unicode
;Target x86-ansi

!AddPluginDir /x86-unicode   "NScurl\x86-unicode"
!AddPluginDir /x86-ansi      "NScurl\x86-ansi"

!include "MUI2.nsh"
!insertmacro MUI_PAGE_WELCOME
!insertmacro MUI_PAGE_INSTFILES

!insertmacro MUI_LANGUAGE "English"

Name NScurl-Test
ShowInstDetails show

Section Download
  DetailPrint 'Downloading...'
  NScurl::http get "http://live.sysinternals.com/Files/SysinternalsSuite.zip" "$EXEDIR\_SysinternalsSuiteLive.zip" /CANCEL /INSIST /Zone.Identifier /END
  Pop $0
  DetailPrint "Status: $0"
SectionEnd
```
------------------------------------------------------------------------

## [Negruțiu NSIS fork](https://github.com/negrutiu/nsis)
* Download and install the [unofficial Negruțiu's NSIS fork](https://github.com/negrutiu/nsis)
  * It already includes NScurl plugin
  * In addition, this NSIS fork allows you to build native `amd64` installers, so the NScurl `amd64-unicode` binary comes in handy...
  * You don't need to include anything, just start making NScurl calls

**Example**:
```nsis
;Target amd64-unicode
Target x86-unicode
;Target x86-ansi

!include "MUI2.nsh"
!insertmacro MUI_PAGE_WELCOME
!insertmacro MUI_PAGE_INSTFILES

!insertmacro MUI_LANGUAGE "English"

Name NScurl-Test
ShowInstDetails show

Section Download
  DetailPrint 'Downloading...'
  NScurl::http get "http://live.sysinternals.com/Files/SysinternalsSuite.zip" "$EXEDIR\_SysinternalsSuiteLive.zip" /CANCEL /INSIST /Zone.Identifier /END
  Pop $0
  DetailPrint "Status: $0"
SectionEnd
```