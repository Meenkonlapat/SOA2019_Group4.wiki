**ติดต่อช่าง / ลูกค้า**

![](https://github.com/Meenkonlapat/SOA2019_Group4/blob/master/images/3.jpg)

### Description
ลูกค้าและช่างทำการติดต่อกัน
***
### Detailed Actions 
***

♦ Action : Get Contact

* GET /?companyId&customerId

หา contact ที่ต้องการโดยใส่ query parameter ไปด้วย

**รูปแบบของ response**

    {
        companyId: String,
        companyName: String,
        customerId: String,
        customerName: String,
        chat: [{
            sender: String,
            message: String,
            date : Date
        }]
    }

♦ Action : Update Chat

* PUT /?companyId&customerId

หา contact ที่ต้องการโดยใส่ query parameter ไปด้วย

**รูปแบบของ response**

    {
        companyId: String,
        companyName: String,
        customerId: String,
        customerName: String,
        chat: [{
            sender: String,
            message: String,
            date : Date
        }]
    }

***

—> คลิกเลือก Message

![](https://www.img.live/images/2019/05/07/11ea93.png)

—> คลิกที่ Contact ช่าง

![](https://www.img.live/images/2019/05/07/2.png)

—> ช่างรับข้อความ

![](https://www.img.in.th/images/bb9db5b7e3eb6c497321da0701053a61.png)

—> ช่างรับเลือก Contact

![](https://www.img.live/images/2019/05/07/3.png)

—> ลูกค้าได้รับข้อความ

![](https://www.img.live/images/2019/05/07/4.png)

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