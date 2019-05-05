**ติดต่อช่าง / ลูกค้า**

![](https://github.com/Meenkonlapat/SOA2019_Group4/blob/master/images/flow3.jpg)

### Description
หลังจากช่างหรือลูกค้าเห็นรายละเอียดและกดcontactเพื่อทำการติดต่อกัน
***
### Detailed Actions 
***
♦ Action : Choose company
* Descriptive
     * `Input` : คลิกเลือกบริษัท 
     *  `Output` : หน้ารายละเอียดบริษัท
* Technical
     * `response success` : รายละเอียดของบริษัทที่เลือก
     * `response fail` : error message "can't get company information"
***
♦ Action : Choose contact
* Descriptive
     * `Input` : คลิกติดต่อ
     *  `Output` : ช่องแชทติดต่อ
* Technical
     * `response success` : message "contact success"
     * `response fail` : error message "contact fail"
***
♦ Action : Choose select
* Descriptive
     * `Input` : คลิกยืนยันเลือกบริษัท
     *  `Output` : ฟอร์มกรอกข้อมูลสำหรับการแจ้งซ่อม
* Technical
     * `response success` : แบบฟอร์มที่ต้องกรอก
     * `response fail` : error message "can't get form information"
***

—> คลิกเลือกการแจ้งซ่อมที่ต้องการ

![](https://lh3.googleusercontent.com/8cMHY_DVDuU0qN2fNEZ0JUsA4s7QTO7mqklxH7Gd5VBZz8xgx1y0IYxPkGxZgkemzSP6jKECh_cJyP-qp9tNbR9kXtC2iAtrZ15sTayC-jwA6Ey2yuuCyEGYSr5i0AD3kPkgCOUVGGQvKKNQGo3I6i7bp1Wi4zrmAQX_Ggr6JlbWmSASez25jYrzUR-6H8aCCQv9QVPij3zcj_bm4Q_drnbXLF6qzKXxCpk20SHx_s1TzDM3eamovLiRoeTOu0Mlxdoni4shSZL2HNfzBY_XFGBRSWhQTGrncIgV9xuaPHARCCwaY7yWL3uwgEilIsRyn0o3h6uol1pr2NKFBS5Q2F-gQFePRL6ZMSCr1HTtLxbw8BsfGpARBhvJ0eo4JGPYofQ4yoEUN2LyoFv7Z-O5lDG8Btg0TJFYO3OAWqfcLy8fRBbK1C0ck-mphrW0kxy3r7aUA51V-s9wAyYsN7qhlPpYd3tb1lnXHhkdHkMEipbh5mJorevTAcdS4aoUi6VlllE5BuwRY8i0n5FSAn4e0HkPdfXxnwdP--iTKGof2JrOZH_wJlGErxh2QqmSTCIQLcBB4do8GFQWGBf9pbKz3YhPgn6KMEVVEXAjdWLVjxQueUTCyP1QesyvBWkpUJ43KHPtcKDvS6cQmObYpI1Tlrt0=w1599-h784-no)

—> คลิกติดต่อ

---------------------------
<table>

<tr>
<th>Event</th><th>End point</th><th>Service</th>
</tr>

<tr>
<td>get all contact</td><td>GET /</td><td>contact</td>
</tr>

<tr>
<td>create new contact</td><td>POST /</td><td>contact</td>
</tr>

<tr>
<td>update new chat message</td><td>PUT /?companyId&customerId</td><td>contact</td>
</tr>

</table>