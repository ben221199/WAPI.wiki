```Java
package nl.ben221199.wapi.tool;

import android.util.Base64;
import org.json.JSONArray;

public class EncryptedClientStaticKeypair{

	public final int type;
	public final byte[] ciphertext;
	public final byte[] random1;
	public final byte[] random2;
	public final byte[] random3;

	public EncryptedClientStaticKeypair(int type,byte[] ciphertext,byte[] random1,byte[] random2,byte[] random3){
		this.type = type;
		this.ciphertext = ciphertext;
		this.random1 = random1;
		this.random2 = random2;
		this.random3 = random3;
	}

	public byte[] decrypt(){
		//TODO Decrypt and return client_static_keypair
	}

	public JSONArray toJSONArray(){
		JSONArray arr = new JSONArray();
		arr.put(this.type);
		arr.put(Base64.encodeToString(this.ciphertext,Base64.NO_PADDING|Base64.NO_WRAP));
		arr.put(Base64.encodeToString(this.random1,Base64.NO_PADDING|Base64.NO_WRAP));
		arr.put(Base64.encodeToString(this.random2,Base64.NO_PADDING|Base64.NO_WRAP));
		arr.put(Base64.encodeToString(this.random3,Base64.NO_PADDING|Base64.NO_WRAP));
		return arr;
	}

	public static EncryptedClientStaticKeypair encrypt(byte[] client_static_keypair){
		//TODO Encrypt client_static_keypair
	}

	public static EncryptedClientStaticKeypair fromJSONArray(JSONArray arr){
		int type = arr.getInt(0);
		byte[] ciphertext = Base64.decode(arr.getString(1),Base64.NO_PADDING|Base64.NO_WRAP);
		byte[] random1 = Base64.decode(arr.getString(2),Base64.NO_PADDING|Base64.NO_WRAP);
		byte[] random2 = Base64.decode(arr.getString(3),Base64.NO_PADDING|Base64.NO_WRAP);
		byte[] random3 = Base64.decode(arr.getString(4),Base64.NO_PADDING|Base64.NO_WRAP);
		return new EncryptedClientStaticKeypair(type,ciphertext,random1,random2,random3);
	}

}
```