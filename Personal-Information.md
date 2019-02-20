# Personal Data: ข้อมูลบุคลากร

ข้อมูลพื้นฐานของบุคลากร ซึ่งประกอบไปด้วย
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

โครงสร้างสําหรับการดึงข้อมูล personal จะประกอบไปด้วย ประเภทของข้อมูลที่ต้องการ ส่วนของการส่งพารามิเตอร์ personalId หรือ organizationId ที่เป็นค่า HRi ID ของบุคลากรหรือส่วนงาน และฟิลด์ข้อมูลต่างๆ ที่ต้องการ โดยใช้ เทคโนโลยี GraphQL ซึ่งผู้ใช้สามารถเลือกได้ว่าต้องการข้อมูลฟิลด์ใดบ้าง โดยมีรายละเอียดดังนี้

| Name | Description |
| --- | --- |
| personalId | รหัสของบุคลากร มีรูปแบบข้อมูลเป็น HRi ID |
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

> # Personal Information API<br />
#### API ที่แสดงรายละเอียดข้อมูลบุคลากร ตามฟิลด์ข้อมูลที่ผู้ใช้ร้องขอ ด้วย HRi ID ของบุคลากร
> ## วิธีการร้องขอ
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td><b>/titan/information/v1/personal_profile</b></td></tr>
  <tr><td><b>Method</b></td><td><b>POST</b></td></tr>
  <tr><td><b>Query setting</b></td><td><b>Body: raw, Type: text</b></td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre><code><strong><i>personal</i>(personalId: "​</strong>personal_HRi_id​<strong>") {</strong> 
    personalId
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



   





