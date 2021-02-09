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

## ตัวอย่างการสร้าง Rule โดยผ่าน gui  

  * เราต้องการสร้าง Rule ในการทำ enable interfaces เริ่มต้นจาก กดปุ่ม `ADD RULE `  
  * กรอกไดเร็จทอรี่ และ ชื่อ Rule ในตัวอย่างนี้ชื่อ enforce-interfaces-state
 
       * ใน tab `Sensors` ใส่ชื่อ sensor  
          * เลือก Type ของ Sensor ในตัวอย่างนี้เราจะเลือก Open Config  
          * Sensor Path เราทำกับ interface ดังนั้นใช้ /interfaces  
          * Frequency เราจะใส่ความถี่ที่จะเกิดขั้น โดยใส่ตัวเลขและหน่วย เช่น ถ้า 15 วินาทีจะใส่ 15s เป็นต้น  

            <img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/example/sensor.png?raw=true" height="300">

       * ใน tabs `Fields` เราจะสร้าง Files ทั้งหมด 4 ตัวได้แก่  
          * admin-status  
             * Filed type : string  
             * Field Source : Sensor  
             * Sensor : /interfaces  
             * Path : /interfaces/interface/state/admin-status  

           <img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/example/admin-status.png?raw=true" height="400">  

          * interface-name  
             * Filed type : string  
             * Field Source : Sensor  
             * Sensor : /interfaces  
             * Path : /interfaces/interface/@name  
             * Where : /interfaces/interface/@name  
                  Operator : Regex  
                  Value : /{{interface_name}}/  

          <img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/example/interface-name.png?raw=true" height="400">  

          * last-change  
             * Filed type : string  
             * Field Source : Sensor  
             * Sensor : /interfaces  
             * Path : /interfaces/interface/state/last-change  

          <img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/example/last-change.png?raw=true" height="400">

          * oper-status  
             * Filed type : string  
             * Field Source : Sensor  
             * Sensor : /interfaces  
             * Path : /interfaces/interface/state/oper-status  

         <img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/example/oper.png?raw=true" height="400">

       * ใน tabs `Variable`  
          * Variable name : interface-name  
          * Default Value : .*  
          * Type : String  

          <img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/example/variable.png?raw=true" height="200">

       * ใน tabs Function`  
          * Function name : enable_a_disabled_interfaces  
          * Path to Function : เลือกไฟล์ python ที่ต้องการจะนำมาใช้กับ rule ตัวนี้ ซึ่งในตัวอย่างนี้คือ enable_a_disabled_interfaces.py  
                 Method Name : Method ที่จะถูกเรียกขึ้นมา ในที่นี้คือ getJunos_v2  
          * Arguments Name : interface  

         <img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/example/function.png?raw=true" height="400">

       * ใน tabs `Trigger`  
          * Trigger Name : link-state  
          * Frequency : 15s  
          * Add terms : up-up, up-down, down-down

<img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/up-up.png?raw=true" height="500">  


<img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/up-down.png?raw=true" height="500">  

<img src="https://github.com/Budsadee-C/Healthbot-Automation/blob/master/image/down-down.png?raw=true" height="500">  

  * จากนั้นเรากด Save & Deploy  


***
[กลับสู่หน้าเมนูหลัก](https://github.com/Budsadee-C/Healthbot-Automation/wiki/Step-By-Step-with-Healthbot#%E0%B9%80%E0%B8%A3%E0%B8%B4%E0%B9%88%E0%B8%A1%E0%B8%95%E0%B9%89%E0%B8%99%E0%B8%95%E0%B8%B4%E0%B8%94%E0%B8%95%E0%B8%B1%E0%B9%89%E0%B8%87%E0%B9%81%E0%B8%A5%E0%B8%B0%E0%B9%83%E0%B8%8A%E0%B9%89%E0%B8%87%E0%B8%B2%E0%B8%99)