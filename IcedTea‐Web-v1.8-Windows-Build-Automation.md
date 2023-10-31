Install Chocolatey Software Automation tool from website: https://chocolatey.org/
 
```
#Install build tools:
choco feature enable -n allowGlobalConfirmation
choco install cygwin git cyg-get wixtoolset corretto8jdk rust
cyg-get git autoconf automake libtool pkg-config m4 zip make unzip
 
Use Windows Explorer to manually copy C:\Program Files\Amazon Corretto\jdk1.8.0_392 to C:\tools\cygwin\lib\jvm\openjdk
Download wixgen.jar from GitHub (https://github.com/akashche/wixgen/releases) and place in C:\tools\cygwin\bin
  
#Obtain required 3rd party components:
mkdir -p /usr/share/java
cd /usr/share/java
curl -o tagsoup.jar https://repo1.maven.org/maven2/org/ccil/cowan/tagsoup/tagsoup/1.2.1/tagsoup-1.2.1.jar
curl -o mslinks.jar https://repo1.maven.org/maven2/com/github/vatbub/mslinks/0.0.2/mslinks-0.0.2.jar  
curl -o rhino.jar https://repo1.maven.org/maven2/org/mozilla/rhino/1.7.14/rhino-1.7.14.jar
curl -o commons-compress.jar https://repo1.maven.org/maven2/org/apache/commons/commons-compress/1.24.0/commons-compress-1.24.0.jar

git clone git@github.com:martinhickson/IcedTea-Web-1.git 
cd IcedTea-Web-1/
git checkout 1.8   #1.8 branch, alternatively checkout a specific tag

#Required for any changes to Makefile.am:
rm Makefile
rm Makefile.in
automake

autoreconf -i      #Required for any changes to configure.ac
export PATH=/usr/lib/jvm/openjdk/bin/:$PATH
cp html-gen.sh html-gen-windows-line-endings.sh
 
#Convert DOS line-endings to Unix
sed -i 's/\r$//' html-gen.sh
 
./configure --disable-native-plugin --with-wix=C:/PROGRA~2/WIXTOO~1.11/bin --with-jre-home=C:/tools/cygwin/lib/jvm/openjdk/jre --with-jdk-home=C:/tools/cygwin/lib/jvm/openjdk --with-tagsoup=C:/tools/cygwin/usr/share/java/tagsoup.jar --with-wixgen=/usr/bin/wixgen.jar --with-rhino=C:/tools/cygwin/usr/share/java/rhino.jar --with-mslinks=C:/tools/cygwin/usr/share/java/mslinks.jar
 
make
make install
make win-installer
You will find the MSI in the folder win-installer.build, e.g. ~/work/IcedTeaWeb-1/win-installer.build/icedtea-web-1.8.8.5.msi
```

**Troubleshooting:**

If errors are encountered running make, then rerunning with the following arguments will highlight the problems:

make 2>&1 | grep error

Additionally, make sure there are no superfluous netx jars in the JDK extension directories, especially C:\Windows\Sun\Java\lib\ext and /usr/lib/jvm/openjdk/jre/lib/ext , then when running _make_, ensure the install is clean and that there aren't any locked files.
