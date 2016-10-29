## Run Java Chaincode

### Install gradle 

```
sudo add-apt-repository ppa:cwchien/gradle
sudo apt-get update
sudo apt-get install gradle
```

### Install Java 

```
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
```

#### Java env

```
echo $JAVA_HOME
export JAVA_HOME=/usr/lib/jvm/java-8-oracle/jre
```

### Setup xterm

```
sudo apt-get install xterm
echo $TERM
export TERM=xterm
```

### Compile shim java

```
cd /opt/gopath/src/github.com/hyperledger/fabric/core/chaincode/shim/java
gradle build
```

### Run 

```
cd /opt/gopath/src/github.com/hyperledger/fabric/examples/chaincode/java/SimpleSample
mvn clean compile
gradle -b build.gradle build
gradle -b build.gradle run
```