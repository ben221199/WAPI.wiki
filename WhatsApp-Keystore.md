## Decrypt `client_static_keypair_pwd_enc`

 - Add this repository as dependency in your project.
 - Copy the `client_static_keypair_pwd_enc` from the `keystore.xml`. It will look like this:
```XML
[2,&quot;ciphertextBase64&quot;,&quot;ivBase64&quot;,&quot;saltBase64&quot;,&quot;passwordBase64&quot;]
```
 -  Convert this XML-ish JSON to real JSON by replacing the HTML Entities by their real characters. That will look like this:
```JSON
[2,"ciphertextBase64","ivBase64","saltBase64","passwordBase64"]
```
 - Decrypt your token with some code:
```Java
//Make a JSONArray from the JSON string
JSONArray jsonArr = new JSONArray("[2,\"ciphertextBase64\",\"ivBase64\",\"saltBase64\",\"passwordBase64\"]");
//Make a EncryptedClientStaticKeypair from a JSON Array object
EncryptedClientStaticKeypair enc = EncryptedClientStaticKeypair.fromJSONArray(jsonArr);
//Decrypt the keypair
byte[] client_static_keypair = enc.decrypt();
//Print the keypair as Base64 value
System.err.println(Base64.getEncoder().encodeToString(client_static_keypair));
```