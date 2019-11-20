# History Personal Data: ประวัติข้อมูลบุคลากร

ประวัติข้อมูลพื้นฐานของบุคลากร ซึ่งประกอบไปด้วย
 - ช่วงวันที่ข้อมูล
 - ชื่อ-นามสกุล ภาษาไทย
 - ชื่อ-นามสกุล ภาษาอังกฤษ
 - คํานําหน้าชื่อ
 - เพศ
 - วันเกิด
 - ประเทศที่เกิด
 - เชื้อชาติ
 - ศาสนา
 - สถานะการสมรส
 - ตําแหน่งและส่วนงานที่สังกัด

โครงสร้างสําหรับการดึงข้อมูล personal จะประกอบไปด้วย ส่วนของการส่งพารามิเตอร์ personalId ที่เป็นค่า HRi ID ของบุคลากร วันที่ที่ต้องการประวัติข้อมูล และฟิลด์ข้อมูลต่างๆ ที่ต้องการ โดยใช้ เทคโนโลยี GraphQL ซึ่งผู้ใช้สามารถเลือกได้ว่าต้องการข้อมูลฟิลด์ใดบ้าง โดยมีรายละเอียดดังนี้

| Name | Description |
| --- | --- |
| personalId | รหัสของบุคลากร มีรูปแบบข้อมูลเป็น string 18 หลัก ประกอบด้วยตัวเลขและตัวอักษรภาษาอังกฤษ |
| startDate | วันที่เริ่มใช้ข้อมูลชุดนี้ ในรูปแบบ ปีค.ศ-เดือน-วัน **ตัวอย่าง** 2018-01-31 |
| endDate | วันที่สิ้นสุดการใช้ข้อมูลชุดนี้ ในรูปแบบ ปีค.ศ-เดือน-วัน **ตัวอย่าง** 2018-01-31 |
| titleZ | คํานําหน้าชื่อ ตําแหน่งทางวิชาการ |
| titleS | คํานําหน้าชื่อ ทางทหาร |
| titleV | คํานําหน้าชื่อ วิชาชีพ |
| titleT | คํานําหน้าชื่อ ราชทินนาม |
| title | คํานําหน้าชื่อ สามัญ |
| gender | เพศ |
| firstName | ชื่อ ภาษาไทย |
| middleName | ชื่อกลาง ภาษาไทย |
| lastName | นามสกุล ภาษาไทย |
| firstNameEn | ชื่อ ภาษาอังกฤษ |
| middleNameEn | ชื่อกลาง ภาษาอังกฤษ |
| lastNameEn | นามสกุล ภาษาอังกฤษ |
| birthDate | วันเกิด ในรูปแบบ ปีค.ศ-เดือน-วัน **ตัวอย่าง** 2018-01-31 |
| birthCountry | ประเทศที่เกิด |
| birthPlace | สถานที่เกิด |
| nationality | เชื้อชาติ |
| nationalitySecond | เชื้อชาติที่สอง |
| nationalityThird | เชื้อชาติที่สาม |
| religious | ศาสนา |
| marital | สถานะสมรส |
| positions | ข้อมูลตําแหน่งและส่วนงานที่สังกัด (มีได้หลายตําแหน่งต่อบุคลากรหนึ่งท่าน) โดยมีฟิลด์ย่อยดังนี้<br />&nbsp;&nbsp;&nbsp;&nbsp;● **id**: HRi ID รหัสตําแหน่ง<br />&nbsp;&nbsp;&nbsp;&nbsp;● **name**: ชื่อตําแหน่ง<br />&nbsp;&nbsp;&nbsp;&nbsp;● **fullname**: ชื่อตําแหน่งแบบเต็ม<br />&nbsp;&nbsp;&nbsp;&nbsp;● **type**: ประเภทตําแหน่ง [Holder, ได้รับตําแหน่งบริหาร, รักษาการแทน]<br />&nbsp;&nbsp;&nbsp;&nbsp;● **organization**: ส่วนงานที่สังกัด โดยมีฟิลด์ย่อยดังนี้<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**- id**: HRi ID รหัสส่วนงาน<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**- name**: ชื่อส่วนงาน<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**- fullname**: ชื่อส่วนงานแบบเต็ม<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**- startDate**: วันที่รับตําแหน่ง<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**- faculty**: คณะ/สํานัก ที่สังกัด โดยมีฟิลด์ย่อยดังนี้<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**+ id**: HRi ID รหัสคณะ/สํานัก<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**+ name**: ชื่อคณะ/สํานัก<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**+ fullname**: ชื่อคณะ/สํานักแบบเต็ม |

<hr />

> # History Personal Information API<br />
#### API ที่แสดงรายละเอียดประวัติข้อมูลบุคลากร ตามฟิลด์ข้อมูลที่ผู้ใช้ร้องขอ ด้วย HRi ID ของบุคลากร และวันที่ของข้อมูล
> ## วิธีการร้องขอ
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td><b>/titan/information/v1/personal_profile</b></td></tr>
  <tr><td><b>Method</b></td><td><b>POST</b></td></tr>
  <tr><td><b>Query setting</b></td><td><b>Body: raw, Type: text</b></td></tr>
  <tr>
    <td valign="top"><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre><code><strong><i>personal</i>(personalId: "​</strong>personal_HRi_id​<strong>", infoDate: "</strong>YYYY-MM-DD<strong>) {</strong> 
    personalId
    startDate
    endDate
    titleZ
    titleS
    titleV
    titleT
    title
    gender
    firstName
    middleName
    lastName
    firstNameEn
    middleNameEn
    lastNameEn
    birthDate
    birthCountry
    birthPlace
    nationality
    nationalitySecond 
    nationalityThird 
    religious 
    marital 
    positions { 
        id 
        name 
        fullname
        ​startDate
        type 
        organization { 
            id 
            name 
            fullname 
            faculty { 
                id 
                name 
                fullname 
            } 
        } 
    } 
<strong>}</strong></code></pre></div>
    </td>
  </tr>
</table></div>

> ## ตัวอย่างการร้องขอข้อมูล
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td>/titan/information/v1/personal_profile</td></tr>
  <tr><td><b>Method</b></td><td>POST</td></tr>
  <tr><td><b>Query setting</b></td><td>Body: raw, Type: text</td></tr>
  <tr>
    <td valign="top"><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre>personal(personalId: "​2exxxxxyieo0bxxxxx", infoDate: "2019-11-20") { 
    personalId
    startDate
    endDate
    titleZ
    titleS
    titleV
    titleT
    title
    gender
    firstName
    middleName
    lastName
    firstNameEn
    middleNameEn
    lastNameEn
    birthDate
    birthCountry
    birthPlace
    nationality
    nationalitySecond 
    nationalityThird 
    religious 
    marital 
    positions { 
        id 
        name 
        fullname
        ​startDate
        type 
        organization { 
            id 
            name 
            fullname 
            faculty { 
                id 
                name 
                fullname 
            } 
        } 
    } 
}</code></pre></div>
    </td>
  </tr>
  <tr>
    <td valign="top"><b>Return data</b></td>
    <td>
<div><pre><code>
{     
    "​<strong>processId</strong>​": "4ea3d54a-xxxx-xxxx-xxxx-f2ff821c9be7",
    "<strong>​process</strong>​": "informationControl[personal_profile]",
    "​<strong>status​</strong>​": true,
    "​<strong>message</strong>​​": null,
    "​<strong>exception​</strong>​": null,
    "<strong>​content​</strong>​": {
        "personal": {
            "personalId": "2exxxxxyieo0bxxxxx",
            "startDate": "2001-10-01",
            "endDate": "9999-01-01",
            "titleZ": "ผศ.",
            "titleS": "",
            "titleV": "ดร.",
            "titleT": "",
            "title": "นาย",
            "gender": "ชาย",
            "firstName": "รอมชอม",
            "middleName": null,
            "lastName": "งานดี",
            "firstNameEn": "ROMCHOM",
            "middleNameEn": null,
            "lastNameEn": "NGANDEE",
            "birthDate": "1978-06-19",
            "birthCountry": "Thailand",
            "birthPlace": "กรุงเทพมหานคร", 
            "nationality": "",
            "nationalitySecond": "",
            "nationalityThird": null,
            "religious": "พุทธ",
            "marital": "โสด",
            "positions": [
                {
                    "id": "0o0",
                    "name": "ผู้ช่วยศาสตราจารย์",
                    "fullname": "Instructor",
                    "startDate": "2018-04-09",
                    "type": "Holder",
                    "organization": {
                        "id": "lkj",
                        "name": "ภาควิชาสังคมศาสตร์",
                        "fullname": "Department of Social Sicences",
                        "faculty": {
                            "id": "mnb",
                            "name": "คณะสังคมศาสตร์และมนุษยศาสตร์",
                            "fullname": "Faculty of Social Sciences and Humanities"
                        }
                    }
                }, {
                    "id": "u7y",
                    "name": "รองอธิการบดีฝ่ายการสื่อสาร",
                    "fullname": "Vice President of Communication",
                    "startDate": "2018-09-15",
                    "type": "รักษาการแทน",
                    "organization": {
                        "id": "001",
                        "name": "มหาวิทยาลัยมหิดล",
                        "fullname": "Mahidol University",
                        "faculty": {
                            "id": "001",
                            "name": "มหาวิทยาลัยมหิดล",
                            "fullname": "Mahidol University"
                        }
                    }
                }
            ]
        }
    },
    "<strong>​​stepprocess</strong>​​": "",
    "<strong>​​processtime​</strong>​": {
        "Days": 0,
        "Hours": 0,
        "Minutes": 0,
        "Seconds": 1,
        "Milliseconds": 397
    }
}
</code></pre></div>
    </td>
    </td>
  </tr>
</table></div>

> ## รายละเอียดฟิลด์ข้อมูลที่คืนกลับจากระบบ
<div width="100%"><table width="100%">
  <tr><td><b>processId</b></td><td>รหัสการทำงาน</td></tr>
  <tr><td><b>process</b></td><td>ชื่อ interface ฟังก์ชันในการทำงาน</td></tr>
  <tr><td><b>status</b></td><td>สถานะการทำงาน [true: ทำงานถูกต้อง, false: การทำงานผิดพลาด]</td></tr>
  <tr><td><b>message</b></td><td>ข้อความหรือรหัสข้อผิดพลาดจากระบบ</td></tr>
  <tr><td><b>exception</b></td><td>ข้อผิดพลาดที่เกิดขึ้น</td></tr>
  <tr><td><b>content</b></td><td>ข้อมูลที่ร้องขอจากระบบ</td></tr>
  <tr><td><b>stepprocess</b></td><td>ลำดับการทำงานของระบบ</td></tr>
  <tr><td><b>processtime</b></td><td>ระยะเวลาการทำงานของระบบ แยกเป็น จำนวนวัน ชั่วโมง นาที วินาที และมิลลิวินาที</td></tr>
</table>
</div>