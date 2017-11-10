### สิ่งที่ได้เรียนรู้ในครั้งนี้

***

* Path ที่ควรใช้สำหรับการทดสอบคือ app/src/test เพราะหากเป็น app/src/androidTest จะเป็นการทดสอบที่ต้องใช้ Device หรือ Emulator
* jacoco คือสิ่งที่ต้องมีสำหรับ unit test
* ให้แก้ไขไฟล์ใน `build.gradle : app`
* `debug {
            testCoverageEnabled true
        }`
คือส่ิงที่ใช้บันทึกผลของ Coverage
* `jacoco {
    toolVersion = "0.7.4+"
}` คือการระบุ version ของ jacoco
* `task fullCoverageReport(type: JacocoReport)` ใช้สำหรับสร้าง Coverage report
* ใช้คำสั่ง gradlew fullCoverageReport ใน terminal เพื่อทำการสร้าง Report
* สร้างคลาสใหม่ใน Test
* ใช้ `@Test` สำหรับสร้าง Test case ใหม่ๆ ตั้งชื่อฟังก์ชันเป็นการทดสอบและผลลัพธ์ที่จะได้
* `gradlew testDebugUnitTest` ใช้ทดสอบ unit test