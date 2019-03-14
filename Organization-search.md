# Organization Data: ข้อมูลโครงสร้างองค์กร

ข้อมูลโครงสร้างองค์กร ซึ่งประกอบไปด้วย
- ชื่อส่วนงาน
- รหัสส่วนงาน

โครงสร้างสำหรับการดึงข้อมูล organization จะประกอบไปด้วย ประเภทของข้อมูลที่ต้องการ ส่วนของการส่งพารามิเตอร์ organizationId ที่เป็นค่า HRi ID ของส่วนงานนั้น และฟิลด์ข้อมูลต่างๆ ที่ต้องการ โดยใช้เทคโนโลยี GraphQL ซึ่งผู้ใช้สามารถเลือกได้ว่าต้องการข้อมูลฟิลด์ใดบ้าง โดยมีรายละเอียดดังนี้


| Name | Description |
| --- | --- |
| organizationId| รหัสส่วนงาน มีรูปแบบข้อมูลเป็น HRi ID |
| name| ชื่อส่วนงาน |
| fullname_TH| ชื่อเต็มส่วนงาน ภาษาไทย |
| fullname_EN| ชื่อเต็มส่วนงาน ภาษาอังกฤษ |

<hr />

> # Organization search API<br />
#### API ที่ใช้ค้นหาข้อมูลส่วนงาน ด้วยชื่อส่วนงาน และแสดงข้อมูลเป็น list ที่ได้จากการค้นหา
> ## วิธีการร้องขอ
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td><b>/titan/tools/v1/search_organization</b></td></tr>
  <tr><td><b>Method</b></td><td><b>POST</b></td></tr>
  <tr><td><b>Query setting</b></td><td><b>Body: raw, Type: text</b></td></tr>
  <tr><td><b>Query data</b></td><td>
  <pre><code><strong>{
   name:</strong>"your_organization_name"
<strong>}</strong>
  </pre></code></td></tr>
</table></div>

> ## ตัวอย่างการร้องขอข้อมูล
<div width="100%"><table width="100%">
  <tr><td bgolor="red"><b>Path</b></td><td>/titan/tools/v1/search_organization</td></tr>
  <tr><td><b>Method</b></td><td>POST</td></tr>
  <tr><td><b>Query setting</b></td><td>Body: raw, Type: text</td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre>
{
     name: "วิศว"
}</code></pre></div>
    </td>
  </tr>
  <tr>
    <td><b>Return data</b></td>
    <td>
<div><pre><code>
{     
    "​<strong>processId</strong>​": "3fcfa6d8-xxxx-xxxx-xxxx-5894f5286728",
    "<strong>​process</strong>​": "toolsControl[search_organization]",
    "​<strong>status​</strong>​": true,
    "​<strong>message</strong>​​": null,
    "​<strong>exception​</strong>​": null,
    "<strong>​content​</strong>​": [
        {
            "id": "123",
            "name": "คณะวิศวกรรมศาสตร์"
        },
        {
            "id": "mjb",
            "name": "งานวิศวกรรมและกายภาพ"
        },
        {
            "id": "12b",
            "name": "ฝ่ายวิศวกรโรงงาน"
        },
        {
            "id": "cde",
            "name": "ภาควิชาวิศวกรรมเคมี"
        },
        {
            "id": "nmb",
            "name": "ศูนย์ข้อมูลและวิจัยทางวิศวกรรมศาสตร์"
        },
        {
            "id": "678",
            "name": "สาขาวิชาวิศวกรรมศาสตร์"
        },
        {
            "id": "ccc",
            "name": "หน่วยวิศวกรรมเครื่องมืออุปกรณ์การแพทย์"
        },
        …..
    ],
    "<strong>​​stepprocess</strong>​​": "",
    "<strong>​​processtime​</strong>​": {
        "Days": 0,
        "Hours": 0,
        "Minutes": 0,
        "Seconds": 0,
        "Milliseconds": 726
    }
}
</code></pre></div>
    </td>
    </td>
  </tr>
</table></div>
