JedSet
Clever Crow Consulting LLC

---

![jedsetpresentation01](https://cloud.githubusercontent.com/assets/121151/22184442/3777f120-e0da-11e6-9941-7690ba5493df.png)

---

![jedsetpresentation02](https://cloud.githubusercontent.com/assets/121151/22184468/b1e625e4-e0da-11e6-8326-5aec03319946.png)

---

![jedsetpresentation03](https://cloud.githubusercontent.com/assets/121151/22184455/65fb2af8-e0da-11e6-82cd-0e7c13e0135d.png)

---

![jedsetpresentation04](https://cloud.githubusercontent.com/assets/121151/22184459/7609b14e-e0da-11e6-9369-5880035d36ef.png)

---

![jedsetpresentation05](https://cloud.githubusercontent.com/assets/121151/22184464/8ba96a08-e0da-11e6-8058-7107ce71465b.png)

---

Live Demo
=========

```bash
]546]ddye@corax:MapBox$ pwd
/Users/ddye/Projects/JedSet/MapBox
```

Mutable Data Problem and the InterPlanetary Naming System (ipns)

https://github.com/ipfs/examples/tree/master/examples/ipns

```bash
[504]ddye@corax:JedSet$ ipfs name resolve QmesYARR72Wgmm6TuhW8itcY82jeDr39NyWowteoreTgkb
/ipfs/QmZoqRcfXXVvQBgMWyJUSEy5uwqAodwSdDwRQpAo3Z3qux
```

---

```bash
[503]ddye@corax:JedSet$ dig ipfs.corvusintel.com txt

; <<>> DiG 9.8.3-P1 <<>> ipfs.corvusintel.com txt
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 53351
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 2, ADDITIONAL: 2

;; QUESTION SECTION:
;ipfs.corvusintel.com.		IN	TXT

;; ANSWER SECTION:
ipfs.corvusintel.com.	600	IN	TXT	"dnslink=/ipfs/QmesYARR72Wgmm6TuhW8itcY82jeDr39NyWowteoreTgkb"
```

http://gateway.ipfs.io/ipns/ipfs.corvusintel.com
