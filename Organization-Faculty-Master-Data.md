# Organization Faculty: ข้อมูลหลักโครงสร้างส่วนงาน

ข้อมูลหลักส่วนโครงสร้างส่วนงาน ซึ่งประกอบไปด้วย
- ชื่อส่วนงาน
- รหัสส่วนงาน


| Name | Description |
| --- | --- |
| organizationId| รหัสส่วนงาน มีรูปแบบข้อมูลเป็น HRi ID |
| name| ชื่อส่วนงาน |
| fullname_TH| ชื่อเต็มส่วนงาน ภาษาไทย |
| fullname_EN| ชื่อเต็มส่วนงาน ภาษาอังกฤษ |

<hr />

> # Organization Faculty API<br />
#### API ที่ใช้แสดงข้อมูล Faculty ด้วยรหัสส่วนงาน
> ## วิธีการร้องขอ
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td><b>/titan/masterData/v1/organization_data</b></td></tr>
  <tr><td><b>Method</b></td><td><b>POST</b></td></tr>
  <tr><td><b>Query setting</b></td><td><b>Body: raw, Type: text</b></td></tr>
  <tr><td><b>Query data</b></td><td>
  <pre><code><strong>{
   organizationId:</strong>"your_organization_id"
<strong>}</strong>
  </pre></code></td></tr>
</table></div>

> ## ตัวอย่างการร้องขอข้อมูล
<div width="100%"><table width="100%">
  <tr><td bgolor="red"><b>Path</b></td><td>/titan/masterData/v1/organization_data</td></tr>
  <tr><td><b>Method</b></td><td>POST</td></tr>
  <tr><td><b>Query setting</b></td><td>Body: raw, Type: text</td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre>
<code>
   <strong><i>organizationFaculty<i></strong>(<strong>organizationId</strong>:"cc2") {
     organizationId
     name
     fullname_TH
     fullnam_EN
  }
</code>
</pre></div>
    </td>
  </tr>
  <tr>
    <td><b>Return data</b></td>
    <td>
     <div>
      <pre>
        <code>
{
  "<strong>processId</strong>": "9a08015b-xxxx-xxxx-xxxx-51c30776f3e9",
  "<strong>process</strong>": "masterControl[organization_data]",
  "<strong>status</strong>": true,
  "<strong>message</strong>": null,
  "<strong>exception</strong>": null,
  "<strong>content</strong>": {
  "<strong>organizationFaculty"</strong>: {
    "organizationId": "123",
    "name": "คณะวิศวกรรมศาสตร์",
    "fullname_TH": "",
    "fullname_EN": "Faculty of Engineering"
  }
},
"<strong>stepprocess</strong>":"",
"<strong>processtime</strong>": {
    "Days": 0,
    "Hours": 0,
    "Minutes": 0,
    "Seconds": 0,
    "Milliseconds": 820
   }
}
         </code>
        </pre>
      </div>
    </td>
  </tr>
</table></div>
