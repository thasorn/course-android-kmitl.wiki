
### Lab 01 : Introduction to Android
***


## สรุปสิ่งที่ควรรู้ในการใช้ Android Studio

1. ในการสร้าง Project ใหม่ การใส่ชื่อในช่อง Application Name และ Company Domain จะเป็นการสร้างชื่อ Package โดยอัตโนมัติ
   เช่น หาก Application Name คือ My Application และ Company Domain คือ first.lab จะได้ Package Name เป็น 
   lab.first.myapplication
2. Include C++ support สามารถใช้ได้ในกรณีที่ต้องการใช้ภาษา C++ ในการคำนวณหรือประมวลผลปัญหาที่ต้องใช้ความเร็ว
3. Minimum SDK ในปัจจุบันควรใช้ API 15 : Android 4.0.3 (IceCreamSandwich) ทั้งนี้ขึ้นอยู่กับความต้องการของผู้พัฒนาและลูกค้า
   หากผู้ใช้ไม่ทราบว่าควรใช้ Version ใด สามารถขอความช่วยเหลือโดยกดที่ปุ่ม Help me choose จะปรากฏสถิติการใช้งานของ Version Android
4. การทดลอง Run Application สามารถทำได้ 2 วิธี คือ การ Run ผ่านโทรศัพท์มือถือซึ่งใช้ระบบปฏิบัติการ Android โดยต้องมีพื้นที่ Hard disk
   อย่างน้อย 8 GB และ มากกว่า 16 GB ในขั้นแนะนำ
   
## รวมคำสั่งที่ใช้บ่อยและลำดับขั้นตอนที่ควรรู้ในการ Upload งานขึ้น GitHub

1. touch .gitignore = คำสั่งเริ่มต้นกรองไฟล์ที่ไม่ต้องการ
2. git add .gitignore = การใส่ไฟล์ .gitignore ลงเพื่อทำการกรองไฟล์ที่ไม่ต้องการ
3. git status = แสดงสถานะไฟล์ใน git ปัจจุบัน (ต้องไม่เห็นไฟล์ซึ่งไม่ต้องการที่ทำการ ignore ไป)
4. git add [ชื่อ project] = การ add project
5. git commit = การ commit Project
6. git pull origin [ชื่อ branch หรือ master] = การเรียกไฟล์เก่าซึ่งอยู่บน Git
7. git push origin [ชื่อ branch หรือ master] = การ upload ไฟล์สู่ git อย่างสมบูรณ์

หมายเหตุ : การ Upload ไฟล์สู่ Git ครั้งแรกจะต้องทำการระบุข้อมูลส่วนตัว (Emailและชื่อ) ก่อนโดยจะมีคำสั่งระบุให้

## รวมคำสั่ง shell script ที่ใช้บ่อย

* clear = การล้างหน้าจอ
* rm = delete ไฟล์ใน local
* git rm [file ที่จะลบ or directory] -r = delete ไฟล์บน git
* git reset [fileที่จะreset] = ทำให้สถานะเขียวกลับไปเป็นแดง (การ Reset การกระทำก่อนหน้า)
* cd [directory] = เข้าสู่ directory ที่ระบุ
* .. = ออก directory ปัจจุบัน
* dir = แสดงไฟล์ที่มีอยู่ใน directory นั้นๆ
* mkdir = สร้าง directory ใหม่ขึ้นหมา

## รวมคำสั่งใน vim ที่ควรรู้

* vim [filename] เพื่อเริ่มต้น
* กด i เพื่อ insert ของใส่เข้าไปหรือแก้ไขไฟล์
* กด esc เพื่อหยุด insert
* กด :q เพื่อออก
* กด :wq เพื่อบันทึกและ save
