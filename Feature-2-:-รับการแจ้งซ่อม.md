**รับการแจ้งซ่อม**

![](https://github.com/Meenkonlapat/SOA2019_Group4/blob/master/images/2.jpg)
### Description
นายช่างเข้าเว็บมา เจอรายการการแจ้งซ่อม แล้วคลิกเลือกรายการที่มีการแจ้งซ่อมเข้ามา แล้วจะเห็น รายละเอียดการแจ้งซ่อม ไปติดต่อลูกค้าเพื่อตกลงจะรับซ่อม
***
### Detailed Actions 
***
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

♦ Action : Update Bill

* PUT /:id/bill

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

♦ Action : Update Status

* PUT /:id/status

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

***

—> คลิกเลือกการแจ้งซ่อม

![](https://www.img.live/images/2019/05/06/139064.png)

—> แสดง Details การแจ้งซ่อม

![](https://www.img.live/images/2019/05/06/26e000.png)

—> กด "Chat" เพื่อดูรายละเอียดแชท

![](https://www.img.live/images/2019/05/06/3a6b66.png)

—> กด "Edit" เพื่อรับการแจ้งซ่อม และใส่รายละเอียดให้ลูกค้า

![](https://www.img.live/images/2019/05/06/7b5298.png)

-------------------

<table>

<tr>
<th>Event</th><th>End point</th><th>Service</th>
</tr>

<tr>
<td>get requests informaton</td><td>GET /:id</td><td>request</td>
</tr>

<tr>
<td>update status</td><td>PUT /:id/status</td><td>request</td>
</tr>

<tr>
<td>add bill information</td><td>PUT /:id/bill</td><td>request</td>
</tr>

</table>