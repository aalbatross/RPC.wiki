# Welcome to the RPC wiki!

##   Instruction to install and run a quick example
## Prerequisites
To run a demo please install : ___java7___, ___maven___ and ___git___

Steps to run a quick demo:

1. git clone https://github.com/aalbatross/RPC.git <br>
2. cd RPC <br>
3. mvn clean install -DskipTests <br>
4. cd example <br>
5. open 2 separate terminal with same directory<br>
     a. start AppTCPServer <br>
        mvn exec:java -Dexec.mainClass="com.albatross.rpc.example.AppTCPServer"<br>
     b. start AppTCPClient<br>
        mvn exec:java -Dexec.mainClass="com.albatross.rpc.example.AppTCPClient"





