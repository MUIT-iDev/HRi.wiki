# Education Data: ข้อมูลระดับการศึกษา
ข้อมูลระดับการศึกษาของบุคลากร ซึ่งประกอบไปด้วย
- ระดับการศึกษา
- สถาบัน
- ประเทศ
- สาขา
- วุฒิการศึกษา
- เกรดเฉลี่ย
- ปีที่สำเร็จการศึกษา

โครงสร้างสำหรับการดึงข้อมูล education จะประกอบไปด้วย ส่วนของการส่งพารามิเตอร์ personalId ที่เป็นค่า HRi ID ของบุคลากร และฟิลด์ข้อมูลต่างๆ ที่ต้องการ โดยใช้เทคโนโลยี GraphQL ซึ่งผู้ใช้สามารถเลือกได้ว่าต้องการข้อมูลฟิลด์ใดบ้าง โดยมีรายละเอียดดังนี้

| Name | Description |
| --- | --- |
| educationType| ระดับการศึกษา |
| institute|สถาบันการศึกษา |
| training| ประเภทของทุนหรือเกียรตินิยม |
| country| ประเทศของสถาบันการศึกษา |
| status| สถานะของวุฒิการศึกษา |
| branch1| สาขา 1 |
| branch2| สาขา 2 |
| certificate| วุฒิการศึกษา |
| graduateYear| ปีที่สำเร็จการศึกษา |
| finalGrade| เกรดเฉลี่ย |
<hr />

> # Contract information API<br />
#### API ที่แสดงรายละเอียดระดับการศึกษา ตามฟิลด์ข้อมูลที่ผู้ใช้ร้องขอ ด้วย HRi ID ของบุคลากร
> ## วิธีการร้องขอ
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td><b>/titan/information/v1/personal_education</b></td></tr>
  <tr><td><b>Method</b></td><td><b>POST</b></td></tr>
  <tr><td><b>Query setting</b></td><td><b>Body: raw, Type: text</b></td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre><code><strong><i>educations</i>(personalId: "​</strong>personal_HRi_id​<strong>") {</strong> 
        educationType
	institute
	training
	country
	status
	branch1
	branch2
	certificate
	finalGrade
	graduateYear
<strong>}</strong></code></pre></div>
    </td>
  </tr>
</table></div>

> ## ตัวอย่างการร้องขอข้อมูล
<div width="100%"><table width="100%">
  <tr><td bgcolor="red"><b>Path</b></td><td>/titan/information/v1/personal_education
</td></tr>
  <tr><td><b>Method</b></td><td>POST</td></tr>
  <tr><td><b>Query setting</b></td><td>Body: raw, Type: text</td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre>educations(personalId: "​2exxxxxyieo0bxxxxx") { 
        educationType
	institute
	training
	country
	status
	branch1
	branch2
	certificate
	finalGrade
	graduateYear
}</code></pre></div>
    </td>
  </tr>
  <tr>
    <td><b>Return data</b></td>
    <td>
<div><pre><code>
{     
    "​<strong>processId</strong>​": "fec3f5bc-xxxx-xxxx-xxxx-ec5dd3cf49e0",
    "<strong>​process</strong>​": "informationControl[personal_education]",
    "​<strong>status​</strong>​": true,
    "​<strong>message</strong>​​": null,
    "​<strong>exception​</strong>​": null,
    "<strong>​content​</strong>​": {
            "educations": [
            {
                "educationType": "ปริญญาตรี",
                "institute": "มหาวิทยาลัยมหิดล",
                "training": "",
                "country": "Thailand",
                "status": "วุฒิแรกบรรจุและวุฒิสูงสุด",
                "branch1": "ศาสนศึกษา",
                "branch2": "",
                "certificate": "Oriental Studies",
                "finalGrade": null,
                "graduateYear": "2008"
            },
            {
                "educationType": "ปริญญาโท",
                "institute": "จุฬาลงกรณ์มหาวิทยาลัย",
                "training": "",
                "country": "Thailand",
                "status": "วุฒิสูงสุด",
                "branch1": "สังคมวิทยา",
                "branch2": "",
                "certificate": "Pathology,Immunology and Microbiology",
                "finalGrade": "3.16",
                "graduateYear": "2010"
            },
            {
                "educationType": "ปริญญาโท",
                "institute": "จุฬาลงกรณ์มหาวิทยาลัย",
                "training": "",
                "country": "Thailand",
                "status": "วุฒิแรกบรรจุและวุฒิสูงสุด",
                "branch1": "สังคมวิทยา",
                "branch2": "",
                "certificate": "Pathology,Immunology and Microbiology",
                "finalGrade": "2.72",
                "graduateYear": "2011"
            }
        ]
    },
    "<strong>​​stepprocess</strong>​​": "",
    "<strong>​​processtime​</strong>​": {
        "Days": 0,
        "Hours": 0,
        "Minutes": 0,
        "Seconds": 0,
        "Milliseconds": 875
    }
}
</code></pre></div>
    </td>
    </td>
  </tr>
</table></div>