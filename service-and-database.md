![](https://github.com/Meenkonlapat/SOA2019_Group4/blob/master/images/sevice%20all.jpg)
# **Database**
## เลือก database: mongoDB
### เนื่องจากไม่ต้องมีการสร้าง schema ของ database เหมือน relational database ทำให้เก็บข้อมูลได้อย่างอิสระและมีการเปลี่ยนแปลงแก้ไขเพิ่มเติมได้ง่ายกว่าโดยไม่ต้องไปกระทบกับข้อมูลเดิม
### มีความ scalability ที่มาก ทำให้มีการพัฒนาเพิ่มเติมได้ดีในกรณีที่มีการบริการช่างในรูปแบบอื่นๆเพิ่มเติม
### ถึงแม้ mongoDB จะมีการรองรับ ACID ที่ไม่ดีเท่า relational database แต่ภายในระบบงานนี้ไม่จำเป็นต้องใช้ ACID ที่ซับซ้อนมาก