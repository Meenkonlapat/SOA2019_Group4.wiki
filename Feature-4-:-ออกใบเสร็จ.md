**ออกใบเสร็จ**

![](https://github.com/Meenkonlapat/SOA2019_Group4/blob/master/images/4.jpg)

### Detailed Actions 
ช่างทำการกรอกใบเสร็จ ว่ามีรายละเอียดไรต้องใช้บ้าง กรอกรายละเอียด กับราคาลงใบเสร็จ แล้วกดคอนเฟริม
***
♦ Action : Update Bill Request

* PUT /:id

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

♦ Action : Get Bill Request

* GET /:id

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


—> เขียนใบเสร็จ ราคาค่าซ่อม

![](https://www.img.in.th/images/e8ceb9bb6b3e0f73c5794abe515ab333.png)

—> คลิก "Confirm" 

![](https://www.img.in.th/images/67a9958728bb7c9035240eff12358093.png)

—> แสดงสถานะที่เปลี่ยนไป

![](https://www.img.in.th/images/7efb6e3f6035ea8ce0fe84f4aa03408e.png)

—> ลูกค้าคลิก "Download"

![](https://www.img.in.th/images/a87de0999a0df794a378a5ce833b7e05.png)

—> ลูกค้าคลิก "Confirm"

![](https://www.img.in.th/images/62816e15e7d84c0eda422686b72a363b.png)

—> แสดง "Bill" ที่ Download มา

![](https://www.img.in.th/images/d053e4bc427820fdc85482e09ccccb29.png)


------------------------

<table>

<tr>
<th>Event</th><th>End point</th><th>Service</th>
</tr>

<tr>
<td>update bill</td><td>PUT /:id/bill</td><td>request</td>
</tr>

<tr>
<td>update request status</td><td>PUT /:id/status</td><td>request</td>
</tr>

</table>