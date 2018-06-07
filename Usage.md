## Connecting to a MiRobot Vacuum and controlling it
Make sure that you have added the library to your [dependencies](Setup).

Import the required classes:
```java
import de.sg_o.app.miio.base.*;
import de.sg_o.app.miio.vacuum.*;
```

Create a Token object with your devices token:
```java
Token tk = new Token("00112233445566778899AABBCCDDEEFF", 16);
```

Create a Vacuum object with your devices local IP-Address:
```java
Vacuum vac = new Vacuum(InetAddress.getByName("192.168.0.1"), tk, 0, 2);
```

Now execute any available command on the vaccum. For example starting the cleanup:
```java
vac.start();
```

Stopping the cleanup:
```java
vac.stop();
```
Send the vacuum to its basestation:
```java
vac.home();
```