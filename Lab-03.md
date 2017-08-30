### Lab 03 : Building View MVC

***

## สรุปสิ่งที่ควรรู้ในเรื่อง MVC


**MVC** = **M**odel **V**iew **C**ontroller

* **M**odel = ส่วนแสดงข้อมูล, Database, คลาสจำพวก Getter Setter
* **V**iew
    * การนำข้อมูลจาก Model มาแสดงผล, View ไม่แสดงด้วยตนเอง (View มีหน้าที่แสดงผล แต่ไม่ใช่คนตัดสินใจว่าจะแสดงเมื่อไร)
    * View ทุกตัว Extend มาจาก Class ที่ชื่อว่า View โดยมีโครงสร้างเป็น Tree (มี Root Node แล้วค่อยๆหา แล้วจึง Render)
    * เป็นสาเหตุที่ไม่ควรสร้าง Layout ซ้อนกันเกิน 3 ชั้น เพราะจะมี Hierachy ที่ซับซ้อนเกินไปและเปลืองทรัพยากรเครื่อง
* **C**ontroller = ตัวดักจับ Event หรือ Action ต่างๆจากผู้ใช้งาน เพื่อเปลี่ยนแปลง Model และให้ View เปลี่ยนการแสดงผล

* สาเหตุที่ต้องทำเป็น MVC เพราะ การทำเป็นไฟล์เดียว หากเป็นโปรเจคขนาดใหญ่จะมีความซับซ้อนเกินไปและการแก้ไขหรือเปลี่ยนแปลงจะลำบากและยุ่งยากมาก (ให้นึกว่าถ้าหนึ่งไฟล์มี Code สัก 10,000 บรรทัด การจะแก้ไขหรือเพิ่ม Feature อะไรสักอย่างนั้นจะลำบากมากและแทบเป็นไปไม่ได้เลย)

* ใน Android Studio ให้ไปที่ Tools>Android>Layout Inspector จะปรากฏ Application ที่ทำงานงานอยู่ เลือก Layout ที่ต้องการตรวจสอบและกด OK จะปรากฏ UI ขึ้นมารวมถึง Element ของมัน

* Application ใน Android จะมีการ Refresh Frame 60 Frame ต่อ 1 วินาที และมีการใช้ Thread ในการดำเนินคำสั่ง (นี่เป็น Synchronous Techniques)

* บางครั้งเกิด Blocking Operation เช่น Application not responding หรือการทำงานแม้ Application ปิดตัวไปแล้ว ดังนั้นจึงมี Background Thread เพื่อใช้ทำงานโปรแกรมเบื้องหลัง Main Thread (นี่เป็น Asynchronous Techniques)

* ใน Android Oreo จะมีปัญหา Background Thread คือ หากมีการทำงานเบื้องหลังนานเกิน ระบบจะ Terminate (ตัดการทำงานเบื้องหลังทิ้ง)

* Android View
    * Widgets = ส่วนที่ผู้ใช้เห็นและแสดงบนหน้าจอ
    * Container Views = เป็นกลุ่มของ Views จะไม่แสดงบนหน้าจอ

* ใน Layout การใส่ String ใน Text ควรใช้เป็นตัวแปร String มากกว่าการ Hard Code เพราะหากมีการใช้ภาษาหลายภาษา จะต้องทำ Layout มากกว่าหนึ่ง Layout ดังนั้นควรสร้าง string.xml

* คลิ๊กขวาที่หน้าจอ Class จะพบว่าสามารถ Generate Code จำพวก Constructor, Getter and Setter ได้

* ลอง Search ใน Google ว่า Awesome Android UI หรือ Android Arsenal จะได้รูปแบบ Effect UI ที่สวยงาม