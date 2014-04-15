- Download the video encoder codec from http://code.google.com/p/webm/downloads/list
- Install "yasm" compiler
- Build against a target: "./configure --target=x86_64-linux-gcc --enable-shared && make"
- Run the tests? "test_libvpx" - some of them errored for me, not sure its an issue? (360 failures)

*** A lot more stuff here ***

Example run command:

java -cp selenium-video-node-0.2-SNAPSHOT.jar:../../selenium-server-standalone-2.40.0.jar org.openqa.grid.selenium.GridLauncher -servlets com.mooo.mmac23.node.servlet.VideoRecordingControlServlet -proxy com.mooo.aimmac23.hub.proxy.VideoProxy -browser "browserName=firefox" -role node

Example Hub command:

java -cp selenium-video-node-0.2-SNAPSHOT.jar:../../selenium-server-standalone-2.40.0.jar org.openqa.grid.selenium.GridLauncher -servlets com.mooo.aimmac23.hub.servlet.HubVideoDownloadServlet -role hub 
