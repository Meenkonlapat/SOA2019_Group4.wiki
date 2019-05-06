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

![](https://lh3.googleusercontent.com/zZUHWJhE94n2m09lQ3hcFSqdaqgnnmWHW29zJOwtLMOF33h2k9Z2sjaEt-pox2NyCJQjmOcm7_E4pbH_jGnxT38SXIWDs4rDyMvSyBYwpoxmIqX3yw-toRFW-s9zQuwiIQxvR-FNFQHXYaDVbWyjdCgHd4Y-E2Zz13Z_RnJT6u8z1GiLTWDyy3pnvIUFjLlMQhNl-UM3PagWeWlrXPcyDHOwhUbCwE2FO4rihfrZcqkar403GRcfvwwmttpIF6a0jbMBzwpryopx5ZgGAbmCXoR3PqMPY_ed95FMqmB53hUsjkruo5wmvVFjVGjoPWcZ_jm8yDWQnG7ELERrjgGdXVo8bxxVAoUymC7_YUu_49xBYxur8UmAsLm5gbCu4kth-yMe3DRosZDJezlL9JCEfgaVbzxNKvXjIN-pHBMhcsTYv5nhO9apfEHQE1lhL6D21_cLiAgDcpu4IaH6rJ2PCAgyDvQlUuXq55JlUDxZLKHHgUr9a3bRuON-KH56d6L78p3xve-rrazeNxOJSYuO-uIML5gZJ0UTyt751qFoBo0LFhWAc5NfFRXi9ov3FVrWZfG7AK2Q19IaALBQ4d2RN3QryqvpuwiaqZx6t-stR6VKgyNkD7hLzejc9L5PHlUSifQ1XgAfBGerPnNZpGNZiVUL=w1599-h788-no)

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