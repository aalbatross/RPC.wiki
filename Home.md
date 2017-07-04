Welcome to the RPC wiki!

Instruction to install and run a quick example

1. git clone https://github.com/aalbatross/RPC.git
2. cd RPC
3. mvn clean install -DskipTests
4. cd example
5. open 2 separate terminal with same directory
 a. start AppTCPServer 
    mvn exec:java -Dexec.mainClass="com.albatross.rpc.example.AppTCPServer"
 b. start AppTCPClient
    mvn exec:java -Dexec.mainClass="com.albatross.rpc.example.AppTCPClient"




