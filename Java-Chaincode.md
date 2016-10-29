## Run Java Chaincode

Install 

```
sudo add-apt-repository ppa:cwchien/gradle
sudo apt-get update
sudo apt-get install gradle
sudo apt-get install xterm
```


Java 

```
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
```

```
echo $JAVA_HOME
export JAVA_HOME=/usr/lib/jvm/java-8-oracle/jre
```

xterm

```
echo $TERM
export TERM=xterm
```

### Compile shim java

```
cd /opt/gopath/src/github.com/hyperledger/fabric/core/chaincode/shim/java
gradle build
```

### mvn 

```
cd /opt/gopath/src/github.com/hyperledger/fabric/examples/chaincode/java/SimpleSample
mvn clean compile
```