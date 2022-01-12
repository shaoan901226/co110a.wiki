# Not16
```CHIP Not16 {
    IN in[16];
    OUT out[16];

    PARTS:
    // Put your code here:
    Not(in=in[0],out=out[0]);
    Not(in=in[1],out=out[1]);
    Not(in=in[2],out=out[2]);
    Not(in=in[3],out=out[3]);
    Not(in=in[4],out=out[4]);
    Not(in=in[5],out=out[5]);
    Not(in=in[6],out=out[6]);
    Not(in=in[7],out=out[7]);
    Not(in=in[8],out=out[8]);
    Not(in=in[9],out=out[9]);
    Not(in=in[10],out=out[10]);
    Not(in=in[11],out=out[11]);
    Not(in=in[12],out=out[12]);
    Not(in=in[13],out=out[13]);
    Not(in=in[14],out=out[14]);
    Not(in=in[15],out=out[15]);}
```
![NOT16](https://user-images.githubusercontent.com/79679538/148476704-c89ff4ed-2976-4d1f-9538-d55ec89a3e4d.JPG)
# And16
```CHIP And16 {
    IN a[16], b[16];
    OUT out[16];

    PARTS:
    // Put your code here:
    And(a=a[0], b=b[0], out=out[0]);
    And(a=a[1], b=b[1], out=out[1]);
    And(a=a[2], b=b[2], out=out[2]);
    And(a=a[3], b=b[3], out=out[3]);
    And(a=a[4], b=b[4], out=out[4]);
    And(a=a[5], b=b[5], out=out[5]);
    And(a=a[6], b=b[6], out=out[6]);
    And(a=a[7], b=b[7], out=out[7]);
    And(a=a[8], b=b[8], out=out[8]);
    And(a=a[9], b=b[9], out=out[9]);
    And(a=a[10], b=b[10], out=out[10]);
    And(a=a[11], b=b[11], out=out[11]);
    And(a=a[12], b=b[12], out=out[12]);
    And(a=a[13], b=b[13], out=out[13]);
    And(a=a[14], b=b[14], out=out[14]);
    And(a=a[15], b=b[15], out=out[15]);}
```
![AND16](https://user-images.githubusercontent.com/79679538/148476719-2a1fc488-f850-4712-b98f-4e9ee818f953.JPG)
# Or16
```CHIP Or16 {
    IN a[16], b[16];
    OUT out[16];

    PARTS:
    // Put your code here:
    Or(a=a[0], b=b[0], out=out[0]);
    Or(a=a[1], b=b[1], out=out[1]);
    Or(a=a[2], b=b[2], out=out[2]);
    Or(a=a[3], b=b[3], out=out[3]);
    Or(a=a[4], b=b[4], out=out[4]);
    Or(a=a[5], b=b[5], out=out[5]);
    Or(a=a[6], b=b[6], out=out[6]);
    Or(a=a[7], b=b[7], out=out[7]);
    Or(a=a[8], b=b[8], out=out[8]);
    Or(a=a[9], b=b[9], out=out[9]);
    Or(a=a[10], b=b[10], out=out[10]);
    Or(a=a[11], b=b[11], out=out[11]);
    Or(a=a[12], b=b[12], out=out[12]);
    Or(a=a[13], b=b[13], out=out[13]);
    Or(a=a[14], b=b[14], out=out[14]);
    Or(a=a[15], b=b[15], out=out[15]);}
```
![OR16](https://user-images.githubusercontent.com/79679538/148476732-94833360-f6c8-49ec-8320-7074565b3194.JPG)
# Mux16
```CHIP Mux16 {
    IN a[16], b[16], sel;
    OUT out[16];

    PARTS:
    // Put your code here:
    Mux(a=a[0], b=b[0], sel=sel, out=out[0]);
    Mux(a=a[1], b=b[1], sel=sel, out=out[1]);
    Mux(a=a[2], b=b[2], sel=sel, out=out[2]);
    Mux(a=a[3], b=b[3], sel=sel, out=out[3]);
    Mux(a=a[4], b=b[4], sel=sel, out=out[4]);
    Mux(a=a[5], b=b[5], sel=sel, out=out[5]);
    Mux(a=a[6], b=b[6], sel=sel, out=out[6]);
    Mux(a=a[7], b=b[7], sel=sel, out=out[7]);
    Mux(a=a[8], b=b[8], sel=sel, out=out[8]);
    Mux(a=a[9], b=b[9], sel=sel, out=out[9]);
    Mux(a=a[10], b=b[10], sel=sel, out=out[10]);
    Mux(a=a[11], b=b[11], sel=sel, out=out[11]);
    Mux(a=a[12], b=b[12], sel=sel, out=out[12]);
    Mux(a=a[13], b=b[13], sel=sel, out=out[13]);
    Mux(a=a[14], b=b[14], sel=sel, out=out[14]);
    Mux(a=a[15], b=b[15], sel=sel, out=out[15]);}
```
![MUX16](https://user-images.githubusercontent.com/79679538/148476758-be1f171c-cc1c-4d7a-8e5c-3fe295199d4b.JPG)
# Or8Way
```
CHIP Or8Way {
    IN in[8];
    OUT out;

    PARTS:
    // Put your code here:
    Or(a=in[0], b=in[1], out=or01);
    Or(a=in[2], b=in[3], out=or02);
    Or(a=in[4], b=in[5], out=or03);
    Or(a=in[6], b=in[7], out=or04);
    Or(a=or01, b=or02, out=or05);
    Or(a=or03, b=or04, out=or06);
    Or(a=or05, b=or06, out=out);}
```
![Or8Way](https://user-images.githubusercontent.com/79679538/148476774-9e176140-5d3d-4036-b882-fb15503a90ab.JPG)
# Mux4Way16
```CHIP Mux4Way16 {
    IN a[16], b[16], c[16], d[16], sel[2];
    OUT out[16];

    PARTS:
    // Put your code here:
    Mux16(a=a, b=b, sel=sel[0], out=mux01);
    Mux16(a=c, b=d, sel=sel[0], out=mux02);
    Mux16(a=mux01, b=mux02, sel=sel[1], out=out);}
```
![Mux4Way16](https://user-images.githubusercontent.com/79679538/148476791-f32f0796-126b-472b-807a-ef9b4bf1083b.JPG)
# Mux8Way16
```CHIP Mux8Way16 {
    IN a[16], b[16], c[16], d[16],
       e[16], f[16], g[16], h[16],
       sel[3];
    OUT out[16];

    PARTS:
    // Put your code here:
    Mux16(a=a, b=b, sel=sel[0], out=mux01);
    Mux16(a=c, b=d, sel=sel[0], out=mux02);
    Mux16(a=e, b=f, sel=sel[0], out=mux03);
    Mux16(a=g, b=h, sel=sel[0], out=mux04);
    Mux16(a=mux01, b=mux02, sel=sel[1], out=mux05);
    Mux16(a=mux03, b=mux04, sel=sel[1], out=mux06);
    Mux16(a=mux05, b=mux06, sel=sel[2], out=out);}
```
![Mux8Way16](https://user-images.githubusercontent.com/79679538/148476797-f827de49-6bae-4cff-8a88-13bf2bf209e1.JPG)
# DMux4Way
```CHIP DMux4Way {
    IN in, sel[2];
    OUT a, b, c, d;

    PARTS:
    // Put your code here:
    DMux(in=in, sel=sel[1], a=dmux1, b=dmux2);
    DMux(in=dmux1, sel=sel[0], a=a, b=b);
    DMux(in=dmux2, sel=sel[0], a=c, b=d);}
```
![DMux4Way](https://user-images.githubusercontent.com/79679538/148476826-ff69cec1-8937-4a2e-8ec7-d89382ef39dc.JPG)
# DMux8Way
```CHIP DMux8Way {
    IN in, sel[3];
    OUT a, b, c, d, e, f, g, h;

    PARTS:
    // Put your code here:
    DMux(in=in, sel=sel[2], a=abcd, b=efgh);
    DMux(in=abcd, sel=sel[1], a=ab, b=cd);
    DMux(in=efgh, sel=sel[1], a=ef, b=gh);
    DMux(in=ab, sel=sel[0], a=a, b=b);
    DMux(in=cd, sel=sel[0], a=c, b=d);
    DMux(in=ef, sel=sel[0], a=e, b=f);
    DMux(in=gh, sel=sel[0], a=g, b=h);}
```
![DMux8Way](https://user-images.githubusercontent.com/79679538/148476830-36080663-ef53-4f0d-ad96-43a1673f7eb7.JPG)
# 迪摩根定理&7段顯示器(18號)
![AnyConv com__IMG_2149 (2)](https://user-images.githubusercontent.com/79679538/149085705-71a365af-ecce-443d-ae3a-156b94323341.jpg)
