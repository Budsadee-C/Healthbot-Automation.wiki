## Playbook คืออะไร  

### Playbook ประกอบไปด้วย  
  * Rule  
  * Sensor  
  * Field  
  * Trigger  
  * Function 

***

### เราสามารถสร้าง Playbook ได้ 2 ทาง
  * สร้าง Playbook โดยผ่าน Healthbot Gui  
  * เขียน/อัพโหลด .playbook เข้าสู่ Healthbot  

***  

### ตัวอย่างการสร้าง Playbook  
  1. กดปุ่ม CREATE PLAYBOOK  
  2. กรอกข้อมูลดังนี้  
       Name : ใส่ชื่อ playbook ในตัวอย่างนี้ชื่อ enable_int_state  
       Synopsis : playbook to send alert maessage into LINE chat  
       Description : playbook to send alert maessage into LINE chat  
       Rules : เลือก rule ที่เราจะใส่ในตัวอย่างนี้ เราจะใช้ rule ที่ชื่อ `enforce-interfaces-state`  
  3. กด Save & Deploy  

<img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/add-playbook-with-data.png?raw=true" height="300">

***

### การเรียกใช้ Playbook  

  1. ไปที่ Configuration เลือก Playbooks 
  2. เลือก playbook ที่เราต้องการให้ทำงาน จาก List playbook 
  3. บน tab `Action` เลือก `Apply`  
     * Name of Playbook instance : ใส่ชือ instant ของ playbook ในตัวอย่างนี้ชื่อ alert  
     * Rule : จะเอา device ตัวไหน หรือ device group ไหนที่จะได้ใช้ playbook ตัวนี้  
     * Variable values for Group : จะระบุหรือไม่ระบุก็ได้
  4. กด RUN INSTANT  

<img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/instant.png?raw=true" height="300">
***

[กลับสู่หน้าเมนูหลัก](https://github.com/Budsadee-C/Healthbot-Automation/wiki/Step-By-Step-with-Healthbot)