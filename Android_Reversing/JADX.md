Jadx is a tool that reverses .dex files in android app, and gives a readable psuedocode that is expressed in java. It gives smali assembly from dalvik bytecode disassembly, shows xml script. 
One of the more important xml files in disassembly is AndroidManifest.xml, which maps out app components, system permissions, custom permissions, compactibility and so forth.
Sometimes, knowing what part of the app does what can help better in targetting that specific part of the app to exploit deeper.

It also gives a more readable list(in my opinion) to access alot of the native libraries used in the app, which has an easy extract option.

Jadx comes in both gui and terminal based command.

Main features:

- decompile Dalvik bytecode to Java code from APK, dex, aab, apks, apkm, xapk and zip files
- also decompile Java bytecode (jar, class, aar) and smali files
- decode AndroidManifest.xml and other resources from resources.arsc
- deobfuscator included

jadx-gui features:

- view decompiled code with syntax highlighting
- jump to declaration
- find usage
- full-text search

Features source: https://github.com/skylot/jadx
