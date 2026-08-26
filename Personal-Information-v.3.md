# Personal Data: ข้อมูลบุคลากร

ข้อมูลพื้นฐานของบุคลากร ซึ่งประกอบไปด้วย
 - ชื่อ-นามสกุล ภาษาไทย
 - ชื่อ-นามสกุล ภาษาอังกฤษ
 - คํานําหน้าชื่อ
 - อีเมล
 - ประเภทบุคลากร
 - ตําแหน่งและส่วนงานที่สังกัดทั้งหมด

โครงสร้างสําหรับการดึงข้อมูล personal จะประกอบไปด้วย การส่งพารามิเตอร์ผ่านทาง URL Path ด้วยค่า HRi ID ของบุคลากร โดยระบบจะทำการคืนค่าข้อมูลพื้นฐานที่สำคัญของบุคลากรท่านนั้นกลับมาทั้งหมด โดยมีรายละเอียดดังนี้

| Name | Description |
| --- | --- |
| HRi | รหัสของบุคลากร มีรูปแบบข้อมูลเป็น string 18 หลัก ประกอบด้วยตัวเลขและตัวอักษรภาษาอังกฤษ |
| Title | ข้อมูลคํานําหน้าชื่อ แบ่งออกเป็น<br />&nbsp;&nbsp;&nbsp;&nbsp;● **Z**: คํานําหน้าชื่อ ตําแหน่งทางวิชาการ<br />&nbsp;&nbsp;&nbsp;&nbsp;● **S**: คํานําหน้าชื่อ ทางทหาร<br />&nbsp;&nbsp;&nbsp;&nbsp;● **V**: คํานําหน้าชื่อ วิชาชีพ<br />&nbsp;&nbsp;&nbsp;&nbsp;● **T**: คํานําหน้าชื่อ ราชทินนาม<br />&nbsp;&nbsp;&nbsp;&nbsp;● **Title**: คํานําหน้าชื่อ สามัญ |
| Name | ชื่อ แยกเป็นภาษาไทย (Th) และภาษาอังกฤษ (En) |
| Surname | นามสกุล แยกเป็นภาษาไทย (Th) และภาษาอังกฤษ (En) |
| Email | อีเมล |
| Type | ประเภทของบุคลากร แบ่งเป็น<br />&nbsp;&nbsp;&nbsp;&nbsp;● **Academic**: ประเภทสายวิชาการ/บุคลากร<br />&nbsp;&nbsp;&nbsp;&nbsp;● **Employee**: ประเภทพนักงาน (เช่น สายสนับสนุน) |
| PositionsAll | ข้อมูลตําแหน่งและส่วนงานที่สังกัดทั้งหมด (มีได้หลายตําแหน่งต่อบุคลากรหนึ่งท่าน) โดยมีฟิลด์ย่อยที่สำคัญดังนี้<br />&nbsp;&nbsp;&nbsp;&nbsp;● **Key**: รหัสตําแหน่ง<br />&nbsp;&nbsp;&nbsp;&nbsp;● **Name**: ชื่อตําแหน่ง<br />&nbsp;&nbsp;&nbsp;&nbsp;● **FullName**: ชื่อตําแหน่งแบบเต็ม (Th/En)<br />&nbsp;&nbsp;&nbsp;&nbsp;● **PositionType**: ประเภทตําแหน่ง [Holder, ได้รับตําแหน่งบริหาร, รักษาการแทน]<br />&nbsp;&nbsp;&nbsp;&nbsp;● **Level**: ตําแหน่งพิเศษ [เชี่ยวชาญ...,ชำนาญการ...]<br />&nbsp;&nbsp;&nbsp;&nbsp;● **OrganizationKey**: รหัสส่วนงาน<br />&nbsp;&nbsp;&nbsp;&nbsp;● **OrganizationFullName**: ข้อมูลส่วนงานแบบเต็ม<br />&nbsp;&nbsp;&nbsp;&nbsp;● **Job**: ข้อมูลงานที่รับผิดชอบ |

<hr />

> # Personal Information API v3<br />
#### API ที่แสดงรายละเอียดข้อมูลบุคลากร ด้วย HRi ID ของบุคลากร
> ## วิธีการร้องขอ
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td><b>/titan/information/v3/personal_profile/{hriid}</b></td></tr>
  <tr><td><b>Method</b></td><td><b>GET</b></td></tr>
  <tr><td><b>Query setting</b></td><td><b>ไม่ต้องระบุ Body</b></td></tr>
  <tr>
    <td valign="top"><b>Query data</b></td>
    <td><div style="font-size: 16px">ระบุ <b>HRi ID</b> ต่อท้าย Path ได้เลย ตัวอย่างเช่น<br/><code>/titan/information/v3/personal_profile/mockup99hriidxxxxx</code></div>
    </td>
  </tr>
</table></div>

> ## ตัวอย่างการร้องขอข้อมูล
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td>/titan/information/v3/personal_profile/mockup99hriidxxxxx</td></tr>
  <tr><td><b>Method</b></td><td>GET</td></tr>
  <tr>
    <td valign="top"><b>Return data</b></td>
    <td>
<div><pre><code>
{
    "<strong>processId</strong>": "f7e27bea-77f8-4e30-af15-73d07854f31e",
    "<strong>process</strong>": "informationControl.Get.v3.personal_profile",
    "<strong>status</strong>": true,
    "<strong>message</strong>": null,
    "<strong>exception</strong>": null,
    "<strong>content</strong>": {
        "PositionsAll": [
            {
                "PositionType": "Holder",
                "OrganizationPositionType": [
                    "Incorporates"
                ],
                "OrganizationKey": "oma",
                "OrganizationFullName": {
                    "key": "oma",
                    "nameTh": "งานพัฒนาและบริหารระบบเทคโนโลยีสารสนเทศ",
                    "nameEn": "IT Development and Administration",
                    "keyCode": "baa-1la-mma-oma",
                    "fullNameTh": [
                        "มหาวิทยาลัยมหิดล",
                        "สำนักงานอธิการบดี",
                        "กองเทคโนโลยีสารสนเทศ",
                        "งานพัฒนาและบริหารระบบเทคโนโลยีสารสนเทศ"
                    ],
                    "fullNameEn": [
                        "Mahidol University",
                        "Office of the President",
                        "Division of Information Technology",
                        "IT Development and Administration"
                    ]
                },
                "Job": {
                    "Key": "oga",
                    "Name": "นักวิชาการคอมพิวเตอร์",
                    "FullName": {
                        "Th": "นักวิชาการคอมพิวเตอร์",
                        "En": null
                    }
                },
                "Level": null,
                "Key": "r4o",
                "Name": "นักวิชาการคอมพิวเตอร์",
                "FullName": {
                    "Th": null,
                    "En": "Computer Technical Officer"
                }
            }
        ],
        "Type": {
            "Academic": "บุคลากร",
            "Employee": "สายสนับสนุน"
        },
        "HRi": "mockup99hriidxxxxx",
        "Name": {
            "Th": "ใจดี",
            "En": "JAIDEE"
        },
        "Surname": {
            "Th": "มีสุข",
            "En": "MEESUK"
        },
        "Title": {
            "Z": null,
            "S": null,
            "V": null,
            "T": null,
            "Title": "นาย"
        },
        "Email": "jaidee.mee@mahidol.ac.th"
    },
    "<strong>stepprocess</strong>": null,
    "<strong>processtime</strong>": {
        "Days": 0,
        "Hours": 0,
        "Minutes": 0,
        "Seconds": 0,
        "Milliseconds": 145
    }
}
</code></pre></div>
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
