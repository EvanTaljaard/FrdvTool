# FrdvTool
Fox Engine .frdv Fox Rig Driver decompiler/compiler. Based on research by Joey35233.

# Usage
To decompile a .frdv file or compile a decompiled .frdv.xml file, simply drag the target file over the application .exe.

# Easy instructions for adding bones

Place the fmdl next to the frdv that is unedited, decompile the frdv by dragging and dropping it onto the tool. 
Add the entries you want to add if that is extra helper bones add them at the bottom of the .xml mostly. 
Save the frdv.xml file and then place that xml file into the same folder with your fmdl with the added helper bones, and drag and drop the frdv.xml file onto the exe so that it compiles the frdv file with the correct bone entries this is very important. This way you preserve the correct Target bones otherwise the tool will automatically adjust the Targets and replace some Targets of other helper bones.

**In command line:**
> FrdvTool file.frdv

> FrdvTool file.frdv.xml

To preserve the bone name (in a string, or if one is not available in the fmdl_dictionary.txt included with the release, a hexadecimal hash), make sure the .frdv's original .fmdl file is located in the same folder as the .frdv or .frdv.xml upon execution, with the same filename, sans extension(s). Otherwise, you won't be able to compile a .frdv.xml file that was decompiled with the .fmdl's hashes or strings correctly. You can still decompile a .frdv without a .fmdl, but you'd have to use much less intelligible bone indices.


# Level structure

-FrdvTool
    - Extensions 
        -Vector3.cs 
    - Hashing
        -FoxHash.cs
        -HashManager.cs 
    -HelpBone
        -RigDriverTypes
            -RigDriverType1.cs ....
            - ..
            - ..
            -RigDriverType14.cs 
        -HelpBoneFiles.cs 
        -RigDrivers.cs 
    -FrdvTool.csproj
    -Program.cs
-.gitignore
-FrdvTool.sln
README.md
    
