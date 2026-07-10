# Organization Data: ข้อมูลโครงสร้างองค์กร

ข้อมูลโครงสร้างองค์กร ซึ่งประกอบไปด้วย
- ชื่อส่วนงาน (ภาษาไทย และ ภาษาอังกฤษ)
- รหัสส่วนงาน (Key สำหรับอ้างอิง)

โครงสร้างสำหรับการดึงข้อมูล organization จะประกอบไปด้วย ประเภทของข้อมูลที่ต้องการ ส่วนของการส่งพารามิเตอร์ organizationId ที่เป็นค่า Key ของส่วนงานนั้น และฟิลด์ข้อมูลต่างๆ ที่ต้องการ โดยมีรายละเอียดดังนี้

| Name | Description |
| --- | --- |
| organizationId| รหัสส่วนงาน มีรูปแบบข้อมูลเป็น Key |
| nameTh| ชื่อส่วนงาน ภาษาไทย |
| nameEn| ชื่อส่วนงาน ภาษาอังกฤษ |

<hr />

> # Organization MU API (v2)<br />
#### API ที่แสดงข้อมูลโครงสร้างส่วนงานทั้งหมดที่อยู่ภายใต้มหาวิทยาลัยมหิดล (ดึงข้อมูลผ่าน Redis พร้อมระบบ Static Caching เพื่อความรวดเร็ว)
> ## วิธีการร้องขอ
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td><b>/titan/masterData/v2/organization_mu</b></td></tr>
  <tr><td><b>Method</b></td><td><b>POST</b></td></tr>
</table></div>

> ## ตัวอย่างการร้องขอข้อมูล
<div width="100%"><table width="100%">
  <tr><td bgcolor="red"><b>Path</b></td><td>/titan/masterData/v2/organization_mu</td></tr>
  <tr><td><b>Method</b></td><td>POST</td></tr>
  <tr>
    <td><b>Return data</b></td>
    <td>
<div><pre><code>
{     
    "<strong>processId</strong>": "4fcd47f5-xxxx-xxxx-xxxx-270e337dcc0d",
    "<strong>process</strong>": "masterControl[organization_mu]",
    "<strong>status</strong>": true,
    "<strong>message</strong>": null,
    "<strong>exception</strong>": null,
    "<strong>content</strong>": {
        "id": "baa",
        "nameTh": "มหาวิทยาลัยมหิดล",
        "nameEn": "Mahidol University",
        "child": [
            {
                "id": "123",
                "nameTh": "คณะวิศวกรรมศาสตร์",
                "nameEn": "Faculty of Engineering",
                "child": [
                    {
                        "id": "cde",
                        "nameTh": "ภาควิชาวิศวกรรมเคมี",
                        "nameEn": "Department of Chemical Engineering",
                        "child": []
                    },
                    {
                        "id": "def",
                        "nameTh": "ภาควิชาวิศวกรรมไฟฟ้า",
                        "nameEn": "Department of Electrical Engineering",
                        "child": []
                    },
                    {
                        "id": "abc",
                        "nameTh": "สำนักงานคณบดี",
                        "nameEn": "Office of the Dean",
                        "child": [
                            {
                                "id": "xyz",
                                "nameTh": "งานทรัพยากรบุคคล",
                                "nameEn": "Human Resources",
                                "child": null
                            },
                            {
                                "id": "1ab",
                                "nameTh": "งานเทคโนโลยีการศึกษาและสื่อสารองค์กร",
                                "nameEn": "Educational Technology and Corporate Communication",
                                "child": []
                            },
                            {
                                "id": "cc2",
                                "nameTh": "งานกายภาพและสิ่งแวดล้อม",
                                "nameEn": "Physical and Environment",
                                "child": []
                            }
                        ]
                    },
                    {
                        "id": "543",
                        "nameTh": "สำนักงานประกันคุณภาพ",
                        "nameEn": "Office of Quality Assurance",
                        "child": []
                    },
                    {
                        "id": "sdf",
                        "nameTh": "ศูนย์การจัดการโลจิสติกส์",
                        "nameEn": "Logistics Management Center",
                        "child": []
                    },
                    {
                        "id": "kjh",
                        "nameTh": "กลุ่มสาขาวิชาเทคโนโลยีการจัดการระบบฯ",
                        "nameEn": "System Management Technology Group",
                        "child": []
                    }
                ]
            },
            .....
        ]
    },
    "<strong>stepprocess</strong>": "",
    "<strong>processtime</strong>": {
        "Days": 0,
        "Hours": 0,
        "Minutes": 0,
        "Seconds": 0,
        "Milliseconds": 12
    }
}
</code></pre></div>
    </td>
  </tr>
</table></div>