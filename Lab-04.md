
### Lab 04 : Intent and Filter / Listview and Reclerview

***

**สรุปสิ่งที่ควรรู้ในสัปดาห์นี้**

* จากสัปดาห์ที่แล้ว สาเหตุที่คะแนน Good Code หลายคนเป็น 0 เนื่องจากทำผิดหลักการ MVC โดยเราไม่ควรเก็บค่า(จุด)เอาไว้ในส่วนของ View แต่ให้เก็บไว้ใน Model
* Intent คือ การเปิดหน้า Activities หน้าถัดไป (จากเดิมที่ App มีเพียงหน้าเดียว เราจะทำให้มีหลายหน้าได้)
* Intent intent = new Intent(MainActivity.this, SecondActivity.class); คือคำสั่งใช้ในการสร้าง Intent ใหม่ และระบุปลายทางได้ เช่น ในโค้ดนี้คือการนำจาก MainActivity ไป SecondActivity
* สิ่งสำคัญคืออย่าลืม Override คำสั่งดังกล่าวใน setOnClickListener ด้วย
* ถ้าคิดจะย้อนกลับไปยัง Activity ก่อนหน้า อย่าสร้าง Intent ใหม่ทับ เพราะป็นการสร้าง Activity ใหม่เรื่อยๆและอาจเกิดปัญหา Memory Leak ได้
ดังนั้นเราควรใช้ finish() แทน
* Intent สามารถใช้ในการส่งค่าที่ต้องการได้ด้วยคำสั่ง 
`intent.putExtra("xValue", t);`
โดย t เป็นค่าที่ต้องการ และรับค่าด้วยคำสั่ง
`getIntent().getIntExtra("xValue", 0);` 
ที่ใส่ 0 เพื่อกำหนดค่า Default)
* Serializable คือการส่งค่า Object ข้าม Activities โดยใช้ Java
* Parcelable คือการส่งค่า Object ข้าม Activities ต่างจาก Serializable ตรงที่จะไม่ Copy แต่จะอ่านค่าแทน

เพิ่มเติม
* Ctrl + spacebar ใน Android Studio จะทำการ generate โค้ดที่สำคัญบางส่วนได้ เช่น @Override