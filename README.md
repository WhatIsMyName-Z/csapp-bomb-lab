# CS:APP Bomb Lab

## Phase 1

### ขั้นตอนและแนวคิดในการวิเคราะห์

```
mov    $0x402400,%esi
call   0x401338 <strings_not_equal>
test   %eax,%eax
je     0x400ef7 <phase_1+23>
call   0x40143a <explode_bomb>
```

- `rdi` คือ input ที่เราพิมพ์ ส่วน `mov $0x402400,%esi` ตั้ง argument ตัวที่ 2 ให้ชี้ไปที่ string ในโปรแกรม
- `strings_not_equal` คืน 0 เมื่อ string ทั้งสองตัวเหมือนกัน
- `test %eax,%eax` ทำให้ ZF = 1 เมื่อ eax = 0 แล้ว `je` จะกระโดดข้าม `explode_bomb`
- **เงื่อนไข:** input ต้องตรงกับ string ที่ `0x402400`

### คำสั่ง GDB

```
(gdb) disassemble phase_1
(gdb) x/s 0x402400
0x402400: "Border relations with Canada have never been better."
```

`x/s` แสดง string ที่ address นั้น ผลที่ได้คือคำตอบของด่านนี้

### รหัสลับและผลการทดสอบ

```
Border relations with Canada have never been better.
```

ผ่านเพราะ string ตรงกันทุกตัวอักษร `strings_not_equal` จึงคืน 0 และ `je` กระโดดข้ามระเบิดไป

ผลการทดสอบ: `Phase 1 defused. How about the next one?`

---

## Phase 2

### ขั้นตอนและแนวคิดในการวิเคราะห์

```
call   0x40145c <read_six_numbers>
cmpl   $0x1,(%rsp)
je     0x400f30 <phase_2+52>
call   0x40143a <explode_bomb>
...
mov    -0x4(%rbx),%eax
add    %eax,%eax
cmp    %eax,(%rbx)
je     0x400f25 <phase_2+41>
call   0x40143a <explode_bomb>
add    $0x4,%rbx
cmp    %rbp,%rbx
jne    0x400f17 <phase_2+27>
```

- `read_six_numbers` อ่านตัวเลข 6 ตัวเก็บเป็น array ที่ `(%rsp)`
- `cmpl $0x1,(%rsp)` → ตัวแรกต้องเท่ากับ 1
- ใน loop: `eax = ตัวก่อนหน้า` แล้ว `add %eax,%eax` คือคูณ 2 จากนั้นเช็คว่าตัวปัจจุบันเท่ากับ eax หรือไม่ `rbx` เลื่อนทีละ 4 byte (int 1 ตัว)
- **เงื่อนไข:** `a[0] = 1` และ `a[i] = 2 × a[i-1]`

### คำสั่ง GDB

```
(gdb) disassemble phase_2
(gdb) x/s 0x4025c3
0x4025c3: "%d %d %d %d %d %d"
(gdb) break *0x400f0a
(gdb) x/6dw $rsp
```

- `x/s 0x4025c3` แสดง format ของ `sscanf` ใน `read_six_numbers` บอกว่าต้องใส่ตัวเลข 6 ตัว
- `x/6dw $rsp` แสดงตัวเลข 6 ตัวที่อ่านเข้ามา ใช้ยืนยันว่า array อยู่ที่ stack

### รหัสลับและผลการทดสอบ

```
1 2 4 8 16 32
```

ผ่านเพราะตัวแรกเป็น 1 และแต่ละตัวเป็น 2 เท่าของตัวก่อนหน้า

ผลการทดสอบ: `That's number 2.  Keep going!`

---

## Phase 3

### ขั้นตอนและแนวคิดในการวิเคราะห์

```
mov    $0x4025cf,%esi
call   __isoc99_sscanf
cmp    $0x1,%eax
jg     0x400f6a
cmpl   $0x7,0x8(%rsp)
ja     0x400fad              ; ระเบิด
mov    0x8(%rsp),%eax
jmp    *0x402470(,%rax,8)
mov    $0xcf,%eax            ; case 0
...
cmp    0xc(%rsp),%eax
je     0x400fc9
call   0x40143a <explode_bomb>
```

- รับตัวเลข 2 ตัว คือ x และ y
- `cmpl $0x7` + `ja` (เปรียบเทียบแบบ unsigned) → x ต้องอยู่ในช่วง 0–7
- `jmp *0x402470(,%rax,8)` คือ switch โดยกระโดดไปที่ address ในตาราง ตำแหน่ง `0x402470 + 8x`
- แต่ละ case ตั้งค่า eax ไม่เท่ากัน แล้วเช็คว่า y = eax
- **เงื่อนไข:** 0 ≤ x ≤ 7 และ y ต้องเท่ากับค่าของ case x

### คำสั่ง GDB

```
(gdb) x/s 0x4025cf
0x4025cf: "%d %d"
(gdb) x/8gx 0x402470
0x402470: 0x0000000000400f7c  0x0000000000400fb9
0x402480: 0x0000000000400f83  0x0000000000400f8a
0x402490: 0x0000000000400f91  0x0000000000400f98
0x4024a0: 0x0000000000400f9f  0x0000000000400fa6
```

- `x/s 0x4025cf` บอกว่าต้องใส่ตัวเลข 2 ตัว
- `x/8gx 0x402470` แสดงตาราง jump 8 ช่อง ช่องแรก (x = 0) ชี้ไปที่ `0x400f7c` ซึ่งคือคำสั่ง `mov $0xcf,%eax` ดังนั้น y = 0xcf = 207

### รหัสลับและผลการทดสอบ

```
0 207
```

ผ่านเพราะ x = 0 อยู่ในช่วง 0–7 และกระโดดไป case ที่ตั้ง eax = 207 ซึ่งตรงกับ y

ผลการทดสอบ: `Halfway there!`

---

## Phase 4

### ขั้นตอนและแนวคิดในการวิเคราะห์

```
cmp    $0x2,%eax
jne    0x401035              ; ระเบิด
cmpl   $0xe,0x8(%rsp)
jbe    0x40103a
mov    $0xe,%edx
mov    $0x0,%esi
mov    0x8(%rsp),%edi
call   0x400fce <func4>
test   %eax,%eax
jne    0x401058              ; ระเบิด
cmpl   $0x0,0xc(%rsp)
je     0x40105d
```

- รับตัวเลข 2 ตัว x และ y โดย x ต้อง ≤ 14
- เรียก `func4(x, 0, 14)` แล้วผลต้องเป็น 0 และ y ต้องเท่ากับ 0
- `func4` ทำงานคล้าย binary search: หา `mid = (0 + 14) / 2 = 7` ถ้า `mid == x` จะคืน 0 ทันที
- **เงื่อนไข:** `func4(x, 0, 14) = 0` และ y = 0

### คำสั่ง GDB

```
(gdb) disassemble phase_4
(gdb) disassemble func4
(gdb) break *0x40104d
(gdb) p $eax
```

- `disassemble func4` ใช้ดู logic ของ recursion
- break หลัง `call func4` แล้ว `p $eax` เพื่อดูค่าที่ func4 คืนกลับ เมื่อใส่ x = 7 ได้ eax = 0

### รหัสลับและผลการทดสอบ

```
7 0
```

ผ่านเพราะ x = 7 เท่ากับ mid แรกพอดี `func4` จึงคืน 0 และ y = 0

ผลการทดสอบ: `So you got that one.  Try this one.`

---

## Phase 5

### ขั้นตอนและแนวคิดในการวิเคราะห์

```
call   0x40131b <string_length>
cmp    $0x6,%eax
...
movzbl (%rbx,%rax,1),%ecx
and    $0xf,%edx
movzbl 0x4024b0(%rdx),%edx
mov    %dl,0x10(%rsp,%rax,1)
...
mov    $0x40245e,%esi
lea    0x10(%rsp),%rdi
call   0x401338 <strings_not_equal>
```

- input ต้องยาว 6 ตัวอักษร
- แต่ละตัวอักษรเอาแค่ 4 bit ล่าง (`and $0xf`) ไปใช้เป็น index ของตารางที่ `0x4024b0` เพื่อสร้าง string ใหม่
- string ใหม่ต้องเท่ากับ string ที่ `0x40245e`
- **เงื่อนไข:** `table[input[i] & 0xf]` ต้องเรียงออกมาเป็นคำเป้าหมาย

### คำสั่ง GDB

```
(gdb) x/s 0x4024b0
0x4024b0 <array.3449>: "maduiersnfotvbylSo you think you can stop the bomb with ctrl-c, do you?"
(gdb) x/s 0x40245e
0x40245e: "flyers"
```

- ตารางที่ใช้คือ 16 ตัวแรก `maduiersnfotvbyl` (index 0–15)
- คำเป้าหมายคือ `flyers` เมื่อหา index ได้: f = 9, l = 15, y = 14, e = 5, r = 6, s = 7
- จากนั้นเลือกตัวอักษรที่ 4 bit ล่างตรงกับ index: `i` (0x69), `o` (0x6f), `n` (0x6e), `e` (0x65), `f` (0x66), `g` (0x67)

### รหัสลับและผลการทดสอบ

```
ionefg
```

ผ่านเพราะเมื่อแปลงผ่านตารางแล้วได้ `flyers` ตรงกับ string เป้าหมาย

ผลการทดสอบ: `Good work!  On to the next...`

---

## Phase 6

### ขั้นตอนและแนวคิดในการวิเคราะห์

- รับตัวเลข 6 ตัว แต่ละตัวต้องอยู่ในช่วง 1–6 (`sub $0x1` + `cmp $0x5` + `jbe`) และห้ามซ้ำกัน (loop ซ้อนที่ `cmp %eax,0x0(%rbp)` + `jne`)
- แปลงทุกตัวเป็น `7 - x` (`mov $0x7,%ecx` → `sub (%rax),%edx`)
- ใช้ตัวเลขเป็นลำดับในการเลือก node ของ linked list ที่เริ่มที่ `0x6032d0` แล้วต่อ list ใหม่ตามลำดับนั้น
- ตรวจว่า list ใหม่เรียงจาก **มากไปน้อย** (`cmp %eax,(%rbx)` + `jge`)
- **เงื่อนไข:** ลำดับ node หลังแปลง `7 - x` ต้องเรียงค่าจากมากไปน้อย

### คำสั่ง GDB

```
(gdb) disassemble phase_6
(gdb) x/12gx 0x6032d0
0x6032d0 <node1>: 0x000000010000014c  0x00000000006032e0
0x6032e0 <node2>: 0x00000002000000a8  0x00000000006032f0
0x6032f0 <node3>: 0x000000030000039c  0x0000000000603300
0x603300 <node4>: 0x00000004000002b3  0x0000000000603310
0x603310 <node5>: 0x00000005000001dd  0x0000000000603320
0x603320 <node6>: 0x00000006000001bb  0x0000000000000000
```

- 4 byte ล่างของแต่ละ node คือค่า: node1 = 332, node2 = 168, node3 = 924, node4 = 691, node5 = 477, node6 = 443
- ช่องที่สองคือ pointer ไป node ถัดไป
- เรียงจากมากไปน้อย: node 3, 4, 5, 6, 1, 2
- แปลงกลับด้วย `7 - x`: 4, 3, 2, 1, 6, 5

### รหัสลับและผลการทดสอบ

```
4 3 2 1 6 5
```

ผ่านเพราะหลังแปลงเป็น `7 - x` จะได้ลำดับ node 3, 4, 5, 6, 1, 2 ซึ่งเรียงค่าจากมากไปน้อย

ผลการทดสอบ: `Congratulations! You've defused the bomb!`