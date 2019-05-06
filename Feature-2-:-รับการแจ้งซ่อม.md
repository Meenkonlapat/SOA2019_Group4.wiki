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

—> คลิกเลือกการแจ้งซ่อมจากรายการ

![](https://lh3.googleusercontent.com/JZjohuc_K5KWzVI8XHm_FjrYxdu6-clRa3UHTB3eLVhxTNW1tYJCWa1XOYvk8xKYCuCGZco_TZshPdzC8XCv0PUMjKoy-oE_Fn_NCEm-46c5tjwKgM3UHSaw3JH7yhoJ9GVu_5dtpMQUP-XXVjVgld1yyM2Zv85lyJSI-CrWyPxP_y3ZhhOK27fif6hA1hy3LkYFnEplgCAsway1FBJWB8HLEAUY88_wHnYZ5lSTR1OuUPhmlPP-7f3Bg8HDC8uwLRyYL1svEj5Guk1EgrIgFI1jqfhxNQe5K4e9n72sj6HmHLlaMSEaHL88YNSx85JUlWTLcYFLypitNi3Lra0PgQUCHNUAcrFqSDaRTjX0nQveBiVfaCKzAF3iarW3jQjRwFE0zlGKpQclBCD-vmD7PFlTd-UCbS3OfFDYUnsPxdGYzSZO-sFcj7KQpm4QvTqQ24mCV7MtgSxtbrsBneA7lj9j6fDhbfiT-k1d2OgqcKgL-PlDZNPwiMVPjyP7OZ8l9vDjiCVcDN7Oo7PEZQot7YpfR6GBZJl3vBaLG6Ypq3bYvO64w6KVVVmGfJvrISf3IH3_gdXo9N1FL5C5iHJEdR8rxy6Yt8S1kZSxhw2fO9VHRWKA5fssxivswMFElsXnPKJr0U609vsfrCCvQlKyNSAE=w1599-h776-no)

—> คลิก Detail ดูรายละเอียดการแจ้งซ่อม

![](https://lh3.googleusercontent.com/0ytW-nz_rj16eG3qxqVdngdYBnHqcOkHCGxblTvo_zVqQGO1XzUuGgjP9XYCUcLmM4gv0QvnRf0RgOVBtIarReXxdaQudlasAbp30oEYlQ_0Rtak8447HvZcd_jxXI5gw7HbVOY-_MZ44T0Bri39V0D2DSfz4PZ48IFC3Fn-SMsI6zvs-YypTh2guBF4Pe4_BFCLOGOciW5pwnKhQQlq1Db-llpzIT34yjZRN3t2uPKd9Du4WagRdVdSNPHwO1_lD5xKm3SUVSWykSrWXxm3QNVYQJK4rwzgG8rTyn5Or-aTJaqbGDqY8lY8zryUezoJ6ZanltPhmsxi12v_yWJyXPzqseEMC496RALxOEl8lvHZoo93mMtMMgm-mzSu5AWG95T3nqGezXdArPiMLj8JnxspjjgV_Vsb2jVwLcXjRPokt0qk77WyRPERI1BpeCMTpRGVUG9Kh9dBCtxhIdCKaJzIkMa6E9cU94Vl03Nuk3XvDOcOHmLdYm1kVjsF8ZyCoU3sIaSUC6tN2iorAcvsIm6DdGO2lBL8xlb9gzPy36bJE4RsoKvlFefveeUxzGqGT8CORU-ZykI2cqNu3HCwKjMF1hz7apkgw28_VO2xnMEhCMVp1UthwWKoTSjzEA-uLKVW6k_3FXWcM0CxniswPN0v=w1599-h784-no)

—> กด "Confirm"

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