# Installation Instructions

## Installation Options

1. Use the docker image created by [the VM/370 Docker Project](https://github.com/adesutherland/vm-370) which place images on [here on dockerhub](https://hub.docker.com/repository/docker/adriansutherland/vm370). This provides a "throw away" image of VM/370 based on the 6-Pack Version 1.3 Beta 3 distribution.

2. Use the DASD images provided in the release zip files in [the VM/370 Docker Project](https://github.com/adesutherland/vm-370). It is possible to just replace the 6th DASD file with your own - taking your CMSSUER and files with you.

3. Use the binary tape provided in GCCLIB.zip for each [release](https://github.com/adesutherland/CMS-370-GCCLIB/releases) by this project. See [Binary](#Binary) Section below. This is the recommended approach for CMS users who want to use the tool on their VM/370 system without the need to build from source.

4. Use the source tape provided in GCCLIB.zip for each [release](https://github.com/adesutherland/CMS-370-GCCLIB/releases) by this project. See [Source](#Source) Section below. This tape is an extract of the source code taken just before the build scripts are run on VM/370. **NOTE - This will be available from the next release**  This is the recommended approach for CMS users who want to use the tool on their VM/370 system and wish to build from source.

5. Use the source code archive (zip or tar.gz) for each [release](https://github.com/adesutherland/CMS-370-GCCLIB/releases) by this project. See [Source](#Source) Section below. This archive is an extract of the git source tree taken as part of the release process. File names will need converting to CMS format (e.g. build.exec to BUILD EXEC) and the files need moving to CMS. I use my [YATA](https://github.com/adesutherland/yata) tool designed for this purpose, especially as part of automation. Also see [HercControl](https://github.com/adesutherland/HercControl) which may support your automation needs. There is no particular benefit to this approach over option 4.

6. Download the dynamically generated source code for any branch (especially [develop](https://github.com/adesutherland/CMS-370-GCCLIB/tree/develop) where you can get the latest stable development version). The green button on the right allows you to download source code archive (zip). See [Source](#Source) Section below. File names will need converting to CMS format (e.g. build.exec to BUILD EXEC) and the files need moving to CMS. I use my [YATA](https://github.com/adesutherland/yata) tool designed for this purpose, especially as part of automation. Also see [HercControl](https://github.com/adesutherland/HercControl) which may support your automation needs. This route allows early access to development code. However I do intent to create releases often - the **target** is fortnightly.

7. There has been a number of requests for a VMARC file of the source code. I am willing to do this but it is a question of time needed to alter the build scripts to move a file from CMS, and other priorites. Help with this change would speed up its implementation! :-) 

## Binary
jhjkh

## Source
lhlk