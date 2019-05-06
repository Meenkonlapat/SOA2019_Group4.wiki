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

—> คลิกเลือกหมวดหมู่ที่ต้องการ

![](https://lh3.googleusercontent.com/QLqT7jdgPOoNtK8m0DPRSbkZZkXgsOrabWL_Vd9xptmarPvLXYhJJoe4MI2pbqJs14uOfGH0R-6ozlpvZord_daXCJG0djwHuiTP2z08KLePhr6GnrAG0ex_U-D1GXhGLt5NZB8jR-8dM03aqRCP952TJaTq5ZxC5bFdLbA7MfO6pnkDGl90hujg8KBr2G4YH1dtHz_VU_ieO1ObRGocOyVuDh1mYShYwVzhx2KqqI8vCgyR91JbeNSnjDGM1BGgpveR--YJQvClzgcp86dbQL1cYKjcMruA5-jfT8-rJ7ROXNO7MhezthJHdEVOnMGpqYGyAk1Evz9PgTYUkGDZV3uJyUhzIKPvRqDegcTRozdUWYpGP2sApNDtVcyD0MkPMtHA7Q23z9H-RFWGJqWUvQLp8Ne9kikUG9Dqnkalv4bVREf5ws2Fin4mtq_suRmwrpv2BpcCQ4E_09OPcl-ajYyPl2B9bJ8Cap8FYOUeADc49U01C-i2Zxvle0afzsx6HeYN8FXHsqJ4WdoVxIoMHO8wKT5vJ6z-2GKrsDaQ_r2aV4pZtlgDzSPh9OP2uPNsdAPIUgvswgZZDa4860YQYgNiR9aoKTCl9RluficRcguUtUkr7vcXK9PJ8M-SNv-3Vej2kXV-3g9CD6emAR7m6FopORHrCe8=w1599-h789-no)
``
—> คลิกเลือกบริษัทที่ต้องการ

![](https://lh3.googleusercontent.com/bPk3Tg8toHhSRnISpGH0w9fKAcDVxJ1LFHy4y_6jKTQrUz7jeXTjmqY_heVE0csYHgQZGak8cOOU5VLC_AmsgdEkb1zMFTYxcaHdTeMUBsha8BgI3ZNNZoSHsnDHZDB3IkJk2p_Ju4nRrcJI85Yz7BUbWrXqxtAoKhlzYk44Ln2dPdazHzGzH2vIoZz4FkQ1EbQ0oMcTbMI3Nlr8wvRxn3jkF1LpK3fkb4xPkJwlZK8RRnvnxSZKrzJsY7hBpn_YC2k3ktu5X99yXymLc_ecxDbGFmJnm-QJ1s5QYHFAtf3tO3t_1NgkCdeTbHITtgQkPKo-XsmTcGfxn1nABMvgcJkEdbYJ3IR9LCq4CF-hD4tfiQYJUPn9avjDTs4qLEnS5mOsQZam8cMFj_FuJMUoad_b9dd_aiYbXwApnpd09F9BnGBE5_wIK4LZExqEQYjjZX6Mp32sgRDH75MHiD3KpS0hDsvsCAy2S6p1NyDMGtl8ZgCU05Bbgn5jBQIqixD_y3QT5F-jv3uynCGt9OiLx_Y2yJDEViiywIODOKDTdrGyWFOSQ59-ZXt2nsSirEv3GENPNake-UdWMe5A_oIxbfseL4CD3RaYm7cb7foLaUpM0AaezXH17UUpJZxKSAPD0qpZUCpOi7ws5Uw8jHXxq3oAtYTCEUE=w1597-h789-no)

—> กรอกข้อมูลเกี่ยวกับการซ่อม

![](https://lh3.googleusercontent.com/Hj2EX-_YUjXFQSKGVkt_3s6hSVrRMSRMWJ0J0KQywz-OFxouKT0A0U2f6wlywB0b6LpoissO03kZNBD2LK7ge1o8Aih4NNIVbjnco9UYKeILA5REhameX18ff4gXLK_Oi0gT4wV_5Hfevg8mEOm7VljR5oSbjRF8e1qhrZbVtFgVv6eRWqYEyrBlpG-eTqP8aFGkHmElrGB8mlRfawmxqcgwIG2BzRCmuxrdw7b3FJBOF3j_eCnU7VN8F2tlTHyYYbj6OHV3la9ozcnX7yHgMlYlHNP4UD-fvSBSZ000hqPfL_gk3tLrV5cfgP9fnHMXzY1E3ApGyI5jXDqainO6RXKdc0HOQq6vTwdLohzhVe1QCy3YF4U_oToZebEAL4zVtLhBxxhbDpUMx1tvAY5sgy3_GMpdb1NvlqXpuc3FF8P_ApWYA0jXeZeZes9PjMwVLU_2vSbhY_n9Dk2iqBsSD5H4APxRWR8iDn5-YHXq2Ix9uYd3iWEARr68ba5sAUcb6jR-8136VbYlAu-dC6o3KApHoy_ZqlcKqhktr2G2owKpcD5im6FL_FIALf2fjU0YceCkXFnikrmDAGehYWWkCksVKhZ2ytVBUVvWg0j-BSWv3Cw9lcgI1c9lujB9OCOFHUL7NlPnbJEa1Z4jVvkU3OmC7a3zwmY=w1599-h789-no)

—> คลิก confirm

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

