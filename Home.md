# Welcome to the elf2e32 wiki!

That version not needeed --uid1 option at all, not needed option --uid2 for tatgets stdexe and stddll

##Usage:

    elf2e32 --capability=All-TCB --definput="libcryptou.def" --defoutput="out.def" --elfinput="libcrypto.dll" --output="libcrypto-uncompressed-2.4.5.dll" --libpath="D:\Symbian\S60_5th_Edition_SDK_v1.0\epoc32\release\armv5\lib" --linkas="libcrypto{000a0000}.dll" --dso="libcrypto{000a0000}.dso" --fpu=softvfp --uid3=0x00000000 --targettype=STDDLL --namedlookup --dlldata
