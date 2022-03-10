Welcome to the foreign-structures wiki!

Convert strings such as this
```java
public final static String ETHHDR = """
		native struct {
			byte dst[6];  /* destination eth addr */
			byte src[6];  /* source ether addr    */
			int16 type;   /* packet type ID field */
		}
		""";
```
to `MemoryLayouts` such as this
```java
public final static GroupLayout ETHHDR_LAYOUT = structLayout(
		sequenceLayout(6, valueLayout(8, nativeOrder())).withName("dst"),
		sequenceLayout(6, valueLayout(8, nativeOrder())).withName("src"),
		valueLayout(16, BIG_ENDIAN).withName("type")
);
```
or as input this
```java
public final static String IP4 = """
		native struct ip4 {
			int8 	ihl:4,
					version:4;
			int8 	tos;
			int16	tot_len;
			int16	id;
			int16	frag_off;
			int8	ttl;
			int8	protocol;
			int16	check;
			int32	saddr;
			int32	daddr;
		}
		""";
```
using a call
```java
public final static GroupLayout IP4_STRUCT = Struct.global().ofGroup(Test1.IP4);
```
to this equivalent
```java
public final static GroupLayout IP4_EQUIVALENT = structLayout(
		valueLayout(4, BIG_ENDIAN).withName("ihl"),
		valueLayout(4, BIG_ENDIAN).withName("version"),
		valueLayout(8, BIG_ENDIAN).withName("tos"),
		valueLayout(16, BIG_ENDIAN).withName("tot_len"),
		valueLayout(16, BIG_ENDIAN).withName("id"),
		valueLayout(16, BIG_ENDIAN).withName("frag_off"),
		valueLayout(8, BIG_ENDIAN).withName("ttl"),
		valueLayout(8, BIG_ENDIAN).withName("protocol"),
		valueLayout(16, BIG_ENDIAN).withName("check"),
		valueLayout(32, BIG_ENDIAN).withName("saddr"),
		valueLayout(32, BIG_ENDIAN).withName("daddr")
);
```