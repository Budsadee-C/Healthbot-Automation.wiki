### เราจะ track การทำงานและประสิทธิภาพการทำงานของอุปกรณ์เครือข่ายได้อย่างไร? 
<img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/example.png?raw=true" height="300">  

### Healthbot คืออะไร 
  * เป็นเครื่องมือตัวหนึ่งที่ช่วยผู้ดูแลระบบในการทำ Network Automation จากที่ไหนก็ได้ โดยผ่านหน้าจอ GUI ของ Healthbot  
  * โดยจะ track การทำงานของอุปกรณ์, ประสิทธิภาพการทำงานของอุปกรณ์ และทำการเก็บรวบรวมข้อมูลจากอุปกรณ์ network ในเครือข่ายไว้ด้วย    
  * Healthbot มีความสามารถในการ `ตรวจจับความผิดปกติ` ของระบบเครือข่าย อีกทั้งสามารถ `วินิจฉัย` ถึง `สาเหตุของปัญหา` ที่เกิดขึ้นในเครือข่าย 
  * รวมถึง Healthbot สามารถแก้ไขปัญหาเหล่านั้นได้แบบ real-time
  * ผู้ดูแลระบบสามารถติดตามการทำงาน หรือ ตรวจเช็คประสิทธิภาพของอุปกรณ์ในเครือข่ายผ่านหน้าจอ GUI ของ Healthbot ได้  

<img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/vMX-monitor.png?raw=true" height="300">

***  

### Healthbot มีการทำงานอย่างไร  
  * เริ่มแรกตัว Healthbot จะติดตาม(track)การทำงานของอุปกรณ์ในเครือข่ายทุกตัว 
  * ทำการรวบรวม(Collect)ข้อมูลของอุปกรณ์เครือข่ายเอาไว้ตามเราระบุไว้ใน Rule  
  * เมื่อการทำงานของอุปกรณ์ในเครือข่ายเกิดความผิดปกติขึ้นมา จะทำการวิเคราะห์และประมวลผล(Analyze) ความผิดปกตินั้น ว่าตรงกับเงื่อนไขอะไรที่ได้ระบุเอาไว้  
  * จะทำแจ้งเตือน (Notify) ความผิดปกติที่เกิดขึ้นไปยังหน้าจอ GUI ของ Healthbot และยังทำงานโดยอัตโนมัติตามโปรแกรมที่ผู้ใช้งานเขียนขึ้นมา (User Define Action)

  <img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/healthbot.png?raw=true" height="400">

***  

### ทำไมต้องใช้ Healthbot และตัว Healthbot มีข้อดีอย่างไร  

  * ในตัวของ Healthbot เองสามารถรับข้อมูลได้หลากหลาย อาทิ ในรูปแบบ telemetry, syslog, SNMP, OpenConfig เป็นต้น  
  * สามารถติดตาม(monitor)การทำงานของอุปกรณ์เครือข่ายได้แบบ real-time  
  * Healthbot ช่วยให้ผู้ดูแลระบบสามารถเข้าไป Config อุปกรณ์ได้ทั้งแบบ Manual และ GUI 
  * ผู้ดูแลระบบสามารถเข้าใช้งานอุปกรณ์ network ที่อยู้่ในเครือข่ายได้ตลอดเวลา โดยผ่าน Healthbot  

***
### เริ่มต้นติดตั้งและใช้งาน  

  * [เริ่มต้นติดตั้ง Healthbot กันเถอะ](https://github.com/Budsadee-C/Healthbot-Automation/wiki/%E0%B9%80%E0%B8%A3%E0%B8%B4%E0%B9%88%E0%B8%A1%E0%B8%95%E0%B9%89%E0%B8%99%E0%B8%95%E0%B8%B4%E0%B8%94%E0%B8%95%E0%B8%B1%E0%B9%89%E0%B8%87-Healthbot-%E0%B8%81%E0%B8%B1%E0%B8%99%E0%B9%80%E0%B8%96%E0%B8%AD%E0%B8%B0)  
  * [เมนูใน Healthbot](https://github.com/Budsadee-C/Healthbot-Automation/wiki/%E0%B9%80%E0%B8%A1%E0%B8%99%E0%B8%B9%E0%B9%83%E0%B8%99-Heathbot)  
  * [การเพิ่ม Device และ Device Group](https://github.com/Budsadee-C/Healthbot-Automation/wiki/%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B9%80%E0%B8%9E%E0%B8%B4%E0%B9%88%E0%B8%A1-Device-%E0%B9%81%E0%B8%A5%E0%B8%B0-Device-Group)  
  * [การสร้าง-Rule](https://github.com/Budsadee-C/Healthbot-Automation/wiki/%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%AA%E0%B8%A3%E0%B9%89%E0%B8%B2%E0%B8%87-Rule)  
  * [การสร้าง Playbook](https://github.com/Budsadee-C/Healthbot-Automation/wiki/%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%AA%E0%B8%A3%E0%B9%89%E0%B8%B2%E0%B8%87-Playbook)  
  * [ตัวอย่างการทำ Close Loop Automation](https://github.com/Budsadee-C/Healthbot-Automation/wiki/%E0%B8%95%E0%B8%B1%E0%B8%A7%E0%B8%AD%E0%B8%A2%E0%B9%88%E0%B8%B2%E0%B8%87%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%97%E0%B8%B3-Close-loop-Automation)


***
### ขั้นตอนการศึกษาและใช้งาน Healthbot  

  1.  ติดตั้ง Healthbot ลง Ubuntu Server  
  2.  เซ็ต Config กับอุปกรณ์ Junos
  3.  Login เข้าสู่ระบบ Healthbot  
  4.  ในการเริ่มต้นครั้งแรกต้องเพิ่ม License ที่หน้าเมนู `Setting -> License Management -> Add License File`  
     * สามารถติดต่อขอ License ได้ทาง [Juniper](https://www.juniper.net/us/en/)  

      <img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/license.png?raw=true" height="300">

  5.  ทำการสร้าง Device ขึ้นมาจากเมนู `Configuration -> Device -> Add Device`  

      <img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/add-device.png?raw=true" height="300">

  6.  สร้าง Device group ขึ้นมาและทำการเลือกอุปกรณ์ junos เข้าใน Device group  
  7.  สร้าง Rule / Upload [rule](https://github.com/ksator/junos_monitoring_with_healthbot/tree/master/rules) เข้าสู่ Healthbot จากเมนู `Configuration -> Rules -> Add Rule`  

      <img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/add-rule.png?raw=true" height="300">  

      7.1 (optional) สร้าง หรือ อัพโหลด [Function](https://github.com/ksator/junos_monitoring_with_healthbot/tree/master/functions)  เข้าสู่ Healthbot  

  8.  สร้าง Playbook จากเมนู `Configuration -> Playbooks -> Add Playbook `จากนั้นทำการเลือก Rule ที่จะใช้ใน Playbook นี้หรือ อัพโหลด [Playbook](https://github.com/ksator/junos_monitoring_with_healthbot/tree/master/playbooks) 

      <img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/add-playbook.png?raw=true" height="300">

  9.  ทำการ Apply Playbook โดยในการ Apply นี้ ตัว healthbot จะสร้าง instant ขึ้นมาเป็นตัวแทนของ playbook ตัวนี้ ในการเลือกว่าจะทำเอา playbook ไปใช้กับ device / device group ไหน  

      <img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/apply-playbook.png?raw=true" height="300">

  10. สามารถ monitor อุปกรณ์ต่างๆ ตาม playbook ได้ที่เมนู `Monitor -> Health -> เลือก Device / Device Group`  
       ถ้าอยากดูข้อมูลล่าสุดให้กด `refresh`

[ศึกษาการใช้ Healthbot เพิ่มเติม](https://www.juniper.net/documentation/en_US/healthbot/topics/concept/healthbot-getting-started.html)