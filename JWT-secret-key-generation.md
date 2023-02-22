### Description
This implementation of the SSO Server based on the JWT tokens, which, in turn, are signed using the RSA asymmetric encryption algorithm. This algorithm requires two keys: public and private. To generate the specified keys, it is enough to execute the script described below in JShell **from folder where keys must be placed**.  
There are two ways to run the script: 
- run JShell and copy-paste script
- save the script to a file (`keygen.jsh`, for example) and run JShell with the appropriate argument: `> jshell /path/to/script/keygen.jsh`

### Script for key generating
```java
import java.io.FileOutputStream;
import java.security.KeyPair;
import java.security.KeyPairGenerator;
import java.security.SecureRandom;

KeyPairGenerator generator = KeyPairGenerator.getInstance("RSA");
generator.initialize(2048, new SecureRandom());
KeyPair pair = generator.generateKeyPair();
try (FileOutputStream publicStream = new FileOutputStream("public.key");
	 FileOutputStream privateStream = new FileOutputStream("private.key")) {
	publicStream.write(pair.getPublic().getEncoded());
	privateStream.write(pair.getPrivate().getEncoded());
}

/exit
```