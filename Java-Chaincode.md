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

-- JAVA_HOME env
echo $JAVA_HOME
export JAVA_HOME=/usr/lib/jvm/java-8-oracle/jre
```

### Install xterm

```
sudo apt-get install xterm

-- TERM env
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
gradle -b build.gradle clean
gradle -b build.gradle build
gradle -b build.gradle run
```

Also can use the default gradle write own chaincode

```
/opt/gopath/src/github.com/hyperledger/fabric/core/chaincode/shim/java/build.gradle
```

### Example

- Example on : `/opt/gopath/src/github.com/hyperledger/fabric/examples/chaincode/java/Example`
- If run with `membersev`, need to login with user

```
peer network login jim
6avZQLwcUe9b
``` 

```
-- init with empty "args"
peer chaincode deploy -u jim -; java -n hello -c '{"Function":"init","Args":[]}'

-- invoke with "function" and "parameters"
peer chaincode invoke -u jim -n hello -c '{"Function":"put","Args":["hey","me"]}'

-- invoke with default print 
peer chaincode invoke -u jim -l java -n hello -c '{"Function":"hello","Args":[""]}'

-- query with "parameter"
peer chaincode query -u jim -l java -n hello -c '{"Function":"put","Args":["Me"]}'

-- query with "function" and "parameter"
peer chaincode query -u jim -n hello -c '{"Function":"put","Args":["hey"]}'
```

### Reference
https://hyperledger-fabric.readthedocs.io/en/latest/Setup/JAVAChaincode/


