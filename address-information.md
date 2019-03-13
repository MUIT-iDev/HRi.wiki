# Address Data: ข้อมูลที่อยู่ของบุคลากร

ข้อมูลที่อยู่ของบุคลากร ซึ่งประกอบไปด้วย
- ประเภทของที่อยู่
- รายละเอียด
- ช่องทางการติดต่อ

โครงสร้างสำหรับการดึงข้อมูล address จะประกอบไปด้วย ประเภทของข้อมูลที่ต้องการ ส่วนของการส่งพารามิเตอร์ personalId ที่เป็นค่า HRi ID ของบุคลากร และฟิลด์ข้อมูลต่างๆ ที่ต้องการ โดยใช้เทคโนโลยี GraphQL ซึ่งผู้ใช้สามารถเลือกได้ว่าต้องการข้อมูลฟิลด์ใดบ้าง โดยมีรายละเอียดดังนี้


| Name | Description |
| --- | --- |
| addressType | ประเภทของที่อยู่ |
| region | จังหวัด |
| country | ประเทศ |
| building | ชื่ออาคาร |
| floor | ชั้นที่ |
| doorNo | หมายเลขห้อง |
| villageName | ชื่อหมู่บ้าน |
| moo | หมู่ที่ |
| addressNo | เลขที่ |
| soi | ซอยที่ |
| streetRoad | ชื่อถนน |
| tambol| อำเภอ |
| district | ซอยที่ |
| province | จังหวัด |
| spostalCode | รหัสไปรษณีย์ |
| telephoneNumber| หมายเลขโทรศัพท์ |
| communicationType1| ประเภทการติดต่อที่ 1 |
| detail1| รายละเอียดการติดต่อที่ 1 |
| communicationType2| รายละเอียดการติดต่อที่ 2 |
| detail2| รายละเอียดการติดต่อที่ 2 |
| communicationType3| รายละเอียดการติดต่อที่ 3 |
| detail3| รายละเอียดการติดต่อที่ 3 |
<hr />

> # address information API<br />
#### API ที่แสดงรายละเอียดที่อยู่ของบุคลากร ตามฟิลด์ข้อมูลที่ผู้ใช้ร้องขอ ด้วย HRi ID ของบุคลากร
> ## วิธีการร้องขอ
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td><b>/titan/information/v1/personal_address</b></td></tr>
  <tr><td><b>Method</b></td><td><b>POST</b></td></tr>
  <tr><td><b>Query setting</b></td><td><b>Body: raw, Type: text</b></td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre><code><strong><i>addresses</i>(personalId: "​</strong>personal_HRi_id​<strong>") {</strong> 
           addressType
           region
           country
           building
           floor
           doorNo
           villageName
           moo
           addressNo
           soi
           streetRoad
           tambol
           district
           province
           postalCode
           telephoneNumber
           communicationType1
           detail1
           communicationType2
           detail2
           communicationType3
           detail3
<strong>}</strong></code></pre></div>
    </td>
  </tr>
</table></div>

> ## ตัวอย่างการร้องขอข้อมูล
<div width="100%"><table width="100%">
  <tr><td bgcolor="red"><b>Path</b></td><td>/titan/information/v1/personal_address</td></tr>
  <tr><td><b>Method</b></td><td>POST</td></tr>
  <tr><td><b>Query setting</b></td><td>Body: raw, Type: text</td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre>addresses(personalId: "​2exxxxxyieo0bxxxxx") { 
           addressType
           region
           country
           building
           floor
           doorNo
           villageName
           moo
           addressNo
           soi
           streetRoad
           tambol
           district
           province
           postalCode
           telephoneNumber
           communicationType1
           detail1
           communicationType2
           detail2
           communicationType3
           detail3
}</code></pre></div>
    </td>
  </tr>
  <tr>
    <td><b>Return data</b></td>
    <td>
<div><pre><code>
{     
    "​<strong>processId</strong>​": "ed663046-xxxx-xxxx-xxxx-e6a3155d7b39",
    "<strong>​process</strong>​":  "informationControl[personal_address]",
    "​<strong>status​</strong>​": true,
    "​<strong>message</strong>​​": null,
    "​<strong>exception​</strong>​": null,
    "<strong>​content​</strong>​": {
        "addresses": [
            {
                "addressType": "ที่อยู่ตามทะเบียนบ้าน",
                "region": "อุดรธานี",
                "country": "Thailand",
                "building": null,
                "floor": null,
                "doorNo": null,
                "villageName": null,
                "moo": null,
                "addressNo": null,
                "soi": "1 หมู่ที่ 1",
                "streetRoad": "ต.บ้านธาตุ",
                "tambol": null,
                "district": "อ.เพ็ญ",
                "province": "จ.อุดรธานี",
                "postalCode": "41150",
                "telephoneNumber": "012345678",
                "communicationType1": "",
                "detail1": null,
                "communicationType2": "",
                "detail2": null,
                "communicationType3": "",
                "detail3": null
            },
            {
                "addressType": "ที่อยู่ปัจจุบัน/ที่ติดต่อได้",
                "region": "กรุงเทพมหานคร",
                "country": "Thailand",
                "building": null,
                "floor": null,
                "doorNo": null,
                "villageName": null,
                "moo": null,
                "addressNo": null,
                "soi": "2/3 ซ.จรัญสนิทวงศ์ 4",
                "streetRoad": "แขวงอรุณอมรินทร์",
                "tambol": null,
                "district": "เขตบางกอกน้อย",
                "province": "กรุงเทพมหานคร",
                "postalCode": "10700",
                "telephoneNumber": "098765432",
                "communicationType1": "",
                "detail1": null,
                "communicationType2": "",
                "detail2": null,
                "communicationType3": "",
                "detail3": null
            },
            {
                "addressType": "ที่อยู่สำหรับออกใบรับรองภาษี",
                "region": "กรุงเทพมหานคร",
                "country": "Thailand",
                "building": null,
                "floor": null,
                "doorNo": null,
                "villageName": null,
                "moo": null,
                "addressNo": null,
                "soi": "5 ซ.โยธี",
                "streetRoad": "ถ.โยธี แขวงทุ่งพญาไท",
                "tambol": null,
                "district": "เขตพญาไท",
                "province": "กรุงเทพมหานคร",
                "postalCode": "10400",
                "telephoneNumber": null,
                "communicationType1": "",
                "detail1": null,
                "communicationType2": "",
                "detail2": null,
                "communicationType3": "",
                "detail3": null
            }
        ]
    },
    "<strong>​​stepprocess</strong>​​": "",
    "<strong>​​processtime​</strong>​": {
        "Days": 0,
        "Hours": 0,
        "Minutes": 0,
        "Seconds": 0,
        "Milliseconds": 865
    }
}
</code></pre></div>
    </td>
    </td>
  </tr>
</table></div>