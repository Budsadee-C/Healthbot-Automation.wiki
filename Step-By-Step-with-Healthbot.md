  * [เริ่มต้นติดตั้ง Healthbot กันเถอะ](https://github.com/Budsadee-C/Healthbot-Automation/wiki/%E0%B9%80%E0%B8%A3%E0%B8%B4%E0%B9%88%E0%B8%A1%E0%B8%95%E0%B9%89%E0%B8%99%E0%B8%95%E0%B8%B4%E0%B8%94%E0%B8%95%E0%B8%B1%E0%B9%89%E0%B8%87-Healthbot-%E0%B8%81%E0%B8%B1%E0%B8%99%E0%B9%80%E0%B8%96%E0%B8%AD%E0%B8%B0)  
  * [เมนูใน Healthbot](https://github.com/Budsadee-C/Healthbot-Automation/wiki/%E0%B9%80%E0%B8%A1%E0%B8%99%E0%B8%B9%E0%B9%83%E0%B8%99-Heathbot)  
  * [การเพิ่ม Device และ Device Group](https://github.com/Budsadee-C/Healthbot-Automation/wiki/%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B9%80%E0%B8%9E%E0%B8%B4%E0%B9%88%E0%B8%A1-Device-%E0%B9%81%E0%B8%A5%E0%B8%B0-Device-Group)  
  * [การสร้าง-Rule](https://github.com/Budsadee-C/Healthbot-Automation/wiki/%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%AA%E0%B8%A3%E0%B9%89%E0%B8%B2%E0%B8%87-Rule)  
  * [การสร้าง Playbook](https://github.com/Budsadee-C/Healthbot-Automation/wiki/%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%AA%E0%B8%A3%E0%B9%89%E0%B8%B2%E0%B8%87-Playbook)


***
### ขั้นตอนการศึกษาและใช้งาน Healthbot  

  1.  ติดตั้ง Healthbot ลง Ubuntu Server  
  2.  เซ็ต Config กับอุปกรณ์ Junos
  3.  Login เข้าสู่ระบบ Healthbot  
  4.  ในการเริ่มต้นครั้งแรกต้องเพิ่ม License ที่หน้าเมนู `Setting -> License Management -> Add License File`  
     * สามารถติดต่อขอ License ได้ทาง [Juniper](https://www.juniper.net/us/en/)
  5.  ทำการสร้าง Device ขึ้นมาจากเมนู `Configuration -> Device -> Add Device  `
  6.  สร้าง Device group ขึ้นมาและทำการเลือกอุปกรณ์ junos เข้าใน Device group  
  7.  สร้าง Rule / Upload [rule](https://github.com/ksator/junos_monitoring_with_healthbot/tree/master/rules) เข้าสู่ Healthbot  
      7.1 (optional) สร้าง หรือ อัพโหลด [Function](https://github.com/ksator/junos_monitoring_with_healthbot/tree/master/functions)  เข้าสู่ Healthbot
  8.  สร้าง Playbook จากเมนู `Configuration -> Playbooks -> Add Playbook `จากนั้นทำการเลือก Rule ที่จะใช้ใน Playbook นี้หรือ อัพโหลด [Playbook](https://github.com/ksator/junos_monitoring_with_healthbot/tree/master/playbooks) 
  9.  ทำการ Apply Playbook โดยในการ Apply นี้ สามารถเลือกว่าจะทำกับ device / device group ไหน  
  10. สามารถ monitor อุปกรณ์ต่างๆ ตาม playbook ได้ที่เมนู `Monitor -> Health -> เลือก Device / Device Group`  
       ถ้าอยากดูข้อมูลล่าสุดให้กด `refresh`

[ศึกษาการใช้ Healthbot เพิ่มเติม](https://www.juniper.net/documentation/en_US/healthbot/topics/concept/healthbot-getting-started.html)