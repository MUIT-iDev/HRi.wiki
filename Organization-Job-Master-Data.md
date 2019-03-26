> # Organization Job API<br />
#### API ที่ใช้ค้นหาข้อมูลตำแหน่งงานภายใต้ส่วนงานนั้น (เฉพาะส่วนงานนั้น ไม่รวม level ที่อยู่ภายใต้สังกัด) ด้วยรหัสส่วนงานและชื่อตำแหน่ง แสดงเป็น list ข้อมูลของตำแหน่งงานภายในส่วนงานนั้น 
กรณีไม่ส่งชื่อตำแหน่งใน query จะแสดงตำแหน่งงานทั้งหมดในส่วนงาน และกรณีไม่ส่งรหัสส่วนงานจะค้นหาจากทั้งมหาวิทยาลัย

> ## วิธีการร้องขอ
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td><b>/titan/masterData/v1/organization_job</b></td></tr>
  <tr><td><b>Method</b></td><td><b>POST</b></td></tr>
  <tr><td><b>Query setting</b></td><td><b>Body: raw, Type: text</b></td></tr>
  <tr><td><b>Query data</b></td><td>
  <pre><code>
     <strong>{</strong>
       <strong>organizationId</strong>: "your_organization_id",
       <strong>name</strong>: "your_position_name"
<strong>}</strong>
</strong>
  </pre></code></td></tr>
</table></div>

> ## ตัวอย่างการร้องขอข้อมูล
<div width="100%"><table width="100%">
  <tr><td bgolor="red"><b>Path</b></td><td>/titan/masterData/v1/organization_job</td></tr>
  <tr><td><b>Method</b></td><td>POST</td></tr>
  <tr><td><b>Query setting</b></td><td>Body: raw, Type: text</td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre>
<code>
   {
       organizationId: "1ab",
       name: "นักวิชาการ"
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
    "<strong>processId</strong>": "71be6420-xxxx-xxxx-xxxx-0de89226f8cc",
    "<strong>process</strong>": "masterControl[organization_job]",
    "<strong>status</strong>": true,
    "<strong>message</strong>": null,
    "<strong>exception</strong>": null,
    "<strong>content</strong>": [
        {
            "id": "3ed",
            "name": "นักวิชาการโสตทัศนศึกษา"
        },
        {
            "id": "4rf",
            "name": "นักวิชาการคอมพิวเตอร์"
        },
        {
            "id": "5tg",
            "name": "นักวิชาการศึกษา"
        },
        {
            "id": "6yh",
            "name": "นักวิชาการสารสนเทศ"
        }
    ],
    "<strong>stepprocess</strong>": "",
    "<strong>processtime</strong>": {
        "Days": 0,
        "Hours": 0,
        "Minutes": 0,
        "Seconds": 0,
        "Milliseconds": 849
    }
}

         </code>
        </pre>
      </div>
    </td>
  </tr>
</table></div>