**แจ้งซ่อม**

![](https://github.com/Meenkonlapat/SOA2019_Group4/blob/master/images/1jpg.jpg)
### Description
ลูกค้าชื่อนายบอย เข้าไปหน้าเว็บ ก็จะมีรายชื่อบริษัทขึ้นมา แล้วก็เลือกบริษัทที่ต้องการ หลังจากเลือกบริษัทที่ต้องการแล้ว ก็กรอกข้อมมูลและปัญหาเพื่อทำการแจ้งซ่อม พอกรอกเสร็จก็กดปุ่มคอนเฟริม 
***
### Detailed Actions 
***
♦ Action : Get List Company

* GET /

**รูปแบบของ response**
    
    [{
        companyId : String,
        companyName : String,
        companyDescription : String,
        companyCategory : String,
        companyAddress: String,
        companyLogo: String,
        companyPictures: []
    }, ...]

♦ Action : Get List Request

* GET /

**รูปแบบของ response**

    [{
        requestId: String,
        customer: {
            id : String,
            name : String,
            address : String
        },
        company:
        {
            id: String,
            name: String,
            address: String
        },
        status: String,
        title: String,
        description: String,
        bill: [{
            detail: String,
            price: Number
        }]
    }, ...]

♦ Action : Add New Request

* POST /

**รูปแบบของ response**

    {
        requestId: String,
        customer: {
            id : String,
            name : String,
            address : String
        },
        company:
        {
            id: String,
            name: String,
            address: String
        },
        status: String,
        title: String,
        description: String,
        bill: [{
            detail: String,
            price: Number
        }]
    }

—> เลือกบริษัทที่ต้องการจะแจ้ง

![](https://www.img.live/images/2019/05/06/162f33.png)
``
—> บริษัทแสดงรายละเอียด คลิกที่แจ้งซ่อม(Request)

![](https://www.img.live/images/2019/05/06/25ca77.png)

—> กรอกข้อมูลเกี่ยวกับการซ่อม

![](https://www.img.live/images/2019/05/06/30532c.png)

—> แสดงสถานะการแจ้งซ่อม

![](https://www.img.live/images/2019/05/06/422438.png)

-----------------------------
<table>
<tr>
<th>Event</th><th>End point</th><th>Service</th>
</tr>

<tr>
<td>get all company</td><td>GET /</td><td>company</td>
</tr>

<tr>
<td>get company information</td><td>GET /:id</td><td>company</td>
</tr>

<tr>
<td>add new request</td><td>POST /</td><td>request</td>
</tr>

<tr>
<td>get request</td><td>GET /</td><td>request</td>
</tr>

</table>

***

