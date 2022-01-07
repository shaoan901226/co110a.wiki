# NOT

```CHIP Not {
    IN in;
    OUT out;

    PARTS:
    // Put your code here:
    Nand(a=in, b=in, out=out);}
```
![NOT](https://user-images.githubusercontent.com/79679538/148476392-bbe2899f-00cd-49e7-ab5e-1281a06de8bd.JPG)


# AND
```CHIP And {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
    Nand(a=a, b=b, out=ab);
    Not(in=ab, out=out);}
```
![AND](https://user-images.githubusercontent.com/79679538/148476419-42220f8f-6be5-4da0-8768-9a5c272b5ddb.JPG)
# OR
```CHIP Or {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
    Not(in=a, out=ia);
    Not(in=b, out=ib);
    Nand(a=ia, b=ib, out=out);}
```
![OR](https://user-images.githubusercontent.com/79679538/148476424-215af473-ebcd-44b9-8f26-a45e31ed3c08.JPG)
# XOR
```CHIP Xor {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
    Not(in=a, out=ia);
    Not(in=b, out=ib);
    And(a=a, b=ib, out=aa);
    And(a=ia, b=b, out=bb);
    Or(a=aa, b=bb, out=out);    }
```
![XOR](https://user-images.githubusercontent.com/79679538/148476563-7d63d5de-fd82-49a0-952d-ce608194a06a.JPG)
# MUX
```CHIP Mux {
    IN a, b, sel;
    OUT out;

    PARTS:
    // Put your code here:
    Not(in=sel, out=isel);
    And(a=a, b=isel, out=aa);
    And(a=b, b=sel, out=bb);
    Or(a=aa, b=bb, out=out);}
```
![MUX](https://user-images.githubusercontent.com/79679538/148476574-b1229434-45e0-490f-bde1-480bcda8ab67.JPG)

# DMUX
```CHIP DMux {
    IN in, sel;
    OUT a, b;

    PARTS:
    // Put your code here:
    Not(in=sel, out=isel);
    And(a=in, b=isel, out=a);
    And(a=in, b=sel, out=b);}
```
![DMUX](https://user-images.githubusercontent.com/79679538/148476571-88f725fe-bd75-474b-b1fe-65b799c81c62.JPG)