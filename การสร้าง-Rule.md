## Rule คืออะไร  
  * ชุดของส่วนประกอบต่างๆ ที่ใช้ในการดึงข้อมูลของอุปกรณ์ Junos ในระบบเครือข่าย อีกทั้งยังสามารถสร้าง trigger ขึ้นใน Rule ได้  
  * ภายใน Rule ประกอบไปด้วย 
     * Sensors : ข้อมูลรูปแบบหนึ่งที่อาจเป็นได้ทั้ง OpenConfig, iAgent, NativeGPB และ SNMP  
     * Fields  : เป็นตัวบอกถึงว่าแหล่งข้อมูลนั้นมาจากไหน
     * Vectors  : ตัวแปรที่เก็บค่าข้อมูลได้หลายค่า โดยอยู่ในรูปแบบของ list, set เป็นต้น
     * Variables  : ตัวแปรที่คอยส่งค่าข้อมูลไปยัง rule
     * Functions  : กล่องที่เก็บไฟล์คำสั่งและการทำงานที่ถูกเขียนขึ้นจากภาษาอื่น อาทิ python, Go เป็นต้น
     * Triggers  : ตัวดักจับเหตุการณ์ (event) โดยเมื่อตรงตามเงื่อนไข (Terms) ที่ได้ระบุได้มันจะมีการทำงานอย่างอัตโนมัติตามที่ได้ระบุไว้
     * Rule Properties : มันคือ metadata ที่ภายในมีข้อมูลของ hardware/software dependencies หรือ version เป็นต้น
  * [รายละเอียดเกี่ยวกับ rule](https://www.juniper.net/documentation/en_US/healthbot/help/topics/topic-map/healthbot-rules-n-playbooks-map.html#id-healthbot-rules)
***


### เราสามารถสร้าง Rule ได้สองทาง  

  * สร้าง Rule เองโดยผ่าน Healthbot gui  
  * ดาวโหลดหรือเขียนไฟล์ .rule และอัพโหลด ผ่านปุ่ม `UPLOAD RULE FILES`  
  * [ศึกษา rule เพิ่มเติม](https://www.juniper.net/documentation/en_US/healthbot/topics/topic-map/healthbot-rules-n-playbooks-map.html#id-healthbot-rules-basics)

***

[กลับสู่หน้าเมนูหลัก](https://github.com/Budsadee-C/Healthbot-Automation/wiki/Step-By-Step-with-Healthbot#%E0%B9%80%E0%B8%A3%E0%B8%B4%E0%B9%88%E0%B8%A1%E0%B8%95%E0%B9%89%E0%B8%99%E0%B8%95%E0%B8%B4%E0%B8%94%E0%B8%95%E0%B8%B1%E0%B9%89%E0%B8%87%E0%B9%81%E0%B8%A5%E0%B8%B0%E0%B9%83%E0%B8%8A%E0%B9%89%E0%B8%87%E0%B8%B2%E0%B8%99)