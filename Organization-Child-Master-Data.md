> # Organization Child API<br />
#### API ที่ใช้แสดงข้อมูลส่วนงานภายใต้ 1 level ด้วยรหัสส่วนงาน แสดงเป็น list ข้อมูลของส่วนงาน
> ## วิธีการร้องขอ
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td><b>/titan/masterData/v1/organization_data</b></td></tr>
  <tr><td><b>Method</b></td><td><b>POST</b></td></tr>
  <tr><td><b>Query setting</b></td><td><b>Body: raw, Type: text</b></td></tr>
  <tr><td><b>Query data</b></td><td>
  <pre><code>
     <strong><i>organizationChild</i></strong> (<strong>organizationId</strong>:"your_organization_id") <strong>{</strong>
          organizationId
          name
          fullname_TH
          fullname_EN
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
   <strong><i>organizationChild<i></strong>(<strong>organizationId:</strong>:"abc") {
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
        "organizationChild": [
            {
                "organizationId": "cc2",
                "name": "งานกายภาพและสิ่งแวดล้อม",
                "fullname_TH": "",
                "fullname_EN": "Physical and Environmental Division"
            },
            {
                "organizationId": "xyz",
                "name": "งานทรัพยากรบุคคล",
                "fullname_TH": "",
                "fullname_EN": "Human Resource Division"
            },
            {
                "organizationId": "1ab",
                "name": "งานเทคโนโลยีการศึกษาและสื่อสารองค์กร",
                "fullname_TH": "",
                "fullname_EN": "Educational Technology and Corporate Communications Division"
            }
    },
    "<strong>stepprocess</strong>":",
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