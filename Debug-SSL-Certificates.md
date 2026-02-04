The debug SSH debug mode can be activated on Tomcat by adding the following launch parameter
```
-Djavax.net.debug=ssl,handshake,trustmanager 
```
This can set in the Tomcat launcher or in the Eclipse server launch configuration.

If the Java installation host its own certificates instead of pointing the the system wide ones, the failing certificates can be added manually:
```


# get the certificates
openssl s_client -connect alasky.cds.unistra.fr:443  </dev/null  | openssl x509 -outform PEM > server.crt

# store them in JAVAHOME
echo $JAVAHOME
/usr/lib/jvm/java-8-oracle/jre
sudo keytool -J-Duser.language=en -import -trustcacerts -alias alasky -file server.crt -keystore  $JAVAHOME/security/cacerts 

```
Make sure your $JAVAHOME matches this used by Tomcat
Force en as language to avoid the pasword parser to fail
with java.util.IllegalFormatConversionException: d != java.lang.String

- Use `changeit` as password (as Chatgpt said)
- Answer `yes` to the trust question
- restart Tomcat

More radical, the `TapAccess` has a static method (disableCertifs) that can be called before opening URL connections